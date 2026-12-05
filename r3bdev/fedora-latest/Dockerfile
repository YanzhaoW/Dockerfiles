ARG BUILD_REPO=fedora
FROM ${BUILD_REPO}:latest

ARG THREAD_NUM=4
ARG FAIRSOFT_VERSION="latest"
ARG ROOT_VERSION="6.40.04"

ENV SIMPATH="/opt/FairSoft"
ENV FAIRROOTPATH="/opt/FairRoot"
ENV UCESB_DIR="/opt/ucesb"

RUN yes | dnf upgrade --refresh &&\
        echo "strict=False" >> /etc/dnf/dnf.conf &&\
        echo "skip_if_unavailable=True" >> /etc/dnf/dnf.conf &&\
        # install clang related packages &&\
        dnf install -y llvm clang clang-tools-extra lld libcxx libcxx-static libcxx-devel libcxxabi libcxxabi-static compiler-rt &&\
        # install gcc related packages &&\
        dnf install -y gcc gcc-gfortran libasan libhwasan liblsan libtsan libubsan &&\
        # install other utils &&\
        dnf install -y util-linux which langpacks-en net-tools iputils tmux procps cmake ninja-build ccache neovim vim zsh htop git gdb lldb valgrind wget nc man pmix-devel pmix-tools byacc gawk json-devel graphviz doxygen ghostscript openssh-server xauth byacc lsb_release fastfetch zlib-ng-compat-static tree file lcov openmpi openmpi-devel gsl-devel&&\
        # for root &&\
        dnf install -y xrootd-devel xrootd-client-devel &&\
        # for plotly &&\
        dnf install -y libXcomposite libXdamage libXfixes libXrandr alsa-lib at-spi2-atk atk &&\
        dnf autoremove -y &&\
        export CC=clang && export FC=gfortran && export CXX=clang++ &&\
        # install fairsoft &&\
        mkdir -p ${SIMPATH} &&\
        mkdir -p /tmp/download &&\
        cd /tmp/download &&\
        git clone --depth 1 --branch ${FAIRSOFT_VERSION} https://github.com/YanzhaoW/FairSoft.git &&\
        cd FairSoft && source legacy/setup-fedora.sh &&\
        mkdir build && cd build &&\
        cmake -DCMAKE_INSTALL_PREFIX=${SIMPATH} -DCMAKE_TLS_VERIFY=0 -DUSE_ROOT_VERSION=${ROOT_VERSION} -Dzeromq_version="master" -DCI_BUILD_MODE=ON -G "Unix Makefiles" .. && make -j${THREAD_NUM} &&\
        rm -rf /tmp/download/* &&\
        # install fairroot &&\
        mkdir -p ${FAIRROOTPATH} &&\
        cd /tmp/download &&\
        git clone --depth 1 --branch dev https://github.com/FairRootGroup/FairRoot.git &&\
        mkdir -p FairRoot/build && cd FairRoot/build && cmake -GNinja -DCMAKE_INSTALL_PREFIX=${FAIRROOTPATH} -DBUILD_EXAMPLES=OFF .. &&\
        ninja -j${THREAD_NUM} && ninja install &&\
        rm -rf /tmp/download/* &&\
        # install ucesb &&\
        make -p /opt && cd /opt &&\
        git clone https://git.chalmers.se/expsubphys/ucesb.git && cd ucesb && make empty/empty &&\
        # remove source files &&\
        cd / && rm -rf /tmp/download && dnf autoremove -y &&\
        # setup root account &&\
        echo "root:root" | chpasswd &&\
        # setup sshd server &&\
        echo "PermitRootLogin yes" >> /etc/ssh/sshd_config &&\
        # setup environments for ssh login: &&\
        touch /etc/profile.d/r3b.sh &&\
        echo "export SIMPATH=${SIMPATH}" >> /etc/profile.d/r3b.sh &&\
        echo "export FAIRROOTPATH=${FAIRROOTPATH}" >> /etc/profile.d/r3b.sh &&\
        echo "export UCESB_DIR=${UCESB_DIR}" >> /etc/profile.d/r3b.sh

CMD ["/usr/sbin/sshd", "-D"]
