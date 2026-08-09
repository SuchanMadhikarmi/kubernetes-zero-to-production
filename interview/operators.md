---
title: Interview - Operators
module: 11
status: Complete
tags: [kubernetes, interview, crd, operator, controllers]
---

# Interview - Operators

## Beginner

**Q: What is a Kubernetes Operator?**

A: A custom controller that extends Kubernetes to manage a specific application, usually a stateful one. It registers a new resource type with a CRD and runs a reconciliation loop that continuously matches the actual cluster state to the desired state declared in a Custom Resource, automating backups, scaling, upgrades, and failover.

**Q: What is the difference between a CRD and a CR?**

A: A CRD (Custom Resource Definition) is the schema or blueprint that teaches the API Server a new object type. A CR (Custom Resource) is an instance of that type, declared in YAML and stored in etcd.

**Q: What happens if you apply a Custom Resource before its CRD is installed?**

A: The API Server rejects it with an error such as `no matches for kind "CronTab" in version "stable.example.com/v1"`, because the schema for that kind does not exist yet.

**Q: Where are CRDs and CRs stored?**

A: Both are stored in etcd, just like built-in resources. The CRD is the definition; each CR is a stored object against that definition.

**Q: What is group/version/kind in Kubernetes?**

A: The grouping system for API resources. The group is the logical scope (for example, `stable.example.com` for a custom API), the version is the API maturity level (`v1alpha1`, `v1beta1`, `v1`), and the kind is the object type (for example, `CronTab`). They combine to form the `apiVersion` used in manifests.

**Q: True or False: Operators replace Deployments.**

A: False. Operators typically create and manage Deployments, StatefulSets, Services, and other standard resources rather than replacing them.

## Intermediate

**Q: How does an Operator know when a Custom Resource is created?**

A: It runs a SharedInformer that watches the API Server for changes to its kind. A new, updated, or deleted CR triggers the reconciliation loop.

**Q: What is the reconciliation loop?**

A: The continuous process of comparing the Desired State (what the Custom Resource spec declares) with the Live State (the actual Deployments, Pods, PVCs in the cluster) and taking action to close the gap. For example, if the CR says `replicas: 3` but zero StatefulSets exist, the Operator creates one.

**Q: Why use an Operator instead of a Helm chart?**

A: Helm renders YAML and applies it once; it has no Day 2 operations. An Operator runs continuously and manages the application lifecycle - scaling, backups, failover, and upgrades - which a one-shot chart install cannot do.

**Q: What is the `status` subresource?**

A: A separate subresource on the CR that the Operator writes to report the live state and progress or errors, for example `status.conditions`. Writing to `status` does not trigger a `spec` reconcile and is excluded from normal resource quotas and validation so controllers cannot mistake status for user intent.

**Q: What are finalizers and why do Operators need them?**

A: A finalizer is a metadata marker that blocks deletion of a CR until the Operator removes the finalizer. It ensures external resources (cloud DNS records, S3 buckets, load balancers) are cleaned up before the CR disappears from etcd. Without it, deleting a CR leaks external resources or deletes data prematurely.

**Q: What RBAC does an Operator need?**

A: Operators typically need broad CRUD permissions to create Deployments, StatefulSets, Services, PVCs, and Secrets, plus read permissions on the CRs. Because a compromised Operator Pod can destroy many resources, scope the ServiceAccount to a namespace-scoped Role with least privilege rather than a broad ClusterRole.

**Q: What is `apiextensions.k8s.io/v1`?**

A: The API group and version that the `CustomResourceDefinition` object itself uses (`apiVersion: apiextensions.k8s.io/v1`). Its `spec` holds the group, scope, plural/singular/kind/short names, served and storage versions, and the `openAPIV3Schema` used to validate Custom Resource instances.

**Q: What are `shortNames` on a CRD?**

A: Abbreviated names `kubectl` resolves for the resource, defined in `spec.names.shortNames`, for example `ct` for `crontabs`, so `kubectl get ct` works like `kubectl get crontabs`.

**Q: How do Operators validate CRs?**

A: The CRD defines an `openAPIV3Schema` that the API Server enforces at admission time. Using `additionalProperties: false` rejects unknown fields, so typos fail before the Operator ever sees them.

**Q: How are multiple CRD versions handled?**

A: A CRD can serve several versions with `served: true`, but only one is `storage: true`. Breaking schema changes across versions require a conversion webhook; otherwise keep changes non-breaking and structural. `apiVersion` in a CR manifest must match the CRD group, version, and kind exactly.

**Q: True or False: An operator is just a Helm chart with a longer name.**

A: False. Helm installs once; an Operator is a continuously running controller that watches and reconciles its Custom Resources forever.

## Advanced

**Q: How do client-go and controller-runtime build an Operator?**

A: An Operator typically uses client-go (direct API client, informers, workqueue) or higher-level controller-runtime (Manager, reconcile function, builder). The SharedInformer lists and watches resources, converts events into the workqueue, and the reconcile function "desired vs live" compares state and creates, updates, or deletes resources until the cluster matches the declaration.

**Q: What does the Operator pattern mean by "Kubernetes is a platform for platforms"?**

A: Kubernetes' core API is generic and extensible: it can store, validate, and reconcile any resource with the same machinery. Domain knowledge (how to run a database, a message queue, or TLS issuer) is encoded not in the core but in operators, letting each team build a platform tailored to its workload while the core stays stable.

**Q: How do ownerReferences enable garbage collection?**

A: A CR typically creates owned resources with `ownerReferences` that point back to the CR, so deleting the parent garbage-collects the children. This is how built-in controllers clean up and how a well-written operator avoids leaked resources. Finalizers extend this for external (non-Kubernetes) resources.

**Q: How do you implement field immutability on a CR?**

A: OpenAPI schema alone cannot express cross-field or cross-resource rules, so enforce immutability with a validating admission webhook (a `ValidatingWebhookConfiguration`) that compares the new CR to the stored version and rejects forbidden changes, or set `x-kubernetes-validations` CEL rules (from Kubernetes 1.25) where the check is expressible.

**Q: When should you build an Operator vs not?**

A: Build one when the app has complex lifecycle needs: stateful workloads with backups, failover, upgrades, or cluster-wide orchestration, and no existing community operator satisfies the need. Do not build one for a stateless app a Deployment plus a Helm chart can run. Prefer battle-tested operators from OperatorHub and the CNCF ecosystem (for example, cert-manager, the Prometheus Operator, Strimzi, crunchy PGO) over an in-house one.

## Scenario

**Q: You need a PostgreSQL cluster with automated backups and failover. How do you implement it?**

A: Install a PostgreSQL Operator (for example, CrunchyData PGO), which registers a `PostgresCluster` CRD. Create a `PostgresCluster` CR declaring replicas, storage size, and backup schedule. The Operator watches the CR and provisions the StatefulSets, PVCs, and CronJobs needed to run the cluster, perform backups, and automatically promote a replica to master if the current master fails.

**Q: You created a CR but no Pods appear. The Operator is not acting. Where do you troubleshoot?**

A: Check the Operator Pod is running (`kubectl get pods -n <operator-namespace>`), tail its logs (`kubectl logs`), and read the CR's `status`/`describe` output. The most common root cause is missing RBAC to create the backing resources - verify the Operator's Roles instead of a ClusterRole and fix the binding.

**Q: A CR hangs in `Terminating` after the Operator was scaled to zero. What is happening?**

A: A finalizer blocks deletion until the Operator performs external cleanup. Because the Operator Pod is down it cannot finalize, so restart the Operator (and restore it before deleting the CR) and let it remove the finalizer and backing resources.

**Q: Your team wants an in-house "order-processing" CRD strictly for stateless Pods. Do you build it?**

A: Probably not. A Deployment plus Helm covers stateless workloads; writing a CRD and controller (an Operator) would add maintenance and RBAC burden without Day-2 automation benefits. Reserve an Operator for stateful lifecycle work, and prefer established operators such as cert-manager or the Prometheus Operator to prove the pattern first.

**Q: A `Certificate` CR created with cert-manager never produces a TLS Secret.**

A: Verify the Certificate CRD is installed (`kubectl get crd | grep cert-manager`), the `Certificate` CR matches the CRD's group/version/kind, and the cert-manager controller Pod is Running. Then check its status conditions (`kubectl describe certificate`) to see DNS validation issues or an incorrect Issuer reference.

## Related

- [Revision - Operators](../revision/operators.md)
- [Lesson 33 - Extending Kubernetes (CRDs and Operators)](../docs/11-operators/lesson-33-extending-kubernetes-crds-and-operators.md)
- [Lesson 34 - Operators in Practice](../docs/11-operators/lesson-34-operators-in-practice.md)
- [Interview - GitOps and Packaging](gitops.md)

[Back to Interview Index](README.md)