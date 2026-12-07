# github-actions

A collection of GitHub Action workflows to extend from.

- `attest`: signs build provenance for an image pushed by `docker` in a public GitHub repository, verifiable with `gh attestation verify oci://<image> --owner <owner> --signer-repo dargmuesli/github-actions`, requiring the `attestations: write` and `id-token: write` permissions
- `browserslist-regex`: creates a useragent regular expression matching [browserslist](https://github.com/browserslist) targets
- `ci-optimization`: optimizes CI by analyzing pull requests
- `comment-preview`: creates or updates a pull request comment linking a preview deployment, such as the `DEPLOYMENT_URL` output of `deploy-cloudflare-pages`, requiring the `pull-requests: write` permission
- `dargstack-rgen`: validates the README of a [dargstack](https://github.com/dargstack) project
- `deploy-cloudflare-pages`: deploys a build artifact to [Cloudflare pages](https://pages.cloudflare.com/), outputting its `DEPLOYMENT_URL`
- `docker`: builds a Docker project, optionally uploading artifacts
- `ghcr-cleanup`: deletes all but the newest untagged images from the GitHub Container Registry, keeping images a tag still references, requiring the calling repository to have the Admin role under the package's "Manage Actions access" settings, and best scheduled at least weekly so its manifest cache stays warm
- `image-scan`: scans the newest released image for fixable vulnerabilities in OS packages and, when one is found and an upstream base image has been rebuilt since, pushes a release commit that refreshes the base image digests pinned in the Dockerfile
- `lock_file-maintenance`: maintains lock files for package managers
- `release-schedule`: pushes a release commit if no other commits have been pushed for a week
- `release-semantic`: run a [semantic release](https://github.com/semantic-release)
