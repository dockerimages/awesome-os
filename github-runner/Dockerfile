# SPDX-License-Identifier: BSD-3-Clause
# dockerimages/awesome-os — github-runner/Dockerfile
# Legacy Docker/OCI runner container hosting awesome-os/github-runner + awesome-os/github-hooks
FROM ghcr.io/dockerimages/holo-e2e-runner:latest
LABEL org.opencontainers.image.source="https://github.com/dockerimages/awesome-os" \
      org.opencontainers.image.description="AwesomeOs sovereign GitHub Actions runner with github-hooks whitelist"
ENV AWESOME_GITHUB_HOOKS_DIR=/opt/awesome-os/github-hooks/hooks \
    GIT_LFS_SKIP_PUSH=1
WORKDIR /workspace
