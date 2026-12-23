# Open Data Hub - Global admin-facing component configuration

|                |                                                                        |
|----------------|------------------------------------------------------------------------|
| Date           | 2026-12-23                                                             |
| Scope          | All components installed and managed by the ODH/RHOAI operator         |
| Status         | Draft                                                                  |
| Authors        | [Rob Bell](@robert-bell)                                               |
| Supersedes     | N/A                                                                    |
| Superseded by: | N/A                                                                    |
| Tickets        | none                                                                   |
| Other docs:    | none                                                                   |

## What

This ADR defines where components must place **global, admin-facing configuration**: cluster-wide settings that a customer administrator sets to control the behaviour of resources their users create. It establishes a single convention so that every component (and every AI-generated technical design) puts these settings in the same place, exposing a consistent experience for customer admins.

## Why

There is currently no standard place to define global-level component configuration. When a component team needs an admin-facing global setting, they have to invent a mechanism, and each team has invented a different one:

* **DSC spec fields.** Gating fields on `spec.components.<component>` in the DataScienceCluster CR, e.g. KServe's `nim`/`wva`/`modelCache` gates and the `workbenchesV2` flag. The Ray team nearly added `spec.components.ray.podMonitor: Managed|Removed` the same way ([opendatahub-operator#4380](https://github.com/opendatahub-io/opendatahub-operator/pull/4380), RHAI-23213) before deferring pending this ADR.
* **Component-owned configuration CRs.** The Dashboard's `OdhDashboardConfig`, and MaaS's observability attributes on its own configuration CR -- despite MaaS being a DSC-managed component.
* **ConfigMaps.** e.g. the trusted CA ConfigMap ([ODH-ADR-0004](../ODH-ADR-0004-odh-trusted-ca-configmap.md)).
* **DSCi spec fields.** The DataScienceClusterInitialization CR holds platform-wide settings such as the trusted CA bundle (`Managed`/`Removed`), which the operator fans out to all namespaces -- a fourth existing home for global configuration.

The primary harm is to **customer admins**: the people who install RHOAI, enable and disable components, and need a predictable answer to "where do I set this globally?" Today that answer differs per component and per setting. Secondary harms are API debt on the DSC spec (fields that do not generalize, added one PR at a time) and unilateral precedent-setting, where one team's local choice becomes the de facto pattern every later team must either follow or undo.

This came to a head most recently in the 3.7 cycle, when the Ray team needed a global disable switch for metrics scraping on user-created RayClusters (RHAI-23213) and had no pattern to follow -- the trigger for this ADR. Similar cases recur whenever a component ships an admin-facing feature.

Additionally, AI-assisted technical design generation (strat-creator) needs a normative rule it can apply when recommending designs. Without one, each generated design picks its own mechanism, and the inconsistency compounds at machine speed.

### Configuration taxonomy

Component configuration falls into three buckets. This ADR decides the first; the others are named so that a new setting can be classified:

| Bucket | Meaning | Examples of existing practice |
|--------|---------|-------------------------------|
| **Global admin config** | Cluster-wide settings a customer admin sets, controlling behaviour of user-created resources. | MaaS operator-managed observability setting; DSCi trusted CA bundle |
| **Tenancy config** | Per-namespace (or per-tenant-group) settings. | DSP per-namespace `DSPA` overrides; MaaS and MLFlow namespace-scoped configuration |
| **User config** | Settings an individual user controls on their own resources. | Annotations and fields on user-owned CRs |

**Classification test.** For a proposed setting, ask: *who sets it, and whose resources does it control?* If a customer admin sets it and it governs user-created resources or platform-wide behaviour, it is global admin config and MUST follow this ADR. If it is set per namespace or per tenant group, it is tenancy config (out of scope here). If it is set by a user on their own resource, it is user config.

## Goals

* Define a single, normative convention for where global admin-facing component configuration lives.
* Provide a classification test (above) so component teams and AI design tools can determine which bucket a new setting falls into without escalation.
* Catalogue existing approaches and rule on how they relate to the convention going forward.
* Keep the DSC spec from accumulating per-component fields that do not generalize.
* Give customer admins a consistent, predictable experience across components.

## Non-Goals

* **Tenancy configuration.** Per-namespace and per-tenant-group configuration is a separate concern with established practice (DSP `DSPA`, MaaS, MLFlow). This ADR does not prescribe a pattern for it; it only names the bucket so settings can be classified.
* **User-level configuration.** Settings users apply to their own resources (annotations, fields on user-owned CRs) are out of scope.
* **Resource/replica user customization.** Whitelisting fields like `resources` and `replicas` for user customization is covered by [ODH-ADR-Operator-0005](ODH-ADR-Operator-0005-configure-resources.md), which targets user customization of operator-deployed resources -- a different axis from admin control of user-created resources. That ADR remains in Draft status; its mechanism is implemented in the operator, and the two ADRs are complementary (see Open Questions).
* **Forced migration of existing components.** Components that already have an approach should not churn their customers' configuration now. This ADR is forward-looking: new global admin settings follow the convention; existing approaches are grandfathered until a component has another reason to change.
* **Other products.** Products not installed/managed by the ODH/RHOAI operator are out of scope.

## How

To be decided -- the mechanism is the open question of this ADR. Candidate approaches are recorded under Alternatives; the decision between them will be made with architecture and observability stakeholders and recorded here.

## Open Questions

* **Which mechanism is the convention?** Candidates: (a) fields on the DSC component spec, (b) component-owned configuration CRs (the MaaS / `OdhDashboardConfig` pattern), (c) a shared ConfigMap convention. Considerations include DSC API stability and inflation, RBAC/UX implications for admins, discoverability, and per-component variation.
* **Granularity of the convention.** Does the convention prescribe a mechanism for all cases, or distinguish between simple feature gates and richer configuration?
* **Status of existing DSC gate fields** (KServe `nim`/`wva`/`modelCache`, `workbenchesV2`): grandfathered as-is, or candidates for deprecation in a future release?
* **Standard field structure.** If the convention allows per-component configuration fields, how do we keep their *shape* consistent so admins and AI design tools get the same experience across components? E.g. if several components need a monitoring on/off setting, they should all express it the same way (`monitoring: Managed|Removed`, not one component's `podMonitor` vs another's `enableMetrics`). Proposal: the convention prescribes a shared vocabulary of common configuration fields (monitoring, replicas/resources, ingress/tls, storage) defined once and reused by all components, with component-specific fields nested under an extension point. To be decided alongside the mechanism.
* **Migration and deprecation of API fields.** When a component moves a setting (or deprecates a field), what pattern must it follow? Candidate pattern: operator-managed auto-migration -- the operator reads the old location and writes the equivalent value to the new one, serving both during a deprecation window with conditions/status signalling the move, then removing the old field after N releases. This ADR should mandate *a* deprecation pattern rather than leave each component to improvise.
* **Relationship to ODH-ADR-Operator-0005.** That ADR remains Draft status, but its mechanism is implemented in the operator: a removal plugin whitelists Deployment `replicas` and container `resources` (skipping updates when the live resource lacks the `managed-by-odh-operator: "true"` annotation), so user modifications survive reconciles. Two findings temper it: the whitelist currently applies only on the legacy deploy path (not the newer module deploy pipeline), and the DSC API does not expose generic per-component `resources`/`replicas` fields. It does not conflict with this ADR -- it answers a different question (user customization of operator-deployed resources, vs. placement of admin-facing global settings) -- so this ADR should cross-reference it as a separate axis rather than supersede it. Whether the whitelist needs porting to the module deploy pipeline is a question for that ADR's owners, out of scope here.
* **Should declarative configuration replace Operator-0005's whitelisting mechanism?** The whitelist works by silently skipping fields during reconcile -- behaviour that is invisible to GitOps (an admin's declared values are indistinguishable from the operator's defaults) and gives no view of what has been overridden. Expressing resource/replica overrides as declarative configuration under this ADR's convention would make them visible, GitOps-able, and consistent with everything else in this ADR's scope. Worth deciding whether to consolidate in a future revision of Operator-0005.
* **Deferred cases waiting on this ADR.** The Ray global monitoring disable switch (RHAI-23213) is deliberately deferred until this ADR settles; its mechanism will follow the convention decided here.

## Alternatives

The following approaches are in use today. This ADR will adjudicate between them rather than invent a fourth.

* **DSC spec fields** (`spec.components.<component>.<field>`).
  * Pros: single place admins already interact with; documented API. Maps directly onto the modular operator architecture: the DSC controller already projects each component's DSC spec into its singleton module CR (e.g. `default-kserve`, `default-ray`), which the component's out-of-tree module operator reconciles -- so a DSC field reaches the component with no new infrastructure for the component team to build or maintain.
  * Cons: the DSC spec inflates per component and per setting; fields risk becoming inconsistent precedents; API changes require operator releases; one-size-fits-all for heterogeneous settings; changes to the DSC API surface are coupled to the platform operator's release cadence.
* **Component-owned configuration CRs** (MaaS, `OdhDashboardConfig` pattern).
  * Pros: keeps DSC lean; component owns its own API surface and lifecycle; richer schemas possible.
  * Cons: admins must learn a different CR per component; discoverability is worse; more CRDs on the cluster; **every component must build and maintain the operator machinery around its own CR** (CRD, controller, reconciliation, RBAC, docs) -- a heavy tax on a team that just wants to add a single field. Central tooling could reduce this burden, but that is a larger ask to impose on teams.
* **ConfigMaps** (trusted-CA pattern).
  * Pros: familiar, simple, no CRD overhead; strong precedent in the OpenShift ecosystem -- the OpenShift Cluster Monitoring Operator is configured via the `cluster-monitoring-config` ConfigMap (admin-facing, cluster-scoped, with an explicitly supported allow-list of keys and reset-to-defaults reconciliation of unsupported config). Other examples: ingress-nginx's global controller settings, Argo CD's `argocd-cm`.
  * Cons: no schema validation, no status/conditions, no type safety (values must be strings; unsupported keys are silently reset by CMO -- a documented behaviour, not an accident); weak RBAC story for admins; some settings require manual restarts (Argo CD). Note also the direction of travel in Red Hat's own observability ecosystem: the Cluster Monitoring Operator's ConfigMap pattern is being succeeded by the Cluster Observability Operator, which uses CRDs.

## Security and Privacy Considerations

Whichever mechanism is chosen, global admin configuration must be writable only by customer admins (appropriate RBAC), since these settings can enable or disable platform behaviour for all users.

## Stakeholder Impacts

| Group                   | Key Contacts | Date | Impacted? |
| ----------------------- | ------------ | ---- | --------- |
| TBD                     | TBD          |      | ?         |

## References

* [Ray PodMonitor DSC config discussion (Slack, RHAI-23213 context)](https://github.com/opendatahub-io/opendatahub-operator/pull/4380)
* [MaaS operator-managed observability configuration](https://opendatahub-io.github.io/models-as-a-service/latest/observability/setup/#option-1-operator-managed-recommended)
* [ODH-ADR-Operator-0005 - Whitelist some component fields for user customizations](ODH-ADR-Operator-0005-configure-resources.md)
* [ODH-ADR-0004 - ODH trusted CA ConfigMap](../ODH-ADR-0004-odh-trusted-ca-configmap.md)
