# SPDX-FileCopyrightText: 2026 U.S. Federal Government (in countries where recognized)
# SPDX-License-Identifier: Apache-2.0
#
# ClusterFuzzLite build image for the fuzz targets in arms/fuzz. The base image carries
# the nightly Rust toolchain, cargo-fuzz and the sanitizer runtimes, and build.sh runs in
# it. BUILD CONTEXT IS the repository root; WORKDIR tells ClusterFuzzLite where the
# repository is, so it can put the pull request's checkout there.

# upstream tag at the time this digest was pinned: latest
FROM gcr.io/oss-fuzz-base/base-builder-rust@sha256:b88dc4e013749c3b0470b3bce850e3b5ad73c196696461c980c067e1b9a2a6d0
COPY . $SRC/octo-pod
WORKDIR $SRC/octo-pod
COPY .clusterfuzzlite/build.sh $SRC/
