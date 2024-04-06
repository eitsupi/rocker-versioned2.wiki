efd33b5f5f09
================
2024-04-06 11:06:35 UTC

- [Image info](#image-info)
  - [Platforms](#platforms)
- [Installed packages](#installed-packages)
  - [apt packages](#apt-packages)
  - [R packages](#r-packages)
  - [Python3 pip packages](#python3-pip-packages)

*This report was generated from
[`2ef60b7`](https://github.com/rocker-org/rocker-versioned2/tree/2ef60b79993496e79356d403cd43955bbbd74804),
and based on the amd64 architecture image.*

## Image info

| name          | value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|:--------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ImageID       | `sha256:efd33b5f5f091eda521334224341814abf4c057b658d757600fecac8ee9ee925`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| RepoTags      | `rocker/cuda:4.2.0-cuda11.1`, `rocker/r-ver:4.2.0-cuda11.1`, `ghcr.io/rocker-org/cuda:4.2.0-cuda11.1`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| RepoDigests   | `rocker/cuda@sha256:7369272c7f1ce3b9f90b05c42bc0d36d28c8001f2b141c015808840077b46fad`, `rocker/r-ver@sha256:7369272c7f1ce3b9f90b05c42bc0d36d28c8001f2b141c015808840077b46fad`, `ghcr.io/rocker-org/cuda@sha256:7369272c7f1ce3b9f90b05c42bc0d36d28c8001f2b141c015808840077b46fad`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ImageSource   | <https://github.com/rocker-org/rocker-versioned2>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| ImageRevision | 04a01090f57c1bab45ac9201ee69f2596f217db2                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| BaseImage     | `docker.io/nvidia/cuda:11.1.1-cudnn8-devel-ubuntu20.04`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| CreatedTime   | 2024-02-29T10:19:17.321719741Z                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| Size          | 10,753MB                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| Env           | PATH=/usr/local/nvidia/bin:/usr/local/cuda/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/bin, NVARCH=x86_64, NVIDIA_REQUIRE_CUDA=cuda\>=11.1 brand=tesla,driver\>=418,driver\<419 brand=tesla,driver\>=450,driver\<451, NV_CUDA_CUDART_VERSION=11.1.74-1, NV_CUDA_COMPAT_PACKAGE=cuda-compat-11-1, CUDA_VERSION=11.1.1, LD_LIBRARY_PATH=/usr/local/nvidia/lib:/usr/local/nvidia/lib64, NVIDIA_VISIBLE_DEVICES=all, NVIDIA_DRIVER_CAPABILITIES=compute,utility, NV_CUDA_LIB_VERSION=11.1.1-1, NV_NVTX_VERSION=11.1.74-1, NV_LIBNPP_VERSION=11.1.2.301-1, NV_LIBNPP_PACKAGE=libnpp-11-1=11.1.2.301-1, NV_LIBCUSPARSE_VERSION=11.3.0.10-1, NV_LIBCUBLAS_PACKAGE_NAME=libcublas-11-1, NV_LIBCUBLAS_VERSION=11.3.0.106-1, NV_LIBCUBLAS_PACKAGE=libcublas-11-1=11.3.0.106-1, NV_LIBNCCL_PACKAGE_NAME=libnccl2, NV_LIBNCCL_PACKAGE_VERSION=2.8.4-1, NCCL_VERSION=2.8.4-1, NV_LIBNCCL_PACKAGE=libnccl2=2.8.4-1+cuda11.1, NVIDIA_PRODUCT_NAME=CUDA, NV_CUDA_CUDART_DEV_VERSION=11.1.74-1, NV_NVML_DEV_VERSION=11.1.74-1, NV_LIBCUSPARSE_DEV_VERSION=11.3.0.10-1, NV_LIBNPP_DEV_VERSION=11.1.2.301-1, NV_LIBNPP_DEV_PACKAGE=libnpp-dev-11-1=11.1.2.301-1, NV_LIBCUBLAS_DEV_VERSION=11.3.0.106-1, NV_LIBCUBLAS_DEV_PACKAGE_NAME=libcublas-dev-11-1, NV_LIBCUBLAS_DEV_PACKAGE=libcublas-dev-11-1=11.3.0.106-1, NV_CUDA_NSIGHT_COMPUTE_VERSION=11.1.1-1, NV_CUDA_NSIGHT_COMPUTE_DEV_PACKAGE=cuda-nsight-compute-11-1=11.1.1-1, NV_NVPROF_VERSION=11.1.105-1, NV_NVPROF_DEV_PACKAGE=cuda-nvprof-11-1=11.1.105-1, NV_LIBNCCL_DEV_PACKAGE_NAME=libnccl-dev, NV_LIBNCCL_DEV_PACKAGE_VERSION=2.8.4-1, NV_LIBNCCL_DEV_PACKAGE=libnccl-dev=2.8.4-1+cuda11.1, LIBRARY_PATH=/usr/local/cuda/lib64/stubs, NV_CUDNN_VERSION=8.0.5.39, NV_CUDNN_PACKAGE_NAME=libcudnn8, NV_CUDNN_PACKAGE=libcudnn8=8.0.5.39-1+cuda11.1, NV_CUDNN_PACKAGE_DEV=libcudnn8-dev=8.0.5.39-1+cuda11.1, R_VERSION=4.2.0, R_HOME=/usr/local/lib/R, TZ=Etc/UTC, NVBLAS_CONFIG_FILE=/etc/nvblas.conf, PYTHON_CONFIGURE_OPTS=--enable-shared, RETICULATE_AUTOCONFIGURE=0, CRAN=<https://p3m.dev/cran/__linux__/focal/2022-06-22>, LANG=en_US.UTF-8 |
| ExposedPorts  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Entrypoint    | \["/opt/nvidia/nvidia_entrypoint.sh"\]                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Cmd           |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |

You can install this image with a command with a RepoDigests, like the
following:

``` shell
docker pull rocker/cuda@sha256:7369272c7f1ce3b9f90b05c42bc0d36d28c8001f2b141c015808840077b46fad
```

### Platforms

The digests for each platform are as follows.

| platform    | RepoDigests                                                                                       |
|:------------|:--------------------------------------------------------------------------------------------------|
| linux/amd64 | `docker.io/rocker/cuda@sha256:218c64141740b3a59c79148f89eea8830461d88d8aa17a55341a5879ac118566`   |
| linux/amd64 | `docker.io/rocker/r-ver@sha256:218c64141740b3a59c79148f89eea8830461d88d8aa17a55341a5879ac118566`  |
| linux/amd64 | `ghcr.io/rocker-org/cuda@sha256:218c64141740b3a59c79148f89eea8830461d88d8aa17a55341a5879ac118566` |

## Installed packages

### apt packages

| package                   | version                           |
|:--------------------------|:----------------------------------|
| adduser                   | 3.118ubuntu2                      |
| apt                       | 2.0.9                             |
| base-files                | 11ubuntu5.7                       |
| base-passwd               | 3.5.47                            |
| bash                      | 5.0-6ubuntu1.2                    |
| bash-completion           | 1:2.10-1ubuntu1                   |
| binutils                  | 2.34-6ubuntu1.6                   |
| binutils-common           | 2.34-6ubuntu1.6                   |
| binutils-x86-64-linux-gnu | 2.34-6ubuntu1.6                   |
| bsdutils                  | 1:2.34-0.1ubuntu9.4               |
| bzip2                     | 1.0.8-2                           |
| ca-certificates           | 20230311ubuntu0.20.04.1           |
| coreutils                 | 8.30-3ubuntu2                     |
| cpp                       | 4:9.3.0-1ubuntu2                  |
| cpp-9                     | 9.4.0-1ubuntu1~20.04.2            |
| cuda-compat-11-1          | 455.45.01-1                       |
| cuda-cudart-11-1          | 11.1.74-1                         |
| cuda-cudart-dev-11-1      | 11.1.74-1                         |
| cuda-driver-dev-11-1      | 11.1.74-1                         |
| cuda-libraries-11-1       | 11.1.1-1                          |
| cuda-libraries-dev-11-1   | 11.1.1-1                          |
| cuda-nsight-compute-11-1  | 11.1.1-1                          |
| cuda-nvml-dev-11-1        | 11.1.74-1                         |
| cuda-nvprof-11-1          | 11.1.105-1                        |
| cuda-nvrtc-11-1           | 11.1.105-1                        |
| cuda-nvrtc-dev-11-1       | 11.1.105-1                        |
| cuda-nvtx-11-1            | 11.1.74-1                         |
| dash                      | 0.5.10.2-6                        |
| debconf                   | 1.5.73                            |
| debianutils               | 4.9.1                             |
| diffutils                 | 1:3.7-3                           |
| dirmngr                   | 2.2.19-3ubuntu2.2                 |
| dpkg                      | 1.19.7ubuntu3.2                   |
| e2fsprogs                 | 1.45.5-2ubuntu1.1                 |
| fdisk                     | 2.34-0.1ubuntu9.4                 |
| file                      | 1:5.38-4                          |
| findutils                 | 4.7.0-1ubuntu1                    |
| fontconfig                | 2.13.1-2ubuntu3                   |
| fontconfig-config         | 2.13.1-2ubuntu3                   |
| fonts-dejavu-core         | 2.37-1                            |
| fonts-texgyre             | 20180621-3                        |
| freeglut3                 | 2.8.1-3                           |
| g++                       | 4:9.3.0-1ubuntu2                  |
| g++-9                     | 9.4.0-1ubuntu1~20.04.2            |
| gcc                       | 4:9.3.0-1ubuntu2                  |
| gcc-10-base               | 10.5.0-1ubuntu1~20.04             |
| gcc-9                     | 9.4.0-1ubuntu1~20.04.2            |
| gcc-9-base                | 9.4.0-1ubuntu1~20.04.2            |
| gfortran                  | 4:9.3.0-1ubuntu2                  |
| gfortran-9                | 9.4.0-1ubuntu1~20.04.2            |
| gnupg                     | 2.2.19-3ubuntu2.2                 |
| gnupg-l10n                | 2.2.19-3ubuntu2.2                 |
| gnupg-utils               | 2.2.19-3ubuntu2.2                 |
| gnupg2                    | 2.2.19-3ubuntu2.2                 |
| gpg                       | 2.2.19-3ubuntu2.2                 |
| gpg-agent                 | 2.2.19-3ubuntu2.2                 |
| gpg-wks-client            | 2.2.19-3ubuntu2.2                 |
| gpg-wks-server            | 2.2.19-3ubuntu2.2                 |
| gpgconf                   | 2.2.19-3ubuntu2.2                 |
| gpgsm                     | 2.2.19-3ubuntu2.2                 |
| gpgv                      | 2.2.19-3ubuntu2.2                 |
| grep                      | 3.4-1                             |
| gsfonts                   | 1:8.11+urwcyr1.0.7~pre44-4.4      |
| gzip                      | 1.10-0ubuntu4.1                   |
| hostname                  | 3.23                              |
| init-system-helpers       | 1.57                              |
| libacl1                   | 2.2.53-6                          |
| libapt-pkg6.0             | 2.0.9                             |
| libasan5                  | 9.4.0-1ubuntu1~20.04.2            |
| libasn1-8-heimdal         | 7.7.0+dfsg-1ubuntu1.4             |
| libassuan0                | 2.5.3-7ubuntu2                    |
| libatomic1                | 10.5.0-1ubuntu1~20.04             |
| libattr1                  | 1:2.4.48-5                        |
| libaudit-common           | 1:2.8.5-2ubuntu6                  |
| libaudit1                 | 1:2.8.5-2ubuntu6                  |
| libbinutils               | 2.34-6ubuntu1.6                   |
| libblas-dev               | 3.9.0-1build1                     |
| libblas3                  | 3.9.0-1build1                     |
| libblkid1                 | 2.34-0.1ubuntu9.4                 |
| libbrotli1                | 1.0.7-6ubuntu0.1                  |
| libbsd0                   | 0.10.0-1                          |
| libbz2-1.0                | 1.0.8-2                           |
| libbz2-ocaml              | 0.6.0-10build1                    |
| libc-bin                  | 2.31-0ubuntu9.12                  |
| libc-dev-bin              | 2.31-0ubuntu9.12                  |
| libc6                     | 2.31-0ubuntu9.12                  |
| libc6-dev                 | 2.31-0ubuntu9.12                  |
| libcairo2                 | 1.16.0-4ubuntu1                   |
| libcap-ng0                | 0.7.9-2.1build1                   |
| libcc1-0                  | 10.5.0-1ubuntu1~20.04             |
| libcom-err2               | 1.45.5-2ubuntu1.1                 |
| libcrypt-dev              | 1:4.4.10-10ubuntu4                |
| libcrypt1                 | 1:4.4.10-10ubuntu4                |
| libctf-nobfd0             | 2.34-6ubuntu1.6                   |
| libctf0                   | 2.34-6ubuntu1.6                   |
| libcudnn8-dev             | 8.0.5.39-1+cuda11.1               |
| libcufft-11-1             | 10.3.0.105-1                      |
| libcufft-dev-11-1         | 10.3.0.105-1                      |
| libcurand-11-1            | 10.2.2.105-1                      |
| libcurand-dev-11-1        | 10.2.2.105-1                      |
| libcurl4                  | 7.68.0-1ubuntu2.21                |
| libcusolver-11-1          | 11.0.1.105-1                      |
| libcusolver-dev-11-1      | 11.0.1.105-1                      |
| libcusparse-11-1          | 11.3.0.10-1                       |
| libcusparse-dev-11-1      | 11.3.0.10-1                       |
| libdatrie1                | 0.2.12-3                          |
| libdb5.3                  | 5.3.28+dfsg1-0.6ubuntu2           |
| libdebconfclient0         | 0.251ubuntu1                      |
| libdrm-amdgpu1            | 2.4.107-8ubuntu1~20.04.2          |
| libdrm-common             | 2.4.107-8ubuntu1~20.04.2          |
| libdrm-intel1             | 2.4.107-8ubuntu1~20.04.2          |
| libdrm-nouveau2           | 2.4.107-8ubuntu1~20.04.2          |
| libdrm-radeon1            | 2.4.107-8ubuntu1~20.04.2          |
| libdrm2                   | 2.4.107-8ubuntu1~20.04.2          |
| libedit2                  | 3.1-20191231-1                    |
| libelf1                   | 0.176-1.1ubuntu0.1                |
| libexpat1                 | 2.2.9-1ubuntu0.6                  |
| libexpat1-dev             | 2.2.9-1ubuntu0.6                  |
| libext2fs2                | 1.45.5-2ubuntu1.1                 |
| libfdisk1                 | 2.34-0.1ubuntu9.4                 |
| libffi7                   | 3.3-4                             |
| libfontconfig1            | 2.13.1-2ubuntu3                   |
| libfreetype6              | 2.10.1-2ubuntu0.3                 |
| libfribidi0               | 1.0.8-2ubuntu0.1                  |
| libgcc-9-dev              | 9.4.0-1ubuntu1~20.04.2            |
| libgcc-s1                 | 10.5.0-1ubuntu1~20.04             |
| libgcrypt20               | 1.8.5-5ubuntu1.1                  |
| libgfortran-9-dev         | 9.4.0-1ubuntu1~20.04.2            |
| libgfortran5              | 10.5.0-1ubuntu1~20.04             |
| libgl1                    | 1.3.2-1~ubuntu0.20.04.2           |
| libgl1-mesa-dri           | 21.2.6-0ubuntu0.1~20.04.2         |
| libgl1-mesa-glx           | 21.2.6-0ubuntu0.1~20.04.2         |
| libglapi-mesa             | 21.2.6-0ubuntu0.1~20.04.2         |
| libglib2.0-0              | 2.64.6-1~ubuntu20.04.6            |
| libglib2.0-data           | 2.64.6-1~ubuntu20.04.6            |
| libglvnd0                 | 1.3.2-1~ubuntu0.20.04.2           |
| libglx-mesa0              | 21.2.6-0ubuntu0.1~20.04.2         |
| libglx0                   | 1.3.2-1~ubuntu0.20.04.2           |
| libgmp10                  | 2:6.2.0+dfsg-4ubuntu0.1           |
| libgnutls30               | 3.6.13-2ubuntu1.8                 |
| libgomp1                  | 10.5.0-1ubuntu1~20.04             |
| libgpg-error0             | 1.37-1                            |
| libgraphite2-3            | 1.3.13-11build1                   |
| libgssapi-krb5-2          | 1.17-6ubuntu4.4                   |
| libgssapi3-heimdal        | 7.7.0+dfsg-1ubuntu1.4             |
| libharfbuzz0b             | 2.6.4-1ubuntu4.2                  |
| libhcrypto4-heimdal       | 7.7.0+dfsg-1ubuntu1.4             |
| libheimbase1-heimdal      | 7.7.0+dfsg-1ubuntu1.4             |
| libheimntlm0-heimdal      | 7.7.0+dfsg-1ubuntu1.4             |
| libhogweed5               | 3.5.1+really3.5.1-2ubuntu0.2      |
| libhx509-5-heimdal        | 7.7.0+dfsg-1ubuntu1.4             |
| libice6                   | 2:1.0.10-0ubuntu1                 |
| libicu66                  | 66.1-2ubuntu2.1                   |
| libidn2-0                 | 2.2.0-2                           |
| libisl22                  | 0.22.1-1                          |
| libitm1                   | 10.5.0-1ubuntu1~20.04             |
| libjbig0                  | 2.1-3.1ubuntu0.20.04.1            |
| libjpeg-turbo-progs       | 2.0.3-0ubuntu1.20.04.3            |
| libjpeg-turbo-test        | 2.0.3-0ubuntu1.20.04.3            |
| libjpeg-turbo8            | 2.0.3-0ubuntu1.20.04.3            |
| libjpeg-turbo8-dbg        | 2.0.3-0ubuntu1.20.04.3            |
| libjpeg-turbo8-dev        | 2.0.3-0ubuntu1.20.04.3            |
| libjpeg8                  | 8c-2ubuntu8                       |
| libk5crypto3              | 1.17-6ubuntu4.4                   |
| libkeyutils1              | 1.6-6ubuntu1.1                    |
| libkrb5-26-heimdal        | 7.7.0+dfsg-1ubuntu1.4             |
| libkrb5-3                 | 1.17-6ubuntu4.4                   |
| libkrb5support0           | 1.17-6ubuntu4.4                   |
| libksba8                  | 1.3.5-2ubuntu0.20.04.2            |
| liblapack-dev             | 3.9.0-1build1                     |
| liblapack3                | 3.9.0-1build1                     |
| libldap-2.4-2             | 2.4.49+dfsg-2ubuntu1.9            |
| libldap-common            | 2.4.49+dfsg-2ubuntu1.9            |
| libllvm12                 | 1:12.0.0-3ubuntu1~20.04.5         |
| liblsan0                  | 10.5.0-1ubuntu1~20.04             |
| liblz4-1                  | 1.9.2-2ubuntu0.20.04.1            |
| liblzma-doc               | 5.2.4-1ubuntu1.1                  |
| liblzma5                  | 5.2.4-1ubuntu1.1                  |
| libmagic-mgc              | 1:5.38-4                          |
| libmagic1                 | 1:5.38-4                          |
| libmount1                 | 2.34-0.1ubuntu9.4                 |
| libmpc3                   | 1.1.0-1                           |
| libmpdec2                 | 2.4.2-3                           |
| libmpfr6                  | 4.0.2-1                           |
| libncurses6               | 6.2-0ubuntu2.1                    |
| libncursesw5              | 6.2-0ubuntu2.1                    |
| libncursesw6              | 6.2-0ubuntu2.1                    |
| libnettle7                | 3.5.1+really3.5.1-2ubuntu0.2      |
| libnghttp2-14             | 1.40.0-1ubuntu0.2                 |
| libnpp-11-1               | 11.1.2.301-1                      |
| libnpp-dev-11-1           | 11.1.2.301-1                      |
| libnpth0                  | 1.6-1                             |
| libnvjpeg-11-1            | 11.3.0.105-1                      |
| libnvjpeg-dev-11-1        | 11.3.0.105-1                      |
| libopenblas-dev           | 0.3.8+ds-1ubuntu0.20.04.1         |
| libopenblas-pthread-dev   | 0.3.8+ds-1ubuntu0.20.04.1         |
| libopenblas0              | 0.3.8+ds-1ubuntu0.20.04.1         |
| libopenblas0-pthread      | 0.3.8+ds-1ubuntu0.20.04.1         |
| libp11-kit0               | 0.23.20-1ubuntu0.1                |
| libpam-modules            | 1.3.1-5ubuntu4.6                  |
| libpam-modules-bin        | 1.3.1-5ubuntu4.6                  |
| libpam-runtime            | 1.3.1-5ubuntu4.6                  |
| libpam0g                  | 1.3.1-5ubuntu4.6                  |
| libpango-1.0-0            | 1.44.7-2ubuntu4                   |
| libpangocairo-1.0-0       | 1.44.7-2ubuntu4                   |
| libpangoft2-1.0-0         | 1.44.7-2ubuntu4                   |
| libpciaccess0             | 0.16-0ubuntu1                     |
| libpcre2-16-0             | 10.34-7ubuntu0.1                  |
| libpcre2-32-0             | 10.34-7ubuntu0.1                  |
| libpcre2-8-0              | 10.34-7ubuntu0.1                  |
| libpcre2-posix2           | 10.34-7ubuntu0.1                  |
| libpcre3                  | 2:8.39-12ubuntu0.1                |
| libpixman-1-0             | 0.38.4-0ubuntu2.1                 |
| libpng-dev                | 1.6.37-2                          |
| libpng16-16               | 1.6.37-2                          |
| libprocps8                | 2:3.3.16-1ubuntu2.3               |
| libpsl5                   | 0.21.0-1ubuntu1                   |
| libpython3-dev            | 3.8.2-0ubuntu2                    |
| libpython3-stdlib         | 3.8.2-0ubuntu2                    |
| libpython3.8              | 3.8.10-0ubuntu1~20.04.9           |
| libpython3.8-dev          | 3.8.10-0ubuntu1~20.04.9           |
| libpython3.8-minimal      | 3.8.10-0ubuntu1~20.04.9           |
| libpython3.8-stdlib       | 3.8.10-0ubuntu1~20.04.9           |
| libquadmath0              | 10.5.0-1ubuntu1~20.04             |
| libreadline8              | 8.0-4                             |
| libroken18-heimdal        | 7.7.0+dfsg-1ubuntu1.4             |
| librtmp1                  | 2.4+20151223.gitfa8646d.1-2build1 |
| libsasl2-2                | 2.1.27+dfsg-2ubuntu0.1            |
| libsasl2-modules-db       | 2.1.27+dfsg-2ubuntu0.1            |
| libseccomp2               | 2.5.1-1ubuntu1~20.04.2            |
| libselinux1               | 3.0-1build2                       |
| libsemanage-common        | 3.0-1build2                       |
| libsemanage1              | 3.0-1build2                       |
| libsensors-config         | 1:3.6.0-2ubuntu1.1                |
| libsensors5               | 1:3.6.0-2ubuntu1.1                |
| libsepol1                 | 3.0-1ubuntu0.1                    |
| libsm6                    | 2:1.2.3-1                         |
| libsmartcols1             | 2.34-0.1ubuntu9.4                 |
| libsqlite3-0              | 3.31.1-4ubuntu0.5                 |
| libss2                    | 1.45.5-2ubuntu1.1                 |
| libssh-4                  | 0.9.3-2ubuntu2.5                  |
| libssl1.1                 | 1.1.1f-1ubuntu2.20                |
| libstdc++-9-dev           | 9.4.0-1ubuntu1~20.04.2            |
| libstdc++6                | 10.5.0-1ubuntu1~20.04             |
| libsystemd0               | 245.4-4ubuntu3.22                 |
| libtasn1-6                | 4.16.0-2                          |
| libthai-data              | 0.1.28-3                          |
| libthai0                  | 0.1.28-3                          |
| libtiff-doc               | 4.1.0+git191117-2ubuntu0.20.04.12 |
| libtiff-opengl            | 4.1.0+git191117-2ubuntu0.20.04.12 |
| libtiff-tools             | 4.1.0+git191117-2ubuntu0.20.04.12 |
| libtiff5                  | 4.1.0+git191117-2ubuntu0.20.04.12 |
| libtiffxx5                | 4.1.0+git191117-2ubuntu0.20.04.12 |
| libtinfo5                 | 6.2-0ubuntu2.1                    |
| libtinfo6                 | 6.2-0ubuntu2.1                    |
| libtsan0                  | 10.5.0-1ubuntu1~20.04             |
| libturbojpeg              | 2.0.3-0ubuntu1.20.04.3            |
| libubsan1                 | 10.5.0-1ubuntu1~20.04             |
| libudev1                  | 245.4-4ubuntu3.22                 |
| libunistring2             | 0.9.10-2                          |
| libuuid1                  | 2.34-0.1ubuntu9.4                 |
| libvulkan1                | 1.2.131.2-1                       |
| libwebp6                  | 0.6.1-2ubuntu0.20.04.3            |
| libwind0-heimdal          | 7.7.0+dfsg-1ubuntu1.4             |
| libx11-6                  | 2:1.6.9-2ubuntu1.6                |
| libx11-data               | 2:1.6.9-2ubuntu1.6                |
| libx11-xcb1               | 2:1.6.9-2ubuntu1.6                |
| libxau6                   | 1:1.0.9-0ubuntu1                  |
| libxcb-dri2-0             | 1.14-2                            |
| libxcb-dri3-0             | 1.14-2                            |
| libxcb-glx0               | 1.14-2                            |
| libxcb-present0           | 1.14-2                            |
| libxcb-render0            | 1.14-2                            |
| libxcb-shm0               | 1.14-2                            |
| libxcb-sync1              | 1.14-2                            |
| libxcb-xfixes0            | 1.14-2                            |
| libxcb1                   | 1.14-2                            |
| libxdmcp6                 | 1:1.1.3-0ubuntu1                  |
| libxext6                  | 2:1.3.4-0ubuntu1                  |
| libxfixes3                | 1:5.0.3-2                         |
| libxi6                    | 2:1.7.10-0ubuntu1                 |
| libxrender1               | 1:0.9.10-1                        |
| libxshmfence1             | 1.3-1                             |
| libxt6                    | 1:1.1.5-1                         |
| libxxf86vm1               | 1:1.1.4-1build1                   |
| libzstd1                  | 1.4.4+dfsg-3ubuntu0.1             |
| linux-libc-dev            | 5.4.0-166.183                     |
| locales                   | 2.31-0ubuntu9.14                  |
| login                     | 1:4.8.1-1ubuntu5.20.04.4          |
| logsave                   | 1.45.5-2ubuntu1.1                 |
| lsb-base                  | 11.1.0ubuntu2                     |
| make                      | 4.2.1-1.2                         |
| mawk                      | 1.3.4.20200120-2                  |
| mime-support              | 3.64ubuntu1                       |
| mount                     | 2.34-0.1ubuntu9.4                 |
| ncurses-base              | 6.2-0ubuntu2.1                    |
| ncurses-bin               | 6.2-0ubuntu2.1                    |
| nsight-compute-2020.2.1   | 2020.2.1.8-1                      |
| ocaml-base-nox            | 4.08.1-8                          |
| openssl                   | 1.1.1f-1ubuntu2.20                |
| passwd                    | 1:4.8.1-1ubuntu5.20.04.4          |
| perl-base                 | 5.30.0-9ubuntu0.5                 |
| pinentry-curses           | 1.1.0-3build1                     |
| procps                    | 2:3.3.16-1ubuntu2.3               |
| python-pip-whl            | 20.0.2-5ubuntu1.10                |
| python3                   | 3.8.2-0ubuntu2                    |
| python3-dev               | 3.8.2-0ubuntu2                    |
| python3-distutils         | 3.8.10-0ubuntu1~20.04             |
| python3-lib2to3           | 3.8.10-0ubuntu1~20.04             |
| python3-minimal           | 3.8.2-0ubuntu2                    |
| python3-pip               | 20.0.2-5ubuntu1.10                |
| python3-pkg-resources     | 45.2.0-1ubuntu0.1                 |
| python3-setuptools        | 45.2.0-1ubuntu0.1                 |
| python3-venv              | 3.8.2-0ubuntu2                    |
| python3-wheel             | 0.34.2-1ubuntu0.1                 |
| python3.8                 | 3.8.10-0ubuntu1~20.04.9           |
| python3.8-dev             | 3.8.10-0ubuntu1~20.04.9           |
| python3.8-minimal         | 3.8.10-0ubuntu1~20.04.9           |
| python3.8-venv            | 3.8.10-0ubuntu1~20.04.9           |
| readline-common           | 8.0-4                             |
| sed                       | 4.7-1                             |
| sensible-utils            | 0.0.12+nmu1                       |
| swig                      | 4.0.1-5build1                     |
| swig4.0                   | 4.0.1-5build1                     |
| sysvinit-utils            | 2.96-2.1ubuntu1                   |
| tar                       | 1.30+dfsg-7ubuntu0.20.04.3        |
| tzdata                    | 2023d-0ubuntu0.20.04              |
| ubuntu-keyring            | 2020.02.11.4                      |
| ucf                       | 3.0038+nmu1                       |
| unzip                     | 6.0-25ubuntu1.2                   |
| util-linux                | 2.34-0.1ubuntu9.4                 |
| x11-common                | 1:7.7+19ubuntu14                  |
| zip                       | 3.0-11build1                      |
| zlib1g                    | 1:1.2.11.dfsg-2ubuntu1.5          |
| zlib1g-dev                | 1:1.2.11.dfsg-2ubuntu1.5          |

### R packages

| package    | version |
|:-----------|:--------|
| docopt     | 0.7.1   |
| here       | 1.0.1   |
| jsonlite   | 1.8.0   |
| littler    | 0.3.15  |
| png        | 0.1-7   |
| rappdirs   | 0.3.3   |
| Rcpp       | 1.0.8.3 |
| RcppTOML   | 0.1.7   |
| reticulate | 1.25    |
| rprojroot  | 2.0.3   |
| withr      | 2.5.0   |
| base       | 4.2.0   |
| boot       | 1.3-28  |
| class      | 7.3-20  |
| cluster    | 2.1.3   |
| codetools  | 0.2-18  |
| compiler   | 4.2.0   |
| datasets   | 4.2.0   |
| foreign    | 0.8-82  |
| graphics   | 4.2.0   |
| grDevices  | 4.2.0   |
| grid       | 4.2.0   |
| KernSmooth | 2.23-20 |
| lattice    | 0.20-45 |
| MASS       | 7.3-56  |
| Matrix     | 1.4-1   |
| methods    | 4.2.0   |
| mgcv       | 1.8-40  |
| nlme       | 3.1-157 |
| nnet       | 7.3-17  |
| parallel   | 4.2.0   |
| rpart      | 4.1.16  |
| spatial    | 7.3-15  |
| splines    | 4.2.0   |
| stats      | 4.2.0   |
| stats4     | 4.2.0   |
| survival   | 3.3-1   |
| tcltk      | 4.2.0   |
| tools      | 4.2.0   |
| utils      | 4.2.0   |

### Python3 pip packages

| package    | version |
|:-----------|:--------|
| pip        | 20.0.2  |
| setuptools | 45.2.0  |
| wheel      | 0.34.2  |
