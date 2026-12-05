# Copyright 2024 Google LLC
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#     https://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

# ONE/DFO: Each base image is pinned to its multi-arch index digest. To move a
# pin, take the `Digest` line of `docker buildx imagetools inspect <tag>`.
# Dependabot's docker updates bump the digests.

# #### Stage 1: Build mixer. ####
FROM golang:1.26-bookworm@sha256:ea47ee45f1284d60f9cc09cb2c3bb4f508c256b640bd8bb30342ff13d1adcb52 AS mixer

WORKDIR /workspace

# Install the protobuf compiler and Go plugins.
RUN apt-get update \
    && apt-get install -y protobuf-compiler \
    && go install google.golang.org/protobuf/cmd/protoc-gen-go@v1.30.0 \
    && go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@v1.3.0

COPY mixer/go.mod mixer/go.sum ./
RUN go mod download -x

# Copy files
COPY mixer/proto/ proto
COPY mixer/internal/ internal
COPY mixer/cmd/ cmd
COPY mixer/esp/ esp
COPY mixer/deploy/featureflags/ deploy/featureflags

# >>> DFO bake-in (custom_dc/dfo) >>>
# ONE/DFO: Apply the DFO mixer patches. A patch that does not apply fails the build.
COPY custom_dc/dfo/patches/mixer/ /tmp/dfo-mixer-patches/
RUN for p in /tmp/dfo-mixer-patches/*.patch; do \
        [ -e "$p" ] || continue; \
        git apply --verbose "$p" || exit 1; \
    done
# <<< DFO bake-in <<<

# Build protobuf.
RUN protoc \
    --include_source_info \
    --include_imports \
    --proto_path=proto \
    --go_out=paths=source_relative:internal/proto \
    --go-grpc_out=paths=source_relative:internal/proto \
    --go-grpc_opt=require_unimplemented_servers=false \
    --experimental_allow_proto3_optional \
    --descriptor_set_out mixer-grpc.pb \
    proto/*.proto proto/**/*.proto

# Build mixer.
RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o bin/mixer cmd/main.go


# #### Stage 2: Build python server (website). ####
FROM --platform=linux/amd64 python:3.11.14-slim@sha256:c8271b1f627d0068857dce5b53e14a9558603b527e46f1f901722f935b786a39 as py-servers

ARG PIP_DISABLE_PIP_VERSION_CHECK=1
ARG PIP_NO_CACHE_DIR=1

WORKDIR /workspace

# Install git which is needed to install web server requirements
RUN apt-get update && apt-get -y upgrade && apt-get install -y git

# Copy requirements.
COPY server/requirements.txt ./server/requirements.txt

# Create a virtual env and install requirements.
RUN python -m venv ./venv
ENV PATH="/workspace/venv/bin:$PATH"
RUN pip3 install --no-cache-dir --upgrade pip setuptools \
    && pip3 install --no-cache-dir -r /workspace/server/requirements.txt

# Copy website app script.
COPY web_app.py ./web_app.py
# Copy server module.
COPY server/. ./server/
# Copy the shared module.
COPY shared/. ./shared/


# #### Stage 3: Build static website assets. ####
# ONE/DFO: Stays on Node 20 because canvas 2.11.2 in static/package.json has no
# prebuilt binaries past Node 20. Move it to Node 24 in the upstream sync that
# moves canvas to devDependencies. Only the built assets leave this stage.
FROM --platform=linux/amd64 node:20@sha256:8f693eaa7e0a8e71560c9a82b55fd54c2ae920a2ba5d2cde28bac7d1c01c9ba5 as static

WORKDIR /workspace

# Insall npm dependencies.
COPY packages/web-components/package.json ./packages/web-components/package.json
COPY packages/web-components/package-lock.json ./packages/web-components/package-lock.json

COPY packages/client/package.json ./packages/client/package.json
COPY packages/client/package-lock.json ./packages/client/package-lock.json

COPY static/package.json ./static/package.json
COPY static/package-lock.json ./static/package-lock.json

RUN npm --prefix /workspace/packages/web-components ci --omit=dev \
    && npm --prefix /workspace/packages/client ci \
    && npm --prefix /workspace/static ci --omit=dev

# Build static assets.
COPY packages/. ./packages/
COPY static/. ./static/
WORKDIR /workspace/static
RUN npm run-script build


# >>> DFO bake-in (custom_dc/dfo) >>>
# ONE/DFO: Build the DFO prototyping Next.js app (custom_dc/dfo/prototypes).
# Isolated stage; upstream never edits this. See custom_dc/dfo/README.md.
FROM --platform=linux/amd64 node:24-bookworm@sha256:9a870218441ce75f25e49dff2ab2a8eefd47004b77da810b4b51986adf4cffcc AS dfo-dcp

WORKDIR /workspace/custom_dc/dfo/prototypes

# Copy manifests first for layer caching; then install (full — next build needs devDeps).
# No dependency needs its install scripts for the build or at runtime.
COPY custom_dc/dfo/prototypes/package.json custom_dc/dfo/prototypes/package-lock.json ./
RUN npm ci --ignore-scripts

# Copy source and build the standalone bundle.
COPY custom_dc/dfo/prototypes/ ./
# Wire /prototype/search to the live Search API. This is a NEXT_PUBLIC_* var, so
# it is inlined into the browser bundle at build time — a runtime env on Cloud Run
# cannot flip it. Set to 0 (--build-arg NEXT_PUBLIC_USE_SEARCH_API=0) to bake a
# fixtures-only image. /api/search is rewritten to dfo-apis and needs no key here.
# GEMINI_API_KEY (or GOOGLE_API_KEY) is read at runtime by /api/similarity, which
# falls back to pseudo-embeddings without it, and by /api/skill-compare
# (lib/skillAgent.ts), which returns an error without it.
ARG NEXT_PUBLIC_USE_SEARCH_API=1
ENV NEXT_PUBLIC_USE_SEARCH_API=${NEXT_PUBLIC_USE_SEARCH_API}
# The website origin that next.config.mjs bakes into the /api/search and
# /api/datasets rewrites. Required: next.config.mjs throws when it is empty.
ARG DFO_SITE_ORIGIN
RUN npm run build
# <<< DFO bake-in <<<

# #### Stage 4: Envoy binary. ####
FROM --platform=linux/amd64 envoyproxy/envoy:v1.31.0@sha256:2bf7f042e3960e3904864cb09c174498e20a06859a5c394b7e3a6528a649b1da AS envoy


# #### Final stage: Runtime env. ####
FROM --platform=linux/amd64 python:3.11.14-slim@sha256:c8271b1f627d0068857dce5b53e14a9558603b527e46f1f901722f935b786a39 AS runner

# Copy envoy binary.
COPY --from=envoy /usr/local/bin/envoy /usr/local/bin/envoy

# Apply security patches for OS base packages and install nginx
RUN apt-get update && apt-get upgrade -y \
    && apt-get install -y --no-install-recommends nginx \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

ARG MIXER_HASH=""
ARG WEBSITE_HASH=""

ENV MIXER_HASH=$MIXER_HASH \
    WEBSITE_HASH=$WEBSITE_HASH


# Env defaults.
ENV WEBSITE_MIXER_API_ROOT=http://127.0.0.1:8081 \
    ENV_PREFIX=Compose \
    FLASK_ENV=custom \
    ENABLE_ADMIN=false \
    DEBUG=false \
    USE_SQLITE=false \
    USE_CLOUDSQL=false \
    DC_API_ROOT=https://api.datacommons.org \
    ENABLE_MODEL=true \
    DC_TYPE=custom \
    RESOLVE_WITH_SPANNER_EMBEDDINGS=true

WORKDIR /workspace

# Copy scripts, dependencies and files from build stages and from local file system.
# Mixer.
COPY --from=mixer /workspace/bin/ bin
COPY --from=mixer /workspace/esp/ esp
COPY --from=mixer /workspace/internal/ internal
COPY --from=mixer /workspace/deploy/featureflags deploy/featureflags
COPY --from=mixer /workspace/mixer-grpc.pb .
# nginx.
COPY build/cdc_services/nginx.conf .
# Website server.
COPY --from=py-servers /workspace/ .
# Static website assets.
COPY --from=static /workspace/server ./server

# Copy executable script.
COPY build/cdc_services/run.sh .
COPY build/cdc_services/update_dcp_flags.py .

# >>> DFO bake-in (custom_dc/dfo) >>>
# ONE/DFO: Copy the standalone Next.js build into the runtime image.
# standalone/ already contains server.js + a minimal node_modules (no runtime npm install needed).
COPY --from=dfo-dcp /workspace/custom_dc/dfo/prototypes/.next/standalone /workspace/custom_dc/dfo/prototypes/
COPY --from=dfo-dcp /workspace/custom_dc/dfo/prototypes/.next/static     /workspace/custom_dc/dfo/prototypes/.next/static
COPY --from=dfo-dcp /workspace/custom_dc/dfo/prototypes/public           /workspace/custom_dc/dfo/prototypes/public
COPY custom_dc/dfo/start.sh custom_dc/dfo/nginx-app.conf      /workspace/custom_dc/dfo/
# The runtime base ships no `node` binary, so copy it from the build stage.
# The dfo-dcp stage (node:24-bookworm) is Debian 12 (glibc 2.36). The
# python:3.11.14-slim runtime is Debian 13.3 (glibc 2.41) and ships libstdc++
# and libgcc. A newer glibc runs binaries built against an older one.
COPY --from=dfo-dcp /usr/local/bin/node /usr/local/bin/node
# <<< DFO bake-in <<<

# Make script executable.
RUN chmod +x run.sh

# Add virtual env to the path.
ENV PATH="/workspace/venv/bin:$PATH"

# Set the default command to run the script.
CMD ./run.sh
