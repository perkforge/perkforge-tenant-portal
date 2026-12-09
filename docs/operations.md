# Physical restore approval gates

The physical Portal is enrolled and active. This source update selects the normally
published v0.8.0 offline Janus preview image while preserving the existing pinned
inventory baseline and all runtime permissions. Publishing configuration alone does
not update the live image; coordinate exact enrollment/platform pins and verify
runtime acceptance. The original prerequisites below are retained as a checklist,
not a claim that the current deployment remains paused.

Before enrolling this activation candidate:

1. Publish and verify the app config release, then coordinate exact enrollment and
   platform release pins. Keep the ownership chain paused while preparing prerequisites.
2. Enrollment must supply scoped namespaces/accounts, admission and network policy,
   private GHCR pull Secret `portal-registry-existing`, OIDC Secret
   `portal-oidc-existing`, and public CA ConfigMap `portal-identity-ca`. Verify image
   admission and authenticated pull without exposing credentials.
3. Approve DNS/TLS/ingress for `portal.perkforge.home.arpa`, resolve Keycloak from
   tenant pods without hostAliases, and trust its public CA with TLS verification on.
   Register exact callback `https://portal.perkforge.home.arpa/auth/callback` and web
   origin `https://portal.perkforge.home.arpa` on confidential client `portal-local`.
   Preserve audience `portal-local` and the reviewed `platform-admins` server policy.
4. Verify physical worker labels/capacity and negative scheduling/security cases.
   The chart requires the worker label and excludes control-plane/master labels.
   Budget remains one Recreate replica, requests 25m/64Mi, limits 250m/192Mi.
5. Review and publish the app configuration, then coordinate the released enrollment
   pin and unpause through the approved Git rollout. No credentials, ESO readiness,
   DNS or live capacity are presumed by this source change. Then
   test health, TLS, intended admin login, unauthorized denial, logout/session behavior
   and runtime isolation. Offline renders do not prove these live acceptance gates.

Rollback/containment: pause the owning reconciliation chain first; use reviewed Git
pins and explicit enable/suspend settings. Do not roll back to VM endpoints or infer
permission to delete namespaces/secrets. A restart signs users out; Portal has no
persistent storage. Nextcloud and its transfer/configuration are outside this change.
CI/workflow settings remain unchanged. Run local checks even when hosted CI is paused:

```sh
helm lint bundles/portal/chart
python3 -m unittest discover -s tests -v
python3 -m unittest discover -s scripts -p 'test_*.py' -v
```

## Historical VM/Fleet operations (not physical deployment instructions)

The following records describe older VM/Fleet releases only. Do not use their image,
identity, host mappings, namespace, credential names or activation state for physical
restoration; the physical contract above and `gitops/README.md` take precedence.

# Inactive preview and approval gates

No deployment exists from this change. The application values pin the Actions-published
v0.2.0 image; enabled remains false. Do not apply the rendered output.
With Helm3 and Python3/PyYAML installed, run:

```
helm lint bundles/portal/chart
python3 -m unittest discover -s tests -v
```

Tests render offline using synthetic digest/host/secret names and assert default
inactivity, required configuration, namespaced ownership and runtime hardening.
The fixture image digest is never a deployment recommendation. No chart dependencies
are downloaded. No Docker, cluster or external identity/GitLab calls are necessary.

Before activation: inspect fresh lab capacity; approve namespace/project/budget and
network controls; build and scan the application image then pin its verified digest;
review TLS hostname/ingress; provision a narrow OIDC confidential client with exact
callback URI, API audience, tenant-reader role and Home group mapping; securely
create its referenced secret; then review/pin this repository's exact commit in a
scoped paused platform GitRepo. Approve enablement and unpause separately. Never
resume paused Keycloak just to exercise this chart. GitLab remains disabled.

Liveness/readiness report process availability, not identity or GitLab health.
Restart/rollout signs users out; no persistent data exists. Roll back by an approved
Git pin change; do not infer authorization to uninstall or delete Home resources.

References: https://fleet.rancher.io/reference/ref-fleet-yaml and
https://helm.sh/docs/chart_template_guide/values_files/ .

For an offline application preview, use `-f bundles/portal/values.yaml` with ordinary
`helm template`, the selected namespace, and a synthetic digest only in tests. No
platform ConfigMap lookup is required. The platform repo separately validates these
inputs and enforces its runtime constraints; passing chart tests is not deployment
approval or proof of live enforcement. Fleet release-storage permissions remain an
activation gate owned outside this application repository.

## Prepared image pin

Release: [v0.2.0](https://github.com/perkforge/perkforge-portal/releases/tag/v0.2.0).
Source: `97efc86121e3f121e852f54e6b65665a7d68acec`.
[Main Actions run 40586703759](https://github.com/perkforge/perkforge-portal/actions/runs/40586703759)
published both the version and full-SHA tags with manifest digest
`sha256:2e07afbb31fd462911a365893d05796090883464560478bd70179466af5b17b7`.
This is the registry artifact, not the earlier locally preloaded image.

The package must remain private. The application references only the existing
`portal-ghcr` imagePullSecret in its release namespace; the platform provisions and
rotates its credential separately. No Secret object or credential belongs in this
repository. Authenticated pull verification remains an activation gate, requiring
separate credential-provisioning approval. The runtime does not mount this Secret;
the kubelet uses it for registry authentication. Production JS dependencies passed
npm audit and the image passed an isolated smoke check; no OS vulnerability scan or
live OIDC integration is claimed. Platform image admission and tenant values must pin
this same digest. Merging alone must not enable portal.

## Local identity CA

The reviewed local values reference an existing public CA ConfigMap, `portal-identity-ca`,
and map only `keycloak.local-lab.test` to the current internal ingress Service address
`10.43.163.193`. These are ordinary runtime inputs; the chart creates no CA, credentials,
DNS server or policy. Platform independently validates the exact mount, environment
and host mapping. Revalidate the address if the ingress Service is recreated.
Node loads `/etc/portal/identity-ca/ca.crt` through `NODE_EXTRA_CA_CERTS`; TLS verification
remains enabled. No private CA key is mounted. Restart the application after CA rotation.
The bundle remains disabled until operator credential, ingress and identity checks pass.

## Approved initial activation

The reviewed bundle now enables exactly one portal replica with the existing v0.2.0
immutable digest. Platform registration remains independently pinned and paused until
its activation change is merged. Identity/TLS/credentials and positive/negative server
dry-runs were verified first. GitLab remains disabled; successful Home-user login and
actual kubelet image pull are post-activation acceptance checks, not claimed results.
The reusable chart default remains disabled.

Platform-admin access uses the v0.4.0 image published from source commit
`5781db4d30af635f4ced0602619b0b8635682af1` by [the normal checked-image publisher](https://github.com/perkforge/perkforge-portal/actions/runs/43551607257).
It requires the exact signed `/platform/admins` group without a tenant role.
Coordinate the same digest in the platform runtime contract before selecting this
configuration release. Historical releases remain unchanged; dev stays inactive.

## LikeC4 identity document rollout

The v0.4.0 image bundles the reviewed identity lifecycle and official LikeC4 renderer at build time. It is the same checked image for every target; only deployment inputs vary. Open `/#/explore/identityLifecycle` to review node installer, bootstrap, human, GitOps, OpenBao/ESO and tenant workload identities. Future external workload/RDS identity remains explicitly planned. This is sanitized documentation, not live security evidence. No runtime privileges, credentials, egress or auth policies change. Config publication alone does not promote enrollment; coordinate the matching runtime-contract image allowlist and published config ref.

## GitOps enrollment inventory (inactive until promoted)

The chart can deliver a generated inventory ConfigMap through the namespaced
deployer identity; this PR adds no ServiceAccount, RBAC, network rule or external
runtime call. Current deployer permissions do not allow ConfigMaps, and current
runtime admission permits only the identity CA mount/environment. A separately
reviewed exact-object ConfigMap permission and admission extension is required
before activation; do not widen access or disable admission to make this render.
Default inventory mode is disabled. Do not enable with an image predating the
Portal inventory reader. App image and config release promotion remain separate.

After publishing the reviewed enrollment producer, materialize the input using:

```sh
python3 scripts/inventory_values.py --checkout /path/to/enrollment-checkout \
  --tag vX.Y.Z --selector local-nextcloud-portal \
  --output gitops/clusters/local/enrollment-inventory.values.yaml
```

Add the generated file to the cluster's existing `portal-cluster` ConfigMap
generator as a separate key, and append a HelmRelease `valuesFrom` entry for that
key after ordinary cluster values. Never paste inventory manually. CI verifies
every generated cluster file against its published tag/resolved commit and exact
artifact bytes; chart and reader both check SHA256. The chart mounts it read-only
at the fixed path and rolls the pod on hash changes. The image stays BODA.

Updating the desired enrollment requires regenerating/publishing the dependent
app configuration through PR, not a separate runtime snapshot task. Stale files
cannot silently pass CI. Runtime observations still require their own narrow
reader; this content proves only declared source selection, not tenant identity,
user membership or successful deployment. No inventory input is enabled by this
chart change alone.

## Published-source baseline and identity observations

The preceding v0.7.1 baseline selected checked image `sha256:1aff18f27bb6a2354661ddf89664b686796a01387658d6f0ed134114786b02a8`
(source `12aee8f7deee1aed81bb40430994f5dc2bb6de78`) and generated inventory from
enrollment v2.4.0 commit `49839241472c17e73b0562d43983d07347b26f58`.
This is a labeled immutable **published-source baseline**, not the cluster's
current root or reconciliation inventory. Enrollment pins Portal configuration,
so its baseline's own Portal application reference may lag the activated config.
Never infer live/desired-current state from it. A truthful live source bridge
remains separate work. No customer tenant/user inventory is claimed.

Configuration CI verifies exact source bytes and actual HelmRelease valuesFrom
wiring. Developer/default environments remain disabled. Runtime deployment
requires coordinating enrollment/platform release pins and the reviewed exact
image/admission contract, after the active Mattermost promotion window.

The preceding v0.7.1 artifact includes verified-session protection for all compiled
architecture assets and the reviewed current identity/logging snapshot. Public
access remains limited to the independent sign-in bootstrap and health/auth routes.
Actual activation and owner-browser acceptance are separate from this source pin.

The v0.7.1 artifact includes the dated scoped-logging identity checkpoint, all
reviewed delivery workflow inventory and generic backup/restore flows. Its
source also contains explicitly unsaved tenant-request preview code and a
membership execution contract, not delivered CRUD. This configuration adds no
preview context digest/mount, so previews remain unavailable; no identity,
permission or session-auth setting changes. Normal publisher run 43620774611
verified checked-build, source-tag and version-tag digest agreement.

The final model records Viewer-only tenant log mapping, bounded native denial proof, retained cursor migration and writer-health alert limits. Actual tenant-human login, wider lifecycle and lossless/restart guarantees remain explicitly unverified. This pin changes no identity setting, preview input or other runtime configuration.

## Portal v0.8.0 source selection

Local selects the published v0.8.0 Janus offline preview image `sha256:2b9190d8050ed21f2047fc8e13de36809fe16f3076c56236f14447aa3edf6c4f` (source `d537ea08261646b667e58d14204f1b88b8409bd6`). Publisher run 48200137495 verified source/version digest agreement. This is a version-selection proposal only; no runtime permissions, identity settings, inventory baseline or activation gates change. Live exposure and acceptance remain unverified.

The image selection in #34 was merged as a `chore:` and release-please skipped
creating a configuration release. Treat a changed runtime image digest as a
release-worthy `fix:` or `feat:` according to its change scope. Publish the
configuration release through the normal reviewed release PR before coordinating
enrollment and platform version selections. Do not infer deployment from a
successful configuration workflow alone.
