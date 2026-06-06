# titan-ci-templates

A shared-CI / reusable-pipeline library for the Titan e2e rig. Consumed by
`hadamrd/titan-e2e-fixture` pipelines via a `libraries:` block, and as the
second repo in the multi-repo-checkout e2e. See `vars/ci.groovy`.

Created for issue #1228 (prove `libraries:` + multi-repo checkout e2e).
