# Changelog

All notable changes to this project will be documented in this file.

Please choose versions by [Semantic Versioning](http://semver.org/).

* MAJOR version when you make incompatible API changes,
* MINOR version when you add functionality in a backwards-compatible manner, and
* PATCH version when you make backwards-compatible bug fixes.

## Unreleased

- chore: update github.com/bborbe/errors to v1.7.5, github.com/bborbe/http to v1.29.3, github.com/bborbe/log to v1.7.13, github.com/bborbe/metrics to v0.6.19, github.com/bborbe/run to v1.13.3, github.com/bborbe/sentry to v1.11.5, github.com/bborbe/service to v1.12.6, github.com/bborbe/time to v1.27.33, github.com/onsi/ginkgo/v2 to v2.41.1, github.com/onsi/gomega to v1.47.7, k8s.io/api to v0.38.0

## v0.4.5

- chore: update github.com/bborbe/errors to v1.7.3, github.com/bborbe/http to v1.29.1, github.com/bborbe/k8s to v1.17.3, github.com/bborbe/log to v1.7.12, github.com/bborbe/metrics to v0.6.18, github.com/bborbe/run to v1.13.2, github.com/bborbe/sentry to v1.11.3, github.com/bborbe/service to v1.12.4, github.com/bborbe/time to v1.27.32, k8s.io/api to v0.37.4

## v0.4.4

- chore: update Go to 1.27.5 and github.com/bborbe/errors to v1.7.2, github.com/bborbe/http to v1.29.0, github.com/bborbe/k8s to v1.17.1, github.com/bborbe/run to v1.13.1, github.com/bborbe/sentry to v1.11.2, github.com/bborbe/service to v1.12.3, github.com/onsi/ginkgo/v2 to v2.36.0, github.com/onsi/gomega to v1.45.0, k8s.io/apimachinery to v0.39.0-alpha.0

## v0.4.3

- chore: update github.com/bborbe/http to v1.28.3, github.com/bborbe/k8s to v1.17.0, github.com/bborbe/log to v1.7.11, github.com/bborbe/metrics to v0.6.16, github.com/bborbe/time to v1.27.31, github.com/onsi/ginkgo/v2 to v2.35.0

## v0.4.2

- chore: update github.com/bborbe/errors to v1.7.1, github.com/bborbe/http to v1.28.1, github.com/bborbe/k8s to v1.16.2, github.com/bborbe/log to v1.7.10, github.com/bborbe/metrics to v0.6.15, github.com/bborbe/run to v1.13.0, github.com/bborbe/sentry to v1.11.1, github.com/bborbe/service to v1.12.2, github.com/bborbe/time to v1.27.30, k8s.io/api to v0.37.3

## v0.4.1

- chore: remove 19 stale vulnerability ignore IDs
- ci: install Trivy from a pinned, checksum-verified release tarball so the test job stops failing on the removed `apt-key` helper

## v0.4.0

- feat: bump github.com/bborbe/k8s to v1.15.0, so the watcher now delivers the secrets that already exist at startup and re-lists every 5 minutes instead of only reacting to changes. A restarted pod therefore provisions its target namespace immediately rather than waiting for each source Secret to be rewritten.
- feat: add `k8s_secret_syncer_last_update_timestamp_seconds{namespace}`, set on every successful delivery, and log each delivery as `reconcile namespace=<ns> secret=<name> action=<created|updated>`. The gauge is deliberately not pre-initialised, so an absent series means the process is gone and a zero does not fire a false staleness alert.

## v0.3.1

- chore: update Go to 1.27.4 and github.com/bborbe/http to v1.26.34, github.com/bborbe/log to v1.7.9, github.com/bborbe/metrics to v0.6.12, github.com/bborbe/time to v1.27.28

## v0.3.0

- feat: `make build` resolves `BUILD_TARGET` from a bounded sun probe - sun when reachable, local docker as the fallback. An explicit `BUILD_TARGET` always wins, and the decision prints at parse time so it is visible under `make -n`

## v0.2.3

- chore: update github.com/bborbe/errors to v1.6.6, github.com/bborbe/http to v1.26.33, github.com/bborbe/k8s to v1.14.33, github.com/bborbe/log to v1.7.8, github.com/bborbe/metrics to v0.6.11, github.com/bborbe/run to v1.11.11, github.com/bborbe/sentry to v1.10.7, github.com/bborbe/service to v1.11.3, github.com/bborbe/time to v1.27.27, github.com/onsi/ginkgo/v2 to v2.34.0, k8s.io/api to v0.37.2

## v0.2.2

- chore: restate the do-not-merge contract in the gate workflow

## v0.2.1

- fix: keep the rootless BuildKit build container startable. `allowPrivilegeEscalation: false` and `capabilities.drop: ["ALL"]` on that container stop `rootlesskit` from installing its uid/gid map (`newuidmap: operation not permitted`), so every cluster build died at startup; both are removed and the reason is recorded in `hack/build-job.yaml`. Also hardened the clone path: the token is scoped to its origin host, deleted on the error path as well as the success path, and refused over a non-https URL; `REF` can no longer be read as a git option; and `__CONTEXT__` is listed in the template's token table

## v0.2.0

- feat: build the image on a Kubernetes cluster with `make build BUILD_TARGET=<cluster> REF=<sha> VERSION=<tag>`, keeping the default local arm unchanged. `hack/build-cluster.sh`, `hack/cluster-alias.sh` and `hack/build-job.yaml` are vendored from `bborbe/agent-task-executor`; `check-version-tag` and `check-go-mod` stay local-arm prerequisites, since they describe the local HEAD rather than the commit the cluster builds
- chore: bump `golang.org/x/net` to v0.62.0 to clear `make vulncheck` — GO-2026-6860 and GO-2026-6866 are newly surfaced against v0.61.0 and present on master too, so this is a pre-existing advisory rather than a change in this PR

## v0.1.19

- chore: update github.com/bborbe/metrics to v0.6.8

## v0.1.18

- chore: update Go to 1.27.3 and github.com/bborbe/sentry to v1.10.5

## v0.1.17

- chore: update github.com/bborbe/http to v1.26.30, github.com/bborbe/k8s to v1.14.23, github.com/bborbe/service to v1.11.0, github.com/bborbe/time to v1.27.17

## v0.1.16

- chore: update Go to 1.27.2 and github.com/bborbe/errors to v1.6.3, github.com/bborbe/http to v1.26.29, github.com/bborbe/k8s to v1.14.22, github.com/bborbe/log to v1.7.4, github.com/bborbe/metrics to v0.6.7, github.com/bborbe/run to v1.11.2, github.com/bborbe/sentry to v1.10.4, github.com/bborbe/service to v1.10.16, github.com/bborbe/time to v1.27.16, github.com/onsi/ginkgo/v2 to v2.33.1, github.com/onsi/gomega to v1.44.0, github.com/prometheus/client_golang to v1.25.0, k8s.io/api to v0.37.1

## v0.1.15

- fix: bump `osv-scanner` to v2.6.0 and `golang.org/x/net` to v0.60.0 so the Linux vulnerability gates stop failing. v2.3.1 pins `golang.org/x/tools` v0.38.0, whose SSA builder aborts with `unexpected expr: *ast.KeyValueExpr` on the promoted-field composite-literal key Go 1.27 permits in the Linux stdlib, so a repo on the old pin passes locally on darwin and fails only in Linux CI. `x/net` v0.58.0 carries `GO-2026-6603/6610/6611/6612/6617`, which fail both `vulncheck` and `trivy`.

## v0.1.14

- chore: update github.com/bborbe/errors to v1.6.1, github.com/bborbe/http to v1.26.26, github.com/bborbe/k8s to v1.14.19, github.com/bborbe/metrics to v0.6.3, github.com/bborbe/service to v1.10.13, github.com/bborbe/time to v1.27.14, k8s.io/apimachinery to v0.38.0

## v0.1.13

- chore: update Go to 1.27.1

## v0.1.12

- fix: `make build` refuses to stamp a version onto a tree that is not that version's tag (`check-version-tag`, escape hatch `ALLOW_UNTAGGED_BUILD=1`). `VERSION` defaults to the newest tag repo-wide, so an operator-run build from an untagged or older tree silently republishes under the newest tag. The guard compares `git describe --exact-match HEAD` against `$(VERSION)` and exits non-zero on mismatch.

## v0.1.11

- chore: update go module dependencies

## v0.1.10

- chore: update github.com/bborbe/k8s to v1.14.17, github.com/bborbe/metrics to v0.6.1, github.com/bborbe/run to v1.10.2, github.com/bborbe/sentry to v1.10.1, github.com/bborbe/service to v1.10.11, github.com/bborbe/time to v1.27.12, k8s.io/client-go to v1.5.2

## v0.1.9

- chore: update github.com/bborbe/errors to v1.6.0, github.com/bborbe/http to v1.26.25, github.com/bborbe/k8s to v0.0.0-00010101000000-000000000000, github.com/bborbe/log to v1.6.25, github.com/bborbe/metrics to v0.6.0, github.com/bborbe/run to v1.10.1, github.com/bborbe/sentry to v1.10.0, github.com/bborbe/service to v1.10.10, github.com/bborbe/time to v1.27.11, github.com/onsi/gomega to v1.43.0, k8s.io/api to v0.37.0, k8s.io/apimachinery to v0.37.0, k8s.io/client-go to v0.37.0

## v0.1.8

- chore: update github.com/bborbe/k8s to v1.14.13
## v0.1.7

- chore: update github.com/bborbe/k8s to v1.14.14

## v0.1.6

- chore: update Go to 1.27.0 and github.com/bborbe/errors to v1.5.20, github.com/bborbe/http to v1.26.24, github.com/bborbe/k8s to v1.14.12, github.com/bborbe/log to v1.6.24, github.com/bborbe/metrics to v0.5.15, github.com/bborbe/run to v1.9.37, github.com/bborbe/sentry to v1.9.27, github.com/bborbe/service to v1.10.9, github.com/bborbe/time to v1.27.10, github.com/onsi/ginkgo/v2 to v2.32.1, k8s.io/api to v0.36.4, k8s.io/apimachinery to v0.36.4, k8s.io/client-go to v0.36.4

## v0.1.5

- fix: Emit a `version` label on `build_info` by migrating to shared `github.com/bborbe/metrics` and dropping the private `pkg/libmetrics` copy. The local copy registered a bare unlabelled `Gauge`, and the fleet `BuildStale` rule selects `build_info{version!~"^v[0-9]+[.][0-9]+[.][0-9]+$"}` — PromQL treats an absent label as `""`, which does not match, so every label-less series stayed permanently in scope and re-fired 14 days after each rebuild. Tagged releases now self-exempt while untagged builds (`v0.1.4-3-gabc1234`) stay correctly covered.

## v0.1.4

- chore: Bump errcheck to v1.20.0 and golangci-lint to v2.13.1 for Go 1.27 support
## v0.1.3

- chore: Ignore the generated /vendor/ dir — `make build` vendors it via check-go-mod (matching the trading repo's Makefile.docker), `make precommit` removes it again via ensure, and it is never tracked; leaving it unignored made `git add .` liable to commit the whole vendor tree
- chore: Update Go from 1.26.5 to 1.26.6 (go.mod, Dockerfile, CI) and golang.org/x/mod from v0.37.0 to v0.40.0 to clear the vulncheck failures blocking CI

## v0.1.2

- fix: mask SentryDSN in the startup argument dump with display:"length"
- fix: register the missing /setloglevel/{level} and /gc admin endpoints
- docs: add a License section to the README

## v0.1.1

- chore: Refresh build to clear the critical BuildStale alert on quant — the v0.1.0 image was 23 days old; BUILD_DATE and BUILD_GIT_VERSION are baked in at image build time, so only a rebuilt image resets build_info
- chore: Reformat the go.mod exclude directive to block form, as applied by go-modtool fmt in make precommit

## v0.1.0

- Extract k8s-secret-syncer from the trading monorepo into a dedicated public repo (publish-only image)
- Decouple from trading/lib (kafka-free metrics vendored into pkg/libmetrics)
