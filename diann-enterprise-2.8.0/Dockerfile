# syntax=docker/dockerfile:1.4
#
# DIA-NN 2.8.0 Enterprise build.
#
# Like 2.5.1 Enterprise, this image is built from a *local* Enterprise archive
# that is not hosted on a public URL. From 2.8.0 the archive is a .tar.gz, and
# it must be present in the build context before `docker build` is invoked:
#
#   diann-enterprise-2.8.0/
#     Dockerfile
#     DIA-NN-2.8.0-Enterprise-Linux.tar.gz   (provided by you; .gitignored)
#
# Unlike the 2.5.1 Enterprise image, this image does NOT contain a license key.
# Supply the key at runtime, e.g. with quantmsdiann's `--diann_license <file>`,
# which passes it to DIA-NN as `--license`.
#
# The archive is not redistributable: do NOT push this image to a public
# registry.

FROM ubuntu:22.04 AS extractor

WORKDIR /stage
COPY DIA-NN-2.8.0-Enterprise-Linux.tar.gz ./
# The archive holds diann-2.8.0/ plus the vendor's Dockerfile and make-docker.sh;
# only the DIA-NN directory is kept.
RUN tar -xzf DIA-NN-2.8.0-Enterprise-Linux.tar.gz -C /opt diann-2.8.0 && \
    rm DIA-NN-2.8.0-Enterprise-Linux.tar.gz


FROM ubuntu:22.04

LABEL base_image="ubuntu:22.04"
LABEL version="1"
LABEL software="diann-enterprise"
LABEL software.version="2.8.0"
LABEL about.summary="DIA-NN 2.8.0 Enterprise - a universal software for data-independent acquisition (DIA) proteomics data processing."
LABEL about.home="https://github.com/vdemichev/DiaNN"
LABEL about.documentation="https://github.com/vdemichev/DiaNN"
LABEL about.license="Commercial - per-licensee key required at runtime"
LABEL about.tags="Proteomics"
LABEL maintainer="Yasset Perez-Riverol <ypriverol@gmail.com>"

ENV DEBIAN_FRONTEND=noninteractive

# dotnet-sdk-8.0 is required for DIA-NN >= 2.1.0 to read Thermo .raw natively on Linux
# (DIA-NN bundles Thermo DLLs targeting net8.0 and invokes `dotnet --list-sdks` at startup).
RUN apt-get update && apt-get install -y --no-install-recommends \
        libgomp1 \
        locales \
        ca-certificates \
        dotnet-sdk-8.0 && \
    rm -rf /var/lib/apt/lists/*

RUN locale-gen en_US.UTF-8 && \
    update-locale LANG=en_US.UTF-8

ENV LANG=en_US.UTF-8
ENV LANGUAGE=en_US:en
ENV LC_ALL=en_US.UTF-8

# Bring the extracted DIA-NN tree from the extractor stage so the final image
# never carries the archive as a layer.
COPY --from=extractor /opt/diann-2.8.0 /usr/diann-2.8.0

RUN chmod +x /usr/diann-2.8.0/diann-linux && \
    ln -s /usr/diann-2.8.0/diann-linux /usr/diann-2.8.0/diann

ENV PATH="$PATH:/usr/diann-2.8.0"

WORKDIR /data/

# NOTE: It is entirely the user's responsibility to ensure compliance with DIA-NN license terms.
