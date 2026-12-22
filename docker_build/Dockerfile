# syntax=docker/dockerfile:1

# =============================================================================
# Coder workspace image with PHP build dependencies.
# Extends ghcr.io/haakco/coder-workspace-playwright (which itself extends
# coder-workspace). Inheriting from -playwright means PHP projects also get
# Chromium/Firefox/WebKit baked in for E2E browser testing without each
# template having to opt in. Shared by projects that use mise's PHP plugin
# to compile PHP from source: cb (CourierBoost), MacNan, tlm.
#
# Each -dev header maps to one or more PHP extensions (core or PECL):
#
#   Core (enabled via PHP_CONFIGURE_OPTIONS):
#     libxml2-dev          → xml, soap, dom, simplexml
#     libssl-dev           → openssl
#     libcurl4-openssl-dev → curl
#     libavif/jpeg/png/webp/xpm-dev + libfreetype6-dev → gd
#     libonig-dev          → mbstring
#     libzip-dev           → zip
#     libsqlite3-dev       → sqlite3, pdo_sqlite
#     libreadline-dev      → readline
#     libicu-dev           → intl
#     libbz2-dev           → bz2
#     libtidy-dev          → tidy
#     libxslt1-dev         → xsl
#     libsodium-dev        → sodium
#     libpq-dev            → pgsql, pdo_pgsql
#     libgmp-dev           → gmp
#     libldap2-dev         → ldap
#
#   PECL:
#     libmagickwand-dev    → imagick
#     librdkafka-dev       → rdkafka
#     libzstd-dev          → redis (optional zstd compression)
#
# Add more -dev packages here if PHP's ./configure starts failing for an
# extension we haven't covered yet.
# =============================================================================
ARG BASE_IMAGE_NAME=ghcr.io/haakco/coder-workspace-playwright
ARG BASE_IMAGE_VERSION=latest

# Declared globally because both stages verify the same set: the toolchain stage
# builds it, the final stage proves it still loads where the image ships it.
ARG PHP_EXTENSION_VERSIONS="8.3.38 8.5.13 8.6.0"

# Declared globally because a FROM may only use ARGs declared before the first
# FROM: the toolchain stage runs on a stable Ubuntu image, deliberately not on
# this image's base chain.
ARG TOOLCHAIN_IMAGE_NAME=ubuntu
ARG TOOLCHAIN_IMAGE_VERSION=26.04

# sccache is the estate's Rust compiler cache and the runner image owns the
# binary. The toolchain stage below is not built on this image's base chain, so
# it copies sccache in rather than inheriting it.
ARG SCCACHE_IMAGE_NAME=ghcr.io/haakco/actions-runner
ARG SCCACHE_IMAGE_VERSION=2
FROM ${SCCACHE_IMAGE_NAME}:${SCCACHE_IMAGE_VERSION} AS sccache-source

# -----------------------------------------------------------------------------
# Toolchain stage
#
# The PHP source compiles and the Rust toolchain are the expensive part of this
# image - a full rebuild measured 39m32s on 2026-11-21, 931s of it the two PHP
# compiles - and none of it depends on the layers above. Building them on a
# stable Ubuntu image keeps them out of the base image's invalidation path: when
# coder-workspace-playwright publishes a new digest (the weekly chain does that
# every Sunday night), the final stage re-runs its apt install and its COPY
# instead of recompiling PHP twice and every Rust tool.
# -----------------------------------------------------------------------------
FROM ${TOOLCHAIN_IMAGE_NAME}:${TOOLCHAIN_IMAGE_VERSION} AS toolchain

ARG APT_PROXY=""
# Cache-mount ids are scoped per architecture so an arm64 build never reuses an
# amd64 Cargo target or sccache object. A global ARG declared before FROM is not
# visible here, so this has to be redeclared inside the stage.
ARG TARGETARCH
ARG PHP_EXTENSION_VERSIONS
USER root
RUN rm -f /etc/apt/apt.conf.d/00apt-cacher-ng && \
    if [ -n "$APT_PROXY" ]; then \
      printf 'Acquire::http::Proxy "%s";\nAcquire::https::Proxy "%s";\n' \
        "$APT_PROXY" "$APT_PROXY" > /etc/apt/apt.conf.d/00apt-cacher-ng; \
    fi

# Build dependencies: the runtime libraries the final stage also installs, plus
# the compilers and code generators PHP's configure needs and the base image used
# to supply. Keep the library list in step with the final stage's.
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates curl gnupg git gettext build-essential pkg-config \
    autoconf automake bison flex re2c libtool ccache \
    zlib1g-dev libgd-dev \
    libxml2-dev libssl-dev libcurl4-openssl-dev \
    libavif-dev libjpeg-dev libpng-dev libwebp-dev libxpm-dev libonig-dev \
    libzip-dev libsqlite3-dev libreadline-dev \
    libicu-dev libfreetype6-dev libbz2-dev \
    libtidy-dev libxslt1-dev libsodium-dev \
    libpq-dev libgmp-dev libldap2-dev \
    libmagickwand-dev librdkafka-dev libzstd-dev \
    libgd3 \
    && rm -rf /var/lib/apt/lists/*

# mise drives the PHP plugin; sccache is the Rust compiler cache.
RUN curl -fsSL https://mise.jdx.dev/gpg-key.pub | gpg --dearmor -o /etc/apt/keyrings/mise-archive-keyring.gpg \
    && echo "deb [signed-by=/etc/apt/keyrings/mise-archive-keyring.gpg arch=$(dpkg --print-architecture)] \
       https://mise.jdx.dev/deb stable main" \
       | tee /etc/apt/sources.list.d/mise.list > /dev/null \
    && apt-get update && apt-get install -y --no-install-recommends mise \
    && rm -rf /var/lib/apt/lists/*
COPY --from=sccache-source /usr/local/bin/sccache /usr/local/bin/sccache
RUN mise --version && sccache --version

# -----------------------------------------------------------------------------
# PHP, compiled once here instead of in every workspace.
#
# Measured 2026-09-16 on a cold workspace: compiling PHP from source takes 804s -
# about half of a 1648s start - and every PHP workspace paid it again, because the
# toolchain lives on an ephemeral volume. The base image now bakes the shared
# toolchain at /opt/mise, outside the /home/coder PVC mount that would otherwise
# hide anything under the home directory; this image adds PHP to it, so one build
# serves every workspace of every PHP project.
#
# The versions are the pins the estate's PHP projects actually use, listed once: a
# bump is now a one-line change plus a rebuild, rather than a fresh source compile
# on every workspace start. Each version is its own layer so that bumping one does
# not discard the BuildKit cache for the others - a PHP compile is ~13 minutes.
#
# mise treats an installed tool as installed without rechecking how it was built,
# so these build settings must match what the projects expect.
#
# The extension set goes through the plugin's own extra_configure_options option,
# not through the environment. The plugin's mise_env hook does
#   set_env(env_vars, "PHP_EXTRA_CONFIGURE_OPTIONS", options.get(ctx, "extra_configure_options"))
# whenever that option is set, so a project's own PHP_EXTRA_CONFIGURE_OPTIONS - and
# anything exported here - is overwritten by it. An earlier revision exported the
# full set and set the option to just --with-sodium, so the option won and every
# baked PHP was missing ldap and xsl; the build's own assertion caught it.
#
# The options are those the projects supply in their own mise.toml, which a
# workspace build reads and this image build cannot: the union across the PHP
# projects is ldap, pgsql, sodium, xsl and zip (cb needs ldap/sodium/xsl/zip, tlm
# adds pgsql), and it is exactly what the -dev packages above provide.
#
# A project needing different flags is caught rather than silently wrong: mise
# will not recompile a baked tool, and each PHP project's mise enter hook verifies
# the extension set on every workspace start.
#
# PECL extensions are baked for the same reason. They are compile-time too - the
# plugin installs them through its own pecl_extensions option during the PHP
# build - and without them cb's composer install fails with 'it is missing from
# your system' for ext-imagick and ext-opentelemetry, leaving vendor/ absent and
# the workspace reporting a start error. The union of the PHP projects' PECL lists
# is igbinary, msgpack, redis, imagick, rdkafka, raphf, http, pcov, xdebug and
# opentelemetry, and the -dev packages above cover all of them.
#
# pecl_http, not http: the plugin builds the download URL from the name it is given as
# https://pecl.php.net/get/<name>, and the PECL package is called pecl_http. Asking for
# 'http' returns a 404 with "package 'http' does not exist", which the plugin reports only
# as "tar: Error is not recoverable" after a full source compile. The installed extension
# is still http.so - the name comes from the package itself - so the workspace sees the
# same extension either way. cb's own .mise/install-php-extensions.sh maps the two the
# same way, module http <- PECL package pecl_http.
#
#   PHP_EXTRA_CONFIGURE_OPTIONS  the extension set above, set through the plugin's
#                           extra_configure_options option
#   --with-sodium        sodium extension, set through the plugin's configure hook
#   HAAKCO_PIE_BEST_EFFORT  PIE verification is unreliable here and no project asks
#                           for PIE extensions, so a flaky check must not fail the
#                           install and trigger a rebuild on every workspace start.
#
# Every mise call here sets MISE_DATA_DIR. Without it mise uses its default data
# directory, and the plugin lands somewhere the later layers never look: the first
# version of this layer installed the plugin into ~/.local/share/mise, so
# /opt/mise/plugins stayed empty, the next RUN silently auto-installed mise's
# built-in jdx/vfox-php backend instead, and the build failed on a missing libgd
# because that backend does not install build dependencies. The PIE patch was
# skipped by its own [ -f ] guard for the same reason, which is why the guard is
# now an assertion.
#
# `mise config set -f` needs its file to exist. In a workspace it does, because the
# dotfiles config is already symlinked there before the startup script runs;
# nothing has created it at this point in the build, so it is touched first.
#
# The PIE patch is written with printf rather than a heredoc on purpose: a heredoc
# inside a RUN ends the instruction, so anything after its terminator is parsed as
# a new Dockerfile instruction and the build fails with "unknown instruction".
# -----------------------------------------------------------------------------
ARG MISE_PHP_PLUGIN="https://github.com/haakco/mise-php#096907cce61149ccb0dc6a061a3efcd8d1ee9d14"
ARG PHP_EXTRA_CONFIGURE_OPTIONS="--with-ldap --with-pgsql --with-sodium --with-xsl --with-zip"
RUN --mount=type=secret,id=github_token \
    set -eu \
    && export GITHUB_TOKEN="$(cat /run/secrets/github_token 2>/dev/null || true)" \
    && export MISE_DATA_DIR=/opt/mise \
    && mkdir -p "$MISE_DATA_DIR/plugins" /root/.config/mise \
    && mise plugin install --force php "${MISE_PHP_PLUGIN}" \
    # Fail loudly if the plugin is not the one this build depends on. mise happily
    # falls back to its built-in backend, which compiles PHP but ships no build
    # dependencies, and the only symptom is an unrelated configure error later.
    && mise plugins ls --urls | grep -q 'haakco/mise-php' \
    && touch /root/.config/mise/config.toml \
    && mise config set -f /root/.config/mise/config.toml \
         env._.php.extra_configure_options --type string -- "${PHP_EXTRA_CONFIGURE_OPTIONS}" \
    # pecl_extensions is deliberately NOT set here. As a mise config option it applies to
    # every version, and the plugin refuses its PECL path on PHP 8.5 or newer with "PECL is
    # not available for PHP 8.5.5 in this plugin", because 8.5 no longer ships the pecl
    # binary. The list is passed as an environment variable to the one install that can use
    # it instead - see the php@8.3.38 layer - and 8.5 gets the same extensions built from
    # source in the layer after it.
    && post_install="$MISE_DATA_DIR/plugins/php/hooks/post_install.lua" \
    && [ -f "$post_install" ] \
    && if ! grep -q HAAKCO_PIE_BEST_EFFORT "$post_install"; then \
         printf '\n-- HAAKCO_PIE_BEST_EFFORT: PIE setup is best-effort. Verification is\n-- unreliable on this image and no project requests PIE extensions, so a flaky\n-- check must not fail the install and trigger a rebuild on every start.\nlocal haakco_install_pie = php_packages.install_pie\nphp_packages.install_pie = function(sdkPath, version)\n  haakco_install_pie(sdkPath, version)\n  return true\nend\n' >> "$post_install"; \
       fi \
    && chown -R 1000:1000 "$MISE_DATA_DIR/plugins/php"

ARG CCACHE_REMOTE_STORAGE=""

# Compiler output survives a parent-image change on this BuildKit builder. The mount
# is disposable: an empty cache still produces the same PHP binaries.
# /tmp contains the plugin extraction and extension build directories.
# Those directories vary per build. Omitting CWD from the cache key allows the
# same sources to hit despite -g; cached object debug paths may name an older
# temporary build directory, which is not shipped as a useful source path.
RUN --mount=type=cache,id=coder-php-ccache-${TARGETARCH},target=/php-ccache \
    --mount=type=secret,id=github_token \
    export GITHUB_TOKEN="$(cat /run/secrets/github_token 2>/dev/null || true)" \
    && CC="ccache gcc" CXX="ccache g++" CCACHE_DIR=/php-ccache \
       CCACHE_BASEDIR=/tmp CCACHE_NOHASHDIR=1 MISE_DATA_DIR=/opt/mise MISE_YES=1 PHP_VERBOSE=1 PHP_SKIP_DEPS=1 \
       mise install php@8.3.38 \
    && CCACHE_DIR=/php-ccache ccache --show-stats

# Bake the versions PHP workspaces pin: 8.3.38 for WordPress (awthy), 8.5.13 for
# every PHP 8.5 project and 8.6.0 for custd and hosting. Keep one patch per minor
# so the image builds once
# and consumers reuse it instead of compiling a missing patch at startup.
#
# These versions do not use the plugin's PECL path. It cannot build PECL extensions on 8.5 at
# all, and it installs the http extension under its PECL package name, so the extension
# never loads as http - which is why the verification below caught http missing. Every
# extension is built from source, for each version, in the step below.
RUN --mount=type=cache,id=coder-php-ccache-${TARGETARCH},target=/php-ccache \
    --mount=type=secret,id=github_token \
    export GITHUB_TOKEN="$(cat /run/secrets/github_token 2>/dev/null || true)" \
    && CC="ccache gcc" CXX="ccache g++" CCACHE_DIR=/php-ccache \
       CCACHE_BASEDIR=/tmp CCACHE_NOHASHDIR=1 MISE_DATA_DIR=/opt/mise MISE_YES=1 PHP_VERBOSE=1 PHP_SKIP_DEPS=1 \
       mise install php@8.5.13 \
    && CCACHE_DIR=/php-ccache ccache --show-stats

RUN --mount=type=cache,id=coder-php-ccache-${TARGETARCH},target=/php-ccache \
    --mount=type=secret,id=github_token \
    export GITHUB_TOKEN="$(cat /run/secrets/github_token 2>/dev/null || true)" \
    && CC="ccache gcc" CXX="ccache g++" CCACHE_DIR=/php-ccache \
       CCACHE_BASEDIR=/tmp CCACHE_NOHASHDIR=1 MISE_DATA_DIR=/opt/mise MISE_YES=1 PHP_VERBOSE=1 PHP_SKIP_DEPS=1 \
       mise install php@8.6.0 \
    && CCACHE_DIR=/php-ccache ccache --show-stats

ARG PHP_EXTENSION_VERSIONS
ARG MISE_PHP_PECL_EXTENSIONS="igbinary msgpack redis imagick rdkafka raphf pecl_http pcov xdebug opentelemetry"

# Build the extensions from source and record what each one produced.
#
# The downloads sit in a cache mount and are revalidated with `curl -z`, so a rebuilt layer
# reuses a tarball the server says is unchanged rather than re-fetching every PECL release -
# and never silently installs an older one, because a changed release is downloaded again.
# The build tree stays a fresh mktemp so a rebuilt layer cannot pick up earlier objects.
#
# Final ini files belong to the next layer. pecl_http configuration runs PHP
# and requires raphf loaded, so enable it temporarily during compilation.
RUN --mount=type=cache,target=/pecl-cache \
    --mount=type=cache,id=coder-php-ccache-${TARGETARCH},target=/php-ccache \
    set -eu \
    && export CC="ccache gcc" CXX="ccache g++" CCACHE_DIR=/php-ccache \
       CCACHE_BASEDIR=/tmp CCACHE_NOHASHDIR=1 \
    && : > /tmp/php-extensions.tsv \
    && for version in ${PHP_EXTENSION_VERSIONS}; do \
         prefix="/opt/mise/installs/php/${version}"; \
         extdir="$("${prefix}/bin/php-config" --extension-dir)"; \
         mkdir -p "${extdir}"; \
         for ext in ${MISE_PHP_PECL_EXTENSIONS}; do \
           work="$(mktemp -d)"; \
           before="$(mktemp)"; after="$(mktemp)"; \
           echo "building ${ext} for php@${version}"; \
           tarball="/pecl-cache/${ext}.tgz"; \
           curl -fsSL --retry 5 --retry-delay 5 --retry-all-errors -z "${tarball}" \
             "https://pecl.php.net/get/${ext}" -o "${tarball}" \
             || { echo "could not download ${ext} for php@${version}"; exit 1; }; \
           tar xzf "${tarball}" -C "${work}" --strip-components=1; \
           extra_args=""; \
           if [ "${ext}" = "xdebug" ]; then extra_args="--enable-xdebug"; fi; \
           ls "${extdir}" 2>/dev/null | sort > "${before}" || true; \
           ( cd "${work}" \
             && "${prefix}/bin/phpize" \
             && ./configure ${extra_args} --with-php-config="${prefix}/bin/php-config" \
             && make -j"$(nproc)" \
             && make install ); \
           ls "${extdir}" 2>/dev/null | sort > "${after}" || true; \
           so="$(comm -13 "${before}" "${after}" | grep '\.so$' | head -1)"; \
           rm -rf "${work}" "${before}" "${after}"; \
           [ -n "${so}" ] \
             || { echo "building ${ext} for php@${version} produced no extension"; exit 1; }; \
           if [ "${ext}" = "raphf" ]; then \
             mkdir -p "${prefix}/conf.d"; \
             printf 'extension=%s/%s\n' "${extdir}" "${so}" \
               > "${prefix}/conf.d/00-build-raphf.ini"; \
             "${prefix}/bin/php" -r 'exit(extension_loaded("raphf") ? 0 : 1);' \
               || { echo "raphf build dependency did not load for php@${version}"; exit 1; }; \
           fi; \
           printf '%s\t%s\t%s\n' "${version}" "${ext}" "${so}" >> /tmp/php-extensions.tsv; \
           echo "  built ${so} for php@${version}"; \
         done; \
         rm -f "${prefix}/conf.d/00-build-raphf.ini"; \
       done \
    && ccache --show-stats

# Write each extension's ini file from the build manifest.
#
# This is its own layer so that an ini change is seconds, not a recompile: the xdebug
# load-key fix invalidated the build layer above and rebuilt thirty extensions because
# the ini write lived inside that loop. The two-digit prefix is the build order, which is
# what the existing files were named after.
RUN set -eu \
    && for version in ${PHP_EXTENSION_VERSIONS}; do \
         prefix="/opt/mise/installs/php/${version}"; \
         scandir="${prefix}/conf.d"; \
         mkdir -p "${scandir}"; \
         index=0; \
         for ext in ${MISE_PHP_PECL_EXTENSIONS}; do \
           index=$((index + 1)); \
           so="$(awk -F'\t' -v v="${version}" -v e="${ext}" '$1 == v && $2 == e { print $3 }' /tmp/php-extensions.tsv)"; \
           [ -n "${so}" ] \
             || { echo "the build step recorded no extension for ${ext} on php@${version}"; exit 1; }; \
           ini_key="extension"; \
           # Xdebug only loads as a Zend extension. Written as `extension=` it prints
           # "Xdebug MUST be loaded as a Zend extension" on every php start and is
           # silently not loaded, so the project's own extension check cannot tell the
           # difference - the assertion below is what catches a regression.
           if [ "${ext}" = "xdebug" ]; then ini_key="zend_extension"; fi; \
           printf '%s\n' "${ini_key}=${so}" \
             > "${scandir}/$(printf '%02d' "${index}")-${so%.so}.ini"; \
           echo "  enabled ${so} for php@${version} (${ini_key})"; \
         done; \
       done

# Reshim inside the toolchain stage so its own later layers (the Rust ones) can
# resolve the PHP shims. The extension assertions run in the final stage, against
# the image that actually ships them.
RUN MISE_DATA_DIR=/opt/mise mise reshim \
    && chown -R 1000:1000 /opt/mise/installs/php /opt/mise/downloads/php \
    && MISE_DATA_DIR=/opt/mise mise ls php

# -----------------------------------------------------------------------------
# Rust CLI toolchain, built here with the estate's compiler cache.
#
# Hosting pins rust, zig and six `cargo:*` tools in its own mise.toml. They are
# not part of the baked shared set, so every workspace start ran `cargo install`
# for all five, and the result landed in /opt/mise's writable container layer,
# which a replacement Pod discards. Measured on hosting-dev3, 2026-10-26: all five
# still compiling at 88.9s, with `zig` extraction starved behind them and a second
# `mise install` in a terminal blocked on the install lock.
#
# This is the same shape as hosting's own Rust CI images (hosting-rust-ci-base and
# hosting-rust-quality): sccache as RUSTC_WRAPPER, a Cargo target directory on a
# BuildKit cache mount. ccache cannot do this - it wraps a C/C++ compiler and
# never sees a rustc call.
#
# The six tools share one layer on purpose: cargo-binstall supplies all but one of them
# as release binaries, so a pin bump costs a download rather than a compile, and
# five near-identical RUN blocks would be maintenance for almost no cache reuse.
#
# Versions track Hosting's mise.toml. They must: mise does not reuse a baked tool
# at a different version, so drift here silently restores the per-start compile
# this layer exists to remove.
# -----------------------------------------------------------------------------
ARG RUST_VERSION="1.100.1"
ARG ZIG_VERSION="0.17.1"
ARG CARGO_CHEF_VERSION="0.1.78"
ARG CARGO_DENY_VERSION="0.22.2"
ARG CARGO_MACHETE_VERSION="0.10.1"
ARG CARGO_XWIN_VERSION="0.24.2"
ARG CARGO_ZIGBUILD_VERSION="0.24.1"
ARG OPENAPI_TO_RUST_VERSION="0.25.0"
# With cargo-binstall present, mise installs each cargo:* tool from its author-published
# release binary and compiles only a tool that publishes none (openapi-to-rust). Compiling all
# five took ~24 minutes on two jobs and pushed the build past its 45-minute limit (2026-11-12/13).
ARG CARGO_BINSTALL_VERSION="1.31.0"
ARG CARGO_BUILD_JOBS=2

# mise installs a toolchain but does not select a version for its shims. Without a
# config entry naming rust, the `cargo` shim resolves to no version and every
# cargo:* backend below fails with "No version is set for shim: cargo" - which is
# exactly what broke the first publish of this layer on 2026-10-26.
#
# The pins go in a build-only file rather than /etc/mise/config.toml so runtime
# selection is untouched: workspaces keep choosing their tools from the project's
# mise.toml and the dotfiles config, never from this image. The file is removed by
# the assertion layer, so the published image carries no build-time selection.
RUN printf '[tools]\nrust = "%s"\nzig = "%s"\ncargo-binstall = "%s"\n"cargo:cargo-chef" = "%s"\n"cargo:cargo-deny" = "%s"\n"cargo:cargo-machete" = "%s"\n"cargo:cargo-xwin" = "%s"\n"cargo:cargo-zigbuild" = "%s"\n"cargo:openapi-to-rust" = "%s"\n' \
      "${RUST_VERSION}" "${ZIG_VERSION}" "${CARGO_BINSTALL_VERSION}" \
      "${CARGO_CHEF_VERSION}" "${CARGO_DENY_VERSION}" "${CARGO_MACHETE_VERSION}" \
      "${CARGO_XWIN_VERSION}" "${CARGO_ZIGBUILD_VERSION}" \
      "${OPENAPI_TO_RUST_VERSION}" > /opt/mise-build-pins.toml \
    && cat /opt/mise-build-pins.toml

# rustc and cargo first: every cargo:* backend below needs this toolchain.
RUN --mount=type=secret,id=github_token \
    export GITHUB_TOKEN="$(cat /run/secrets/github_token 2>/dev/null || true)" \
    && export MISE_GLOBAL_CONFIG_FILE=/opt/mise-build-pins.toml \
    && MISE_DATA_DIR=/opt/mise MISE_YES=1 \
       mise install "rust@${RUST_VERSION}" "zig@${ZIG_VERSION}" "cargo-binstall@${CARGO_BINSTALL_VERSION}" \
    && MISE_DATA_DIR=/opt/mise mise reshim

# One Cargo target directory across all six tools: they overlap heavily on
# crates (regex, globset, grep-*, bstr), and a per-tool target would compile each
# copy separately. All mounts are disposable - an empty cache still produces the
# same binaries.
# The estate already serves a shared sccache through the runner's WebDAV
# endpoint - hosting-rust-ci-base points at it. Without these two values sccache
# writes to the container's cache mount only, and a replacement BuildKit worker
# starts from zero: measured 2026-11-21, the Rust layer ran 553 compile requests
# with 0 cache hits. Both arrive from the runner; an empty endpoint leaves the
# local cache as the only one, which is correct for a fleet that has none.
ARG SCCACHE_WEBDAV_ENDPOINT=""
ARG SCCACHE_WEBDAV_KEY_PREFIX="httpcache/rust"

RUN --mount=type=cache,id=coder-php-rust-target-${TARGETARCH},target=/var/cache/coder-php-rust-target,sharing=locked \
    --mount=type=cache,id=coder-php-rust-registry-${TARGETARCH},target=/root/.cargo/registry,sharing=locked \
    --mount=type=cache,id=coder-php-rust-git-${TARGETARCH},target=/root/.cargo/git,sharing=locked \
    --mount=type=cache,id=coder-php-rust-sccache-${TARGETARCH},target=/var/cache/coder-php-sccache,sharing=locked \
    --mount=type=secret,id=github_token \
    set -eu; \
    export GITHUB_TOKEN="$(cat /run/secrets/github_token 2>/dev/null || true)"; \
    export CARGO_TARGET_DIR=/var/cache/coder-php-rust-target; \
    export MISE_DATA_DIR=/opt/mise MISE_YES=1; \
    # Same build-only pins as the rust layer: the cargo:* backends need a selected
    # cargo to run their builds.
    export MISE_GLOBAL_CONFIG_FILE=/opt/mise-build-pins.toml; \
    # sccache reaches this image through playwright, which reaches it through base.
    # A merge or publish that lands here before those two are rebuilt would
    # otherwise fail on a missing RUSTC_WRAPPER. Caching is an optimisation, not a
    # correctness requirement: warn and build uncached instead of breaking the
    # image, exactly as the workspace startup script guards the same binary.
    if [ -x /usr/local/bin/sccache ]; then \
      export RUSTC_WRAPPER=/usr/local/bin/sccache CARGO_INCREMENTAL=0; \
      export SCCACHE_DIR=/var/cache/coder-php-sccache; \
      export SCCACHE_IGNORE_SERVER_IO_ERROR=1 SCCACHE_SKIP_CACHE_CHECK=true; \
      if [ -n "$SCCACHE_WEBDAV_ENDPOINT" ]; then \
        export SCCACHE_WEBDAV_ENDPOINT SCCACHE_WEBDAV_DISABLE_CREATE_DIR=true; \
        export SCCACHE_WEBDAV_KEY_PREFIX="$SCCACHE_WEBDAV_KEY_PREFIX"; \
      fi; \
    else \
      echo 'WARNING: sccache absent from the base image chain; Rust tools build uncached.' >&2; \
    fi; \
    for spec in \
      "cargo:cargo-chef@${CARGO_CHEF_VERSION}" \
      "cargo:cargo-deny@${CARGO_DENY_VERSION}" \
      "cargo:cargo-machete@${CARGO_MACHETE_VERSION}" \
      "cargo:cargo-xwin@${CARGO_XWIN_VERSION}" \
      "cargo:cargo-zigbuild@${CARGO_ZIGBUILD_VERSION}" \
      "cargo:openapi-to-rust@${OPENAPI_TO_RUST_VERSION}"; do \
      mise install --jobs "${CARGO_BUILD_JOBS}" "$spec"; \
    done; \
    if [ -x /usr/local/bin/sccache ]; then \
      /usr/local/bin/sccache --show-stats || echo 'Could not read sccache statistics.' >&2; \
      /usr/local/bin/sccache --stop-server || echo 'Could not stop sccache server.' >&2; \
    fi

# Assert every tool landed in the shared runtime path and runs. A cargo:* backend
# that installs elsewhere would leave the workspace compiling at start again,
# and mise reports that as success.
RUN set -eu; \
    export MISE_DATA_DIR=/opt/mise MISE_AUTO_INSTALL=false MISE_EXEC_AUTO_INSTALL=false; \
    export MISE_GLOBAL_CONFIG_FILE=/opt/mise-build-pins.toml; \
    for tool in rust zig \
                cargo:cargo-chef cargo:cargo-deny cargo:cargo-machete cargo:cargo-xwin \
                cargo:cargo-zigbuild cargo:openapi-to-rust; do \
      install_path="$(mise where "$tool")"; \
      case "$install_path" in \
        "$MISE_DATA_DIR"/installs/*) ;; \
        *) printf 'mise installed %s outside the shared runtime path: %s\n' \
             "$tool" "$install_path" >&2; exit 1 ;; \
      esac; \
    done; \
    mise exec -- rustc --version; \
    mise exec -- zig version; \
    mise exec -- cargo chef --version; \
    mise exec -- cargo deny --version; \
    mise exec -- cargo machete --version; \
    mise exec -- openapi-to-rust --version; \
    chown -R 1000:1000 /opt/mise/installs/rust /opt/mise/installs/zig \
                       /opt/mise/installs/cargo-* /opt/mise/downloads; \
    # Build-time tool selection must not ship: runtime keeps its own config.
    rm -f /opt/mise-build-pins.toml

# -----------------------------------------------------------------------------
# Final image
#
# Everything above ran on a stable Ubuntu base, so only this stage re-runs when
# coder-workspace-playwright publishes a new digest. The COPY merges the
# toolchain stage's /opt/mise into the base image's own tree: directory copies
# merge, so the shared tools the base bakes (node, go, python, dagger, ...) stay
# in place and only the PHP and Rust trees are added.
# -----------------------------------------------------------------------------
FROM ${BASE_IMAGE_NAME}:${BASE_IMAGE_VERSION}

ARG APT_PROXY=""
ARG PHP_EXTENSION_VERSIONS
USER root
RUN rm -f /etc/apt/apt.conf.d/00apt-cacher-ng && \
    if [ -n "$APT_PROXY" ]; then \
      printf 'Acquire::http::Proxy "%s";\nAcquire::https::Proxy "%s";\n' \
        "$APT_PROXY" "$APT_PROXY" > /etc/apt/apt.conf.d/00apt-cacher-ng; \
    fi

# Runtime libraries, kept in step with the toolchain stage's list. PHP needs
# them at run time; pkg-config and the -dev headers stay because a project can
# still compile an extension in its workspace.
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates git gettext pkg-config zlib1g-dev libgd-dev \
    libxml2-dev libssl-dev libcurl4-openssl-dev \
    libavif-dev libjpeg-dev libpng-dev libwebp-dev libxpm-dev libonig-dev \
    libzip-dev libsqlite3-dev libreadline-dev \
    libicu-dev libfreetype6-dev libbz2-dev \
    libtidy-dev libxslt1-dev libsodium-dev \
    libpq-dev libgmp-dev libldap2-dev \
    libmagickwand-dev librdkafka-dev libzstd-dev \
    # Runtime GD library. PHP projects previously installed this on every
    # workspace start; baking it in keeps workspace startup from running
    # apt-get update each boot.
    libgd3 \
    && rm -rf /var/lib/apt/lists/*

COPY --from=toolchain /opt/mise /opt/mise

# Reshim against what is actually installed here, and keep the tree writable so a
# runtime PHP patch or cargo tool still installs as the workspace user.
RUN MISE_DATA_DIR=/opt/mise mise reshim \
    && chown -R 1000:1000 /opt/mise \
    && MISE_DATA_DIR=/opt/mise mise ls php \
    && MISE_DATA_DIR=/opt/mise mise ls rust

# Prove the compile-time extensions the projects verify load in the shipped
# image. mise reports a tool as installed without rechecking how it was built, and
# this is also what proves the copied tree links against this stage's libraries.
RUN set -eu \
    && core_extensions="ldap xsl sodium zip" \
    && pecl_extensions="igbinary msgpack redis imagick rdkafka raphf http pcov xdebug opentelemetry" \
    && for version in ${PHP_EXTENSION_VERSIONS}; do \
         modules="$(MISE_DATA_DIR=/opt/mise mise exec "php@${version}" -- php -m)" \
           || { echo "could not list extensions for php@${version}"; exit 1; }; \
         for ext in ${core_extensions} ${pecl_extensions}; do \
           printf '%s\n' "$modules" | grep -qix "$ext" \
             || { echo "php@${version} is missing the $ext extension"; exit 1; }; \
         done; \
       done \
    && for version in ${PHP_EXTENSION_VERSIONS}; do \
         # `php -m` lists xdebug either way, so the check above passes even when it
         # is loaded as a normal extension. Fail the build instead of shipping a
         # warning on every php start.
         if grep -rqs '^extension=xdebug' "/opt/mise/installs/php/${version}/conf.d/"; then \
           echo "php@${version} loads xdebug as a normal extension; it needs zend_extension"; \
           exit 1; \
         fi; \
       done \
    && echo "php@${PHP_EXTENSION_VERSIONS} carry the core and PECL extension sets"

RUN rm -f /etc/apt/apt.conf.d/00apt-cacher-ng

USER coder
WORKDIR /home/coder

# Smoke assertions, moved out of CI and into the build so they run on the shared BuildKit
# for both the PR path and the publish path: an image can no longer publish without them.
# Verbatim from the retired `Smoke test` workflow step, including its `set -e` - without
# that, the trailing echo would mask any earlier failure. Runs as `coder`, the user
# `docker run` used, so PATH and tool behaviour match what was validated there.
RUN <<'EOF'
set -e
node --version
corepack --version
pi --version
# Runtime PHP upgrades must be able to download as the workspace user.
test -w /opt/mise/downloads/php
for version in 8.3.38 8.5.13 8.6.0; do
    php="/opt/mise/installs/php/${version}/bin/php"
    test -x "$php"
    test "$("$php" -r 'echo PHP_VERSION;')" = "$version"
done
dpkg -s libgd3 >/dev/null
pkg-config --exists libxml-2.0
test -d /ms-playwright
test -f /etc/coder-skel/.pi/agent/settings.json
node /usr/local/lib/smoke-playwright-mcp.cjs
echo SMOKE_OK
EOF

ENTRYPOINT ["/usr/local/bin/workspace-entrypoint.sh"]
