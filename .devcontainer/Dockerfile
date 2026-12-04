FROM centos:7

ARG USERNAME=vscode
ARG USER_UID=1000
ARG USER_GID=1000

ENV LANG=C.UTF-8

RUN sed -i \
    -e 's/^mirrorlist/#mirrorlist/' \
    -e 's/^#baseurl/baseurl/' \
    -e 's/mirror\.centos\.org/vault.centos.org/' \
    /etc/yum.repos.d/*.repo && \
    yum -y -q install \
        libXpm \
        net-tools \
        bzip2 \
        wget \
        vim \
        'gcc <= 4.8.5' \
        'gcc-c++ <= 4.8.5' \
        samba \
        dos2unix \
        glibc-devel \
        glibc.i686 \
        glibc-devel.i686 \
        mpfr.i686 \
        mpfr-devel.i686 \
        rsync \
        autogen \
        'autoconf <= 2.69' \
        'automake <= 1.15' \
        libtool \
        gettext \
        gettext-common-devel \
        gettext-devel \
        gettext-libs \
        bison \
        binutils \
        flex \
        device-mapper-devel \
        SDL \
        libpciaccess \
        libusb \
        freetype \
        freetype-devel \
        gnu-efi \
        gnu-efi-devel \
        gnu-efi-utils \
        gnu-free-fonts-common \
        gnu-free-mono-fonts \
        gnu-free-sans-fonts \
        gnu-free-serif-fonts \
        qemu-* \
        virt-* \
        libvirt* \
        vte-profile \
        vte291 \
        vte291-devel \
        vte3 \
        vte3-devel \
        NetworkManager-bluetooth \
        brlapi \
        fuse-devel \
        dejavu-fonts-common \
        dejavu-lgc-sans-fonts \
        dejavu-lgc-sans-mono-fonts \
        dejavu-lgc-serif-fonts \
        dejavu-sans-fonts \
        dejavu-sans-mono-fonts \
        dejavu-serif-fonts \
        pesign \
        shim \
        iscsi-initiator-utils \
        grub2-tools \
        zip \
        nasm \
        acpica-tools \
        glibc-static \
        zlib-static \
        xorriso \
        lz4 \
        squashfs-tools \
        #extras
        sudo && \
    yum clean all && \
    rm -rf /var/cache/dnf

# download compilers && Prepare environment
RUN [ -d /opt/gcc-linaro-7.4.1-2019.02-x86_64_aarch64-linux-gnu ] || curl -fsSL https://github.com/ventoy/vtoytoolchain/releases/download/1.0/gcc-linaro-7.4.1-2019.02-x86_64_aarch64-linux-gnu.tar.xz | tar -xJf - -C /opt && \
    [ -d /opt/aarch64--uclibc--stable-2020.08-1 ] || curl -fsSL https://github.com/ventoy/vtoytoolchain/releases/download/1.0/aarch64--uclibc--stable-2020.08-1.tar.bz2 | tar -xjf - -C /opt && \
    [ -d /opt/mips-loongson-gcc7.3-linux-gnu ] || curl -fsSL https://github.com/ventoy/vtoytoolchain/releases/download/1.0/mips-loongson-gcc7.3-2019.06-29-linux-gnu.tar.gz | tar -xjf - -C /opt

ENV PATH="/opt/gcc-linaro-7.4.1-2019.02-x86_64_aarch64-linux-gnu/bin:/opt/aarch64--uclibc--stable-2020.08-1/bin:/opt/mips-loongson-gcc7.3-linux-gnu/2019.06-29/bin/:/opt/mips64el-linux-musl-gcc730/bin/:${PATH}"

# create entrypoint script
COPY --chmod=755 <<'EOT' /entrypoint.sh
#!/bin/sh

VTOY_PATH=$PWD

date +"%Y/%m/%d %H:%M:%S"
echo downloading environment ...

wget -nc -P $VTOY_PATH/DOC/ https://github.com/ventoy/vtoytoolchain/releases/download/1.0/dietlibc-0.34.tar.xz
wget -nc -P $VTOY_PATH/DOC/ https://github.com/ventoy/vtoytoolchain/releases/download/1.0/musl-1.2.1.tar.gz
wget -nc -P $VTOY_PATH/GRUB2/ https://github.com/ventoy/vtoytoolchain/releases/download/1.0/grub-2.04.tar.xz
wget -nc -O $VTOY_PATH/EDK2/edk2-edk2-stable201911.zip https://codeload.github.com/tianocore/edk2/zip/edk2-stable201911

wget -nc -O $VTOY_PATH/ExFAT/exfat-1.3.0.zip  https://codeload.github.com/relan/exfat/zip/v1.3.0
wget -nc -O $VTOY_PATH/ExFAT/libfuse-fuse-2.9.9.zip  https://codeload.github.com/libfuse/libfuse/zip/fuse-2.9.9

date +"%Y/%m/%d %H:%M:%S"
echo downloading environment finish...

date +"%Y/%m/%d %H:%M:%S"
echo downloading upstream pre-built binrary files ...

#7za.exe 
echo "download 7za.exe"
mkdir -p $VTOY_PATH/INSTALL/ventoy/7z/64  $VTOY_PATH/INSTALL/ventoy/7z/32
wget -nc -O $VTOY_PATH/INSTALL/ventoy/7z/64/7za  https://github.com/ventoy/7zip/releases/download/ventoy-7zip-2605/7za-x64.exe
wget -nc -O $VTOY_PATH/INSTALL/ventoy/7z/32/7za  https://github.com/ventoy/7zip/releases/download/ventoy-7zip-2605/7za-x86.exe
wget -nc -O /tmp/7z-checksum  https://github.com/ventoy/7zip/releases/download/ventoy-7zip-2605/SHA256SUMS
sed "s#7za-x64.exe#$VTOY_PATH/INSTALL/ventoy/7z/64/7za#g" -i /tmp/7z-checksum
sed "s#7za-x86.exe#$VTOY_PATH/INSTALL/ventoy/7z/32/7za#g" -i /tmp/7z-checksum
sha256sum -c /tmp/7z-checksum || exit 1
echo "7za checksum success"
xz --check=crc32 $VTOY_PATH/INSTALL/ventoy/7z/64/7za
xz --check=crc32 $VTOY_PATH/INSTALL/ventoy/7z/32/7za

echo downloading upstream pre-built binrary files finish...

# all_in_one.sh

cilog() {
    datestr=$(date +"%Y/%m/%d %H:%M:%S")
    echo "$datestr $*"
}

LOG=$VTOY_PATH/DOC/build.log
[ -f $LOG ] && rm -f $LOG

cd $VTOY_PATH/DOC
cilog "prepare_env ..."
# prepare_env.sh

[ -d /opt/diet64 ] || sh ./installdietlibc.sh
[ -d /usr/local/musl ] || sh ./installmusl.sh
# [ -d /opt/gcc-linaro-7.4.1-2019.02-x86_64_aarch64-linux-gnu ] || tar xf /opt/gcc-linaro-7.4.1-2019.02-x86_64_aarch64-linux-gnu.tar.xz  -C /opt
# [ -d /opt/aarch64--uclibc--stable-2020.08-1 ] || tar xf /opt/aarch64--uclibc--stable-2020.08-1.tar.bz2  -C /opt
# [ -d /opt/mips-loongson-gcc7.3-linux-gnu ] || tar xf /opt/mips-loongson-gcc7.3-2019.06-29-linux-gnu.tar.gz  -C /opt


# export PATH=$PATH:/opt/gcc-linaro-7.4.1-2019.02-x86_64_aarch64-linux-gnu/bin:/opt/aarch64--uclibc--stable-2020.08-1/bin:/opt/mips-loongson-gcc7.3-linux-gnu/2019.06-29/bin/:/opt/mips64el-linux-musl-gcc730/bin/

cilog "build grub2 ..."
cd $VTOY_PATH/GRUB2
sh buildgrub.sh >> $LOG 2>&1 || exit 1

cilog "build ipxe ..."
cd $VTOY_PATH/IPXE
sh buildipxe.sh >> $LOG 2>&1 || exit 1

cilog "build edk2 ..."
cd $VTOY_PATH/EDK2
sh buildedk.sh >> $LOG 2>&1 || exit 1



#
# We almost rarely modifiy these code, so no need to build them everytime
# If you want to rebuild them, just uncomment them.
#

#cd $VTOY_PATH/VtoyTool
#sh build.sh || exit 1

#cd $VTOY_PATH/vtoycli/fat_io_lib
#sh buildlib.sh

#cd $VTOY_PATH/vtoycli
#sh build.sh || exit 1

cd $VTOY_PATH/FUSEISO
sh build.sh  >> $LOG 2>&1
sh build_aarch64.sh  >> $LOG 2>&1


# cd $VTOY_PATH/ExFAT
# sh buidlibfuse.sh  >> $LOG 2>&1 || exit 1
# sh buidexfat.sh  >> $LOG 2>&1 || exit 1
# /bin/cp -a EXFAT/shared/mkexfatfs   $VTOY_PATH/INSTALL/tool/mkexfatfs_64
# /bin/cp -a EXFAT/shared/mount.exfat-fuse   $VTOY_PATH/INSTALL/tool/mount.exfat-fuse_64


# cd $VTOY_PATH/SQUASHFS/SRC
# sh build_lz4.sh  >> $LOG 2>&1
# sh build_lzma.sh >> $LOG 2>&1
# sh build_lzo.sh  >> $LOG 2>&1
# sh build_zstd.sh >> $LOG 2>&1

# cd $VTOY_PATH/SQUASHFS/squashfs-tools-4.4/squashfs-tools
# sh build.sh  >> $LOG 2>&1

# cd $VTOY_PATH/VBLADE/vblade-master
# sh build.sh  >> $LOG 2>&1

cd $VTOY_PATH/INSTALL

if [ "$1" = "CI" ]; then
    Ver=$(date +%m%d%H%M)
    sed "s/VENTOY_VERSION=.*/VENTOY_VERSION=\"$Ver\"/"  -i ./grub/grub.cfg
fi

cilog "packing ventoy-$Ver ..."
sh ventoy_pack.sh $1 >> $LOG 2>&1 || exit 1

echo -e '\n============== SUCCESS ==================\n'
exec "$@"
EOT

RUN groupadd --gid "${USER_GID}" "${USERNAME}" \
    && useradd \
        --uid "${USER_UID}" \
        --gid "${USER_GID}" \
        --create-home \
        --shell /bin/bash \
        "${USERNAME}" \
    && echo "${USERNAME} ALL=(ALL) NOPASSWD:ALL" > "/etc/sudoers.d/${USERNAME}" \
    && chmod 0440 "/etc/sudoers.d/${USERNAME}"

USER ${USERNAME}
WORKDIR /workspaces