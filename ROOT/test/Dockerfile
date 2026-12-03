FROM debian:13

ARG ROOT_VERSION=v6-32-06
ENV DEBIAN_FRONTEND=noninteractive


RUN apt update -y && apt upgrade -y &&\
    apt install -y binutils cmake dpkg-dev g++ gcc libssl-dev git libx11-dev \
    libxext-dev libxft-dev libxpm-dev python3 libtbb-dev libvdt-dev libgif-dev \
    gfortran \
    libglu1-mesa-dev libglew-dev libftgl-dev \
    libfftw3-dev libcfitsio-dev libgraphviz-dev \
    libavahi-compat-libdnssd-dev libldap2-dev \
    python3-dev python3-numpy libxml2-dev libkrb5-dev \
    libgsl-dev qtwebengine5-dev nlohmann-json3-dev libmariadb-dev\
    libgl2ps-dev \
    liblzma-dev libxxhash-dev liblz4-dev libzstd-dev libcurl4-openssl-dev \
    ninja-build
