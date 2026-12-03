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
    ninja-build &&\
    cd ~ &&\
    git clone --branch ${ROOT_VERSION} --depth=1 https://github.com/root-project/root.git root_src &&\
    mkdir root_build && cd root_src &&\
    cmake -DCMAKE_BUILD_TYPE=Release -GNinja -DCMAKE_CXX_STANDARD=20\
    -Dmathmore=ON -Dgnuinstall=ON -Dminimal=ON -Drootfit=ON -Dx11=ON -B ../root_build -S . &&\
    cd ../root_build && ninja -j4 && ninja install &&\
    rm -rf ~/root_src ~/root_build

ENTRYPOINT ["/bin/bash", "-c", "source /usr/local/bin/thisroot.sh && /usr/local/bin/root.exe"]
