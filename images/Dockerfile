# OpenShell sandbox image layered on the Omnigent host-openshell target.
# Build omnigent-host-openshell-base:latest from deploy/docker/Dockerfile first.

FROM omnigent-host-openshell-base:latest

ARG NPM_CONFIG_REGISTRY=
ENV NPM_CONFIG_REGISTRY=${NPM_CONFIG_REGISTRY}
ENV TMPDIR=/tmp

# The base image supplies Node and the other harness CLIs; only OpenCode is
# additional to this POC image.
RUN npm install -g --no-audit --no-fund opencode-ai \
 && npm cache clean --force \
 && git config --system --replace-all credential.helper \
      '!f() { [ "$1" = get ] || return 0; [ -n "$GH_TOKEN" ] || return 0; printf "username=%s\npassword=%s\n" "${GIT_USERNAME:-x-access-token}" "$GH_TOKEN"; }; f'

# Keep the POC-specific CLI settings readable and writable by OpenShell's
# sandbox account without changing ownership of the base image's venv.
RUN install -d -o sandbox -g sandbox \
      /sandbox/.gemini/antigravity-cli \
      /sandbox/.codex \
      /sandbox/.config/opencode \
 && printf '{"modelProvider":"gemini","trustedWorkspaces":["/sandbox/workspace"]}\n' \
      > /sandbox/.gemini/antigravity-cli/settings.json \
 && printf 'model = "gpt-6-luna"\nmodel_reasoning_effort = "medium"\n' \
      > /sandbox/.codex/config.toml \
 && chown sandbox:sandbox \
      /sandbox/.gemini/antigravity-cli/settings.json \
      /sandbox/.codex/config.toml

COPY images/policy.yaml /etc/openshell/policy.yaml
COPY --chown=sandbox:sandbox images/opencode.json /sandbox/.config/opencode/opencode.json
