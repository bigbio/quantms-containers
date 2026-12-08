# DIA-NN 2.8.0 Enterprise

This image is **built locally only**: there is no CI workflow and no GHCR
push. The Enterprise archive is not redistributable and is never committed to
the repository (see `.gitignore`).

The image contains the DIA-NN binary and the Knowledge Base model
(`models/base27.nnkb`) but **no license key**. Supply the key at runtime; with
quantmsdiann use `--diann_license <file>`, which is passed to DIA-NN as
`--license`.

## Required build context

Before building, the directory must contain:

```
diann-enterprise-2.8.0/
  Dockerfile
  DIA-NN-2.8.0-Enterprise-Linux.tar.gz
```

`build-diann-enterprise-singularity.sh` stages the archive from the directory
given by `ENTERPRISE_SRC`, using a hardlink when possible.

## Build

```bash
# From the repo root:
ENTERPRISE_SRC=/path/to/enterprise ./build-diann-enterprise-singularity.sh 2.8.0
```

Produces:

- Docker image: `ghcr.io/bigbio/diann-enterprise:2.8.0`
- Singularity image: `singularity-cache/ghcr.io-bigbio-diann-enterprise-2.8.0.img`

The Singularity filename follows the Nextflow cache convention used by the
quantmsdiann pipeline (`-profile diann_v2_8_0_enterprise`); drop it into
`NXF_SINGULARITY_CACHEDIR`.

## Do not push this image to a public registry.
