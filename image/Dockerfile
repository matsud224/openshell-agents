FROM node:26-bookworm
SHELL ["/bin/bash", "-c"]

RUN (type -p wget >/dev/null || (apt update && apt install wget -y)) \
  && mkdir -p -m 755 /etc/apt/keyrings \
  && out=$(mktemp) && wget -nv -O$out https://cli.github.com/packages/githubcli-archive-keyring.gpg \
  && cat $out | tee /etc/apt/keyrings/githubcli-archive-keyring.gpg > /dev/null \
  && chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg \
  && mkdir -p -m 755 /etc/apt/sources.list.d \
  && echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | tee /etc/apt/sources.list.d/github-cli.list > /dev/null \
  && apt update \
  && apt install gh -y

RUN npm install -g @openai/codex && codex --version
RUN curl -fsSL https://claude.ai/install.sh | bash \
  && cp -L /root/.local/bin/claude /usr/local/bin/claude \
  && chmod 755 /usr/local/bin/claude && /usr/local/bin/claude --version
COPY codex-in-openshell /usr/local/bin/codex-in-openshell
RUN chmod 755 /usr/local/bin/codex-in-openshell

RUN groupadd -r sandbox && useradd -r -g sandbox sandbox && mkdir /sandbox && chown sandbox:sandbox /sandbox
USER sandbox

# Suppress auto update
RUN node -e 'const f="/sandbox/.claude.json";const fs=require("fs");const j=fs.existsSync(f)?JSON.parse(fs.readFileSync(f)):{};Object.assign(j,{hasCompletedOnboarding:true,theme:"dark"});fs.writeFileSync(f,JSON.stringify(j,null,2))'

WORKDIR /sandbox
ENTRYPOINT [ "bash" ]
