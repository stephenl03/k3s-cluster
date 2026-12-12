# Container image pins

For a routine pin, use the image already running. Keep an application upgrade
in a separate pull request. The tag documents the intended release and the
digest selects the artifact that Kubernetes pulls.

## Verify an image

1. Compare the pod's requested image with its image ID. Include init containers
   and sidecars. For CronJobs, inspect the latest successful Job.
2. Confirm the digest is a pullable manifest or image index for the required
   platforms. If the running image ID identifies a single architecture, check
   placement before adding nodes of another architecture.
3. Render the manifests. A tag with an appended digest can break a chart that
   uses the tag as a Kubernetes label or parses it as a version.
4. Review CI, merge, and check both the rollout and the running image ID.
   Confirm application health separately.

## Update paired versions together

- Alloy and cert-manager have separate tag and digest fields. A stale digest
  can silently override a new tag. Update the pair in the same change.
- Qdrant's chart parses versions for probes. Its Flux post-renderer pins the
  rendered image, including the ownership init container. Review the
  post-renderer when upgrading the chart.
- Agent Sandbox and System Upgrade Controller use Kustomize image overrides.
  Review both the upstream reference and the image pin on each release.
- Keep the External Secrets controller, webhook, and certificate controller
  on the same build. Check the secret stores after rollout.
- For ExternalDNS, check the UniFi webhook, controller, and the next successful
  ACME mirror Job. Check that records converge without a change in ownership.

Renovate proposes pins for Docker dependencies it recognizes in Kubernetes,
Helm values, and Kustomize files. Review proposals before merging. Values
inherited from a chart, post-renderers, and generated resources still need
manual review. Flux bootstrap and CRD manifests are excluded from this rule.
