# GHCR release operation

The build workflow publishes the pinned image and verifies its digest. Changing GitHub Container Registry visibility is a separate organization-admin operation because the repository GITHUB_TOKEN is intentionally insufficient for package administration.

## Release steps

1. Run build-proofbench-sandbox on main and record the digest from the docker push step.
2. In the organization package settings, open qedrank-salad-port/proofbench-sandbox and set visibility to Public only after the pinned digest has passed the build and verification steps.
3. Run the manual validate-public-pull workflow with the exact digest. It accepts only an anonymous registry response of 200 or 307; 401, 403, or 404 is a release failure.

Example:

IMAGE=ghcr.io/szl-holdings/qedrank-salad-port/proofbench-sandbox
DIGEST=sha256:e5dc8990b01c83072466c6114aaa65abd7060028c2054555bb40f5786d4e6666
gh workflow run validate-public-pull.yml -R szl-holdings/qedrank-salad-port --ref main -f digest=$DIGEST

Optional direct probe:

curl --fail-with-body -sS -I \
  -H 'Accept: application/vnd.oci.image.manifest.v1+json' \
  "https://ghcr.io/v2/szl-holdings/qedrank-salad-port/proofbench-sandbox/manifests/$DIGEST"

Do not claim public availability from a successful push alone. Keep the digest in the release receipt and rerun the anonymous probe after any visibility change.
