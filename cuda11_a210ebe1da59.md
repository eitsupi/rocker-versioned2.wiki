a210ebe1da59
================
2021-09-10 14:41:18 UTC

-   [Image info](#image-info)
-   [Installed packages](#installed-packages)
    -   [apt packages](#apt-packages)
    -   [R packages](#r-packages)
    -   [Python3 pip packages](#python3-pip-packages)

*This report was generated from
[`fab4493`](https://github.com/rocker-org/rocker-versioned2/tree/fab44938ca9c54b8a83cfd68710912583e26ee7a).*

## Image info

<div class="kable-table">

| name          | value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
|:--------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ImageID       | `sha256:a210ebe1da59c21ec838b1333300801f32f7f59865dfa968deaf84cd0f204fc7`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| RepoTags      | `rocker/cuda:4-cuda11.1`, `rocker/cuda:4.1-cuda11.1`, `rocker/cuda:4.1.1-cuda11.1`, `rocker/cuda:cuda11.1`, `rocker/r-ver:4.1.1-cuda11.1`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| RepoDigests   | `rocker/cuda@sha256:d3730ddc6dd88a53ac7b707560b832c7240a434539644ce9ebdac7391995f2d8`, `rocker/r-ver@sha256:d3730ddc6dd88a53ac7b707560b832c7240a434539644ce9ebdac7391995f2d8`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| ImageSource   | <https://github.com/rocker-org/rocker-versioned2>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| ImageRevision | daf1b2f570254773dbf4aced68c90ebb1f876c30                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| CreatedTime   | 2021-09-01T14:46:25.457241321Z                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| Size          | 10,192MB                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| Env           | PATH=/opt/venv/reticulate/bin:/usr/local/nvidia/bin:/usr/local/cuda/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/bin, NVARCH=x86\_64, NVIDIA\_REQUIRE\_CUDA=cuda&gt;=11.1 brand=tesla,driver&gt;=418,driver&lt;419 brand=tesla,driver&gt;=440,driver&lt;441 driver&gt;=450, NV\_CUDA\_CUDART\_VERSION=11.1.74-1, NV\_CUDA\_COMPAT\_PACKAGE=cuda-compat-11-1, NV\_ML\_REPO\_ENABLED=1, NV\_ML\_REPO\_URL=<https://developer.download.nvidia.com/compute/machine-learning/repos/ubuntu2004/x86_64>, CUDA\_VERSION=11.1.1, LD\_LIBRARY\_PATH=/usr/local/nvidia/lib:/usr/local/nvidia/lib64, NVIDIA\_VISIBLE\_DEVICES=all, NVIDIA\_DRIVER\_CAPABILITIES=compute,utility, NV\_CUDA\_LIB\_VERSION=11.1.1-1, NV\_NVTX\_VERSION=11.1.74-1, NV\_LIBNPP\_VERSION=11.1.2.301-1, NV\_LIBCUSPARSE\_VERSION=11.3.0.10-1, NV\_LIBCUBLAS\_PACKAGE\_NAME=libcublas-11-1, NV\_LIBCUBLAS\_VERSION=11.3.0.106-1, NV\_LIBCUBLAS\_PACKAGE=libcublas-11-1=11.3.0.106-1, NV\_LIBNCCL\_PACKAGE\_NAME=libnccl2, NV\_LIBNCCL\_PACKAGE\_VERSION=2.8.4-1, NCCL\_VERSION=2.8.4-1, NV\_LIBNCCL\_PACKAGE=libnccl2=2.8.4-1+cuda11.1, NV\_CUDA\_CUDART\_DEV\_VERSION=11.1.74-1, NV\_NVML\_DEV\_VERSION=11.1.74-1, NV\_LIBCUSPARSE\_DEV\_VERSION=11.3.0.10-1, NV\_LIBNPP\_DEV\_VERSION=11.1.2.301-1, NV\_LIBCUBLAS\_DEV\_VERSION=11.3.0.106-1, NV\_LIBCUBLAS\_DEV\_PACKAGE\_NAME=libcublas-dev-11-1, NV\_LIBCUBLAS\_DEV\_PACKAGE=libcublas-dev-11-1=11.3.0.106-1, NV\_LIBNCCL\_DEV\_PACKAGE\_NAME=libnccl-dev, NV\_LIBNCCL\_DEV\_PACKAGE\_VERSION=2.8.4-1, NV\_LIBNCCL\_DEV\_PACKAGE=libnccl-dev=2.8.4-1+cuda11.1, LIBRARY\_PATH=/usr/local/cuda/lib64/stubs, NV\_CUDNN\_VERSION=8.0.5.39, NV\_CUDNN\_PACKAGE=libcudnn8=8.0.5.39-1+cuda11.1, NV\_CUDNN\_PACKAGE\_DEV=libcudnn8-dev=8.0.5.39-1+cuda11.1, NV\_CUDNN\_PACKAGE\_NAME=libcudnn8, R\_VERSION=4.1.1, TERM=xterm, LC\_ALL=en\_US.UTF-8, LANG=en\_US.UTF-8, R\_HOME=/usr/local/lib/R, CRAN=<https://packagemanager.rstudio.com/all/__linux__/focal/latest>, TZ=Etc/UTC, NVBLAS\_CONFIG\_FILE=/etc/nvblas.conf, WORKON\_HOME=/opt/venv, PYTHON\_VENV\_PATH=/opt/venv/reticulate, PYTHON\_CONFIGURE\_OPTS=–enable-shared, RETICULATE\_AUTOCONFIGURE=0 |

</div>

## Installed packages

### apt packages

<div class="kable-table">

| package                    | version                           |
|:---------------------------|:----------------------------------|
| adduser                    | 3.118ubuntu2                      |
| apt                        | 2.0.6                             |
| base-files                 | 11ubuntu5.3                       |
| base-passwd                | 3.5.47                            |
| bash                       | 5.0-6ubuntu1.1                    |
| bash-completion            | 1:2.10-1ubuntu1                   |
| binutils                   | 2.34-6ubuntu1.1                   |
| binutils-common            | 2.34-6ubuntu1.1                   |
| binutils-x86-64-linux-gnu  | 2.34-6ubuntu1.1                   |
| bsdutils                   | 1:2.34-0.1ubuntu9.1               |
| bzip2                      | 1.0.8-2                           |
| ca-certificates            | 20210119\~20.04.1                 |
| ca-certificates-java       | 20190405ubuntu1                   |
| coreutils                  | 8.30-3ubuntu2                     |
| cpp                        | 4:9.3.0-1ubuntu2                  |
| cpp-9                      | 9.3.0-17ubuntu1\~20.04            |
| cuda-compat-11-1           | 455.45.01-1                       |
| cuda-cudart-11-1           | 11.1.74-1                         |
| cuda-cudart-dev-11-1       | 11.1.74-1                         |
| cuda-driver-dev-11-1       | 11.1.74-1                         |
| cuda-libraries-11-1        | 11.1.1-1                          |
| cuda-libraries-dev-11-1    | 11.1.1-1                          |
| cuda-nvml-dev-11-1         | 11.1.74-1                         |
| cuda-nvrtc-11-1            | 11.1.105-1                        |
| cuda-nvrtc-dev-11-1        | 11.1.105-1                        |
| cuda-nvtx-11-1             | 11.1.74-1                         |
| curl                       | 7.68.0-1ubuntu2.6                 |
| dash                       | 0.5.10.2-6                        |
| debconf                    | 1.5.73                            |
| debianutils                | 4.9.1                             |
| diffutils                  | 1:3.7-3                           |
| dirmngr                    | 2.2.19-3ubuntu2.1                 |
| distro-info-data           | 0.43ubuntu1.6                     |
| dpkg                       | 1.19.7ubuntu3                     |
| e2fsprogs                  | 1.45.5-2ubuntu1                   |
| fdisk                      | 2.34-0.1ubuntu9.1                 |
| file                       | 1:5.38-4                          |
| findutils                  | 4.7.0-1ubuntu1                    |
| fontconfig                 | 2.13.1-2ubuntu3                   |
| fontconfig-config          | 2.13.1-2ubuntu3                   |
| fonts-dejavu-core          | 2.37-1                            |
| fonts-lmodern              | 2.004.5-6                         |
| fonts-texgyre              | 20180621-3                        |
| freeglut3                  | 2.8.1-3                           |
| g++                        | 4:9.3.0-1ubuntu2                  |
| g++-9                      | 9.3.0-17ubuntu1\~20.04            |
| gcc                        | 4:9.3.0-1ubuntu2                  |
| gcc-10-base                | 10.3.0-1ubuntu1\~20.04            |
| gcc-9                      | 9.3.0-17ubuntu1\~20.04            |
| gcc-9-base                 | 9.3.0-17ubuntu1\~20.04            |
| gfortran                   | 4:9.3.0-1ubuntu2                  |
| gfortran-9                 | 9.3.0-17ubuntu1\~20.04            |
| git                        | 1:2.25.1-1ubuntu3.1               |
| git-man                    | 1:2.25.1-1ubuntu3.1               |
| gnupg                      | 2.2.19-3ubuntu2.1                 |
| gnupg-l10n                 | 2.2.19-3ubuntu2.1                 |
| gnupg-utils                | 2.2.19-3ubuntu2.1                 |
| gnupg2                     | 2.2.19-3ubuntu2.1                 |
| gpg                        | 2.2.19-3ubuntu2.1                 |
| gpg-agent                  | 2.2.19-3ubuntu2.1                 |
| gpg-wks-client             | 2.2.19-3ubuntu2.1                 |
| gpg-wks-server             | 2.2.19-3ubuntu2.1                 |
| gpgconf                    | 2.2.19-3ubuntu2.1                 |
| gpgsm                      | 2.2.19-3ubuntu2.1                 |
| gpgv                       | 2.2.19-3ubuntu2.1                 |
| grep                       | 3.4-1                             |
| gsfonts                    | 1:8.11+urwcyr1.0.7\~pre44-4.4     |
| gzip                       | 1.10-0ubuntu4                     |
| hostname                   | 3.23                              |
| init-system-helpers        | 1.57                              |
| java-common                | 0.72                              |
| libacl1                    | 2.2.53-6                          |
| libapt-pkg6.0              | 2.0.6                             |
| libasan5                   | 9.3.0-17ubuntu1\~20.04            |
| libasn1-8-heimdal          | 7.7.0+dfsg-1ubuntu1               |
| libassuan0                 | 2.5.3-7ubuntu2                    |
| libatomic1                 | 10.3.0-1ubuntu1\~20.04            |
| libattr1                   | 1:2.4.48-5                        |
| libaudit-common            | 1:2.8.5-2ubuntu6                  |
| libaudit1                  | 1:2.8.5-2ubuntu6                  |
| libbinutils                | 2.34-6ubuntu1.1                   |
| libblas-dev                | 3.9.0-1build1                     |
| libblas3                   | 3.9.0-1build1                     |
| libblkid-dev               | 2.34-0.1ubuntu9.1                 |
| libblkid1                  | 2.34-0.1ubuntu9.1                 |
| libbrotli1                 | 1.0.7-6ubuntu0.1                  |
| libbsd0                    | 0.10.0-1                          |
| libbz2-1.0                 | 1.0.8-2                           |
| libbz2-ocaml               | 0.6.0-10build1                    |
| libc-bin                   | 2.31-0ubuntu9.2                   |
| libc-dev-bin               | 2.31-0ubuntu9.2                   |
| libc6                      | 2.31-0ubuntu9.2                   |
| libc6-dev                  | 2.31-0ubuntu9.2                   |
| libcairo2                  | 1.16.0-4ubuntu1                   |
| libcap-ng0                 | 0.7.9-2.1build1                   |
| libcc1-0                   | 10.3.0-1ubuntu1\~20.04            |
| libcom-err2                | 1.45.5-2ubuntu1                   |
| libcrypt-dev               | 1:4.4.10-10ubuntu4                |
| libcrypt1                  | 1:4.4.10-10ubuntu4                |
| libctf-nobfd0              | 2.34-6ubuntu1.1                   |
| libctf0                    | 2.34-6ubuntu1.1                   |
| libcublas-11-1             | 11.3.0.106-1                      |
| libcublas-dev-11-1         | 11.3.0.106-1                      |
| libcudnn8                  | 8.0.5.39-1+cuda11.1               |
| libcudnn8-dev              | 8.0.5.39-1+cuda11.1               |
| libcufft-11-1              | 10.3.0.105-1                      |
| libcufft-dev-11-1          | 10.3.0.105-1                      |
| libcurand-11-1             | 10.2.2.105-1                      |
| libcurand-dev-11-1         | 10.2.2.105-1                      |
| libcurl3-gnutls            | 7.68.0-1ubuntu2.6                 |
| libcurl4                   | 7.68.0-1ubuntu2.6                 |
| libcusolver-11-1           | 11.0.1.105-1                      |
| libcusolver-dev-11-1       | 11.0.1.105-1                      |
| libcusparse-11-1           | 11.3.0.10-1                       |
| libcusparse-dev-11-1       | 11.3.0.10-1                       |
| libdatrie1                 | 0.2.12-3                          |
| libdb5.3                   | 5.3.28+dfsg1-0.6ubuntu2           |
| libdebconfclient0          | 0.251ubuntu1                      |
| libdrm-amdgpu1             | 2.4.105-3\~20.04.1                |
| libdrm-common              | 2.4.105-3\~20.04.1                |
| libdrm-intel1              | 2.4.105-3\~20.04.1                |
| libdrm-nouveau2            | 2.4.105-3\~20.04.1                |
| libdrm-radeon1             | 2.4.105-3\~20.04.1                |
| libdrm2                    | 2.4.105-3\~20.04.1                |
| libedit2                   | 3.1-20191231-1                    |
| libelf1                    | 0.176-1.1build1                   |
| liberror-perl              | 0.17029-1                         |
| libexpat1                  | 2.2.9-1build1                     |
| libexpat1-dev              | 2.2.9-1build1                     |
| libext2fs2                 | 1.45.5-2ubuntu1                   |
| libfakeroot                | 1.24-1                            |
| libfdisk1                  | 2.34-0.1ubuntu9.1                 |
| libffi7                    | 3.3-4                             |
| libfindlib-ocaml           | 1.8.1-1build3                     |
| libfontconfig1             | 2.13.1-2ubuntu3                   |
| libfreetype6               | 2.10.1-2ubuntu0.1                 |
| libfribidi0                | 1.0.8-2                           |
| libgcc-9-dev               | 9.3.0-17ubuntu1\~20.04            |
| libgcc-s1                  | 10.3.0-1ubuntu1\~20.04            |
| libgcrypt20                | 1.8.5-5ubuntu1                    |
| libgdbm-compat4            | 1.18.1-5                          |
| libgdbm6                   | 1.18.1-5                          |
| libgfortran-9-dev          | 9.3.0-17ubuntu1\~20.04            |
| libgfortran5               | 10.3.0-1ubuntu1\~20.04            |
| libgl1                     | 1.3.2-1\~ubuntu0.20.04.1          |
| libgl1-mesa-dri            | 21.0.3-0ubuntu0.3\~20.04.1        |
| libgl1-mesa-glx            | 21.0.3-0ubuntu0.3\~20.04.1        |
| libglapi-mesa              | 21.0.3-0ubuntu0.3\~20.04.1        |
| libglib2.0-0               | 2.64.6-1\~ubuntu20.04.4           |
| libglib2.0-data            | 2.64.6-1\~ubuntu20.04.4           |
| libglvnd0                  | 1.3.2-1\~ubuntu0.20.04.1          |
| libglx-mesa0               | 21.0.3-0ubuntu0.3\~20.04.1        |
| libglx0                    | 1.3.2-1\~ubuntu0.20.04.1          |
| libgmp10                   | 2:6.2.0+dfsg-4                    |
| libgnutls30                | 3.6.13-2ubuntu1.3                 |
| libgomp1                   | 10.3.0-1ubuntu1\~20.04            |
| libgpg-error0              | 1.37-1                            |
| libgraphite2-3             | 1.3.13-11build1                   |
| libgssapi-krb5-2           | 1.17-6ubuntu4.1                   |
| libgssapi3-heimdal         | 7.7.0+dfsg-1ubuntu1               |
| libharfbuzz0b              | 2.6.4-1ubuntu4                    |
| libhcrypto4-heimdal        | 7.7.0+dfsg-1ubuntu1               |
| libheimbase1-heimdal       | 7.7.0+dfsg-1ubuntu1               |
| libheimntlm0-heimdal       | 7.7.0+dfsg-1ubuntu1               |
| libhogweed5                | 3.5.1+really3.5.1-2ubuntu0.2      |
| libhx509-5-heimdal         | 7.7.0+dfsg-1ubuntu1               |
| libicu-le-hb0              | 1.0.3+git180724-3build2           |
| libicu4j-4.4-java          | 4.4.2.2-3                         |
| libicu4j-java              | 62.1-2                            |
| libicu4j-java-doc          | 62.1-2                            |
| libicu66                   | 66.1-2ubuntu2                     |
| libidn2-0                  | 2.2.0-2                           |
| libisl22                   | 0.22.1-1                          |
| libitm1                    | 10.3.0-1ubuntu1\~20.04            |
| libjbig0                   | 2.1-3.1build1                     |
| libjpeg-turbo-progs        | 2.0.3-0ubuntu1.20.04.1            |
| libjpeg-turbo-test         | 2.0.3-0ubuntu1.20.04.1            |
| libjpeg-turbo8             | 2.0.3-0ubuntu1.20.04.1            |
| libjpeg-turbo8-dbg         | 2.0.3-0ubuntu1.20.04.1            |
| libjpeg-turbo8-dev         | 2.0.3-0ubuntu1.20.04.1            |
| libjpeg8                   | 8c-2ubuntu8                       |
| libk5crypto3               | 1.17-6ubuntu4.1                   |
| libkeyutils1               | 1.6-6ubuntu1                      |
| libkrb5-26-heimdal         | 7.7.0+dfsg-1ubuntu1               |
| libkrb5-3                  | 1.17-6ubuntu4.1                   |
| libkrb5support0            | 1.17-6ubuntu4.1                   |
| libksba8                   | 1.3.5-2                           |
| libldap-2.4-2              | 2.4.49+dfsg-2ubuntu1.8            |
| libldap-common             | 2.4.49+dfsg-2ubuntu1.8            |
| libllvm12                  | 1:12.0.0-3ubuntu1\~20.04.3        |
| liblsan0                   | 10.3.0-1ubuntu1\~20.04            |
| liblz4-1                   | 1.9.2-2ubuntu0.20.04.1            |
| liblzma-doc                | 5.2.4-1ubuntu1                    |
| liblzma5                   | 5.2.4-1ubuntu1                    |
| libmagic-mgc               | 1:5.38-4                          |
| libmagic1                  | 1:5.38-4                          |
| libmount1                  | 2.34-0.1ubuntu9.1                 |
| libmpc3                    | 1.1.0-1                           |
| libmpdec2                  | 2.4.2-3                           |
| libmpfr6                   | 4.0.2-1                           |
| libnccl-dev                | 2.8.4-1+cuda11.1                  |
| libnccl2                   | 2.8.4-1+cuda11.1                  |
| libncurses6                | 6.2-0ubuntu2                      |
| libncursesw5               | 6.2-0ubuntu2                      |
| libncursesw6               | 6.2-0ubuntu2                      |
| libnettle7                 | 3.5.1+really3.5.1-2ubuntu0.2      |
| libnghttp2-14              | 1.40.0-1build1                    |
| libnpp-11-1                | 11.1.2.301-1                      |
| libnpp-dev-11-1            | 11.1.2.301-1                      |
| libnpth0                   | 1.6-1                             |
| libnvjpeg-11-1             | 11.3.0.105-1                      |
| libnvjpeg-dev-11-1         | 11.3.0.105-1                      |
| libopenblas-dev            | 0.3.8+ds-1ubuntu0.20.04.1         |
| libopenblas-pthread-dev    | 0.3.8+ds-1ubuntu0.20.04.1         |
| libopenblas0               | 0.3.8+ds-1ubuntu0.20.04.1         |
| libopenblas0-pthread       | 0.3.8+ds-1ubuntu0.20.04.1         |
| libp11-kit0                | 0.23.20-1ubuntu0.1                |
| libpam-modules             | 1.3.1-5ubuntu4.2                  |
| libpam-modules-bin         | 1.3.1-5ubuntu4.2                  |
| libpam-runtime             | 1.3.1-5ubuntu4.2                  |
| libpam0g                   | 1.3.1-5ubuntu4.2                  |
| libpango-1.0-0             | 1.44.7-2ubuntu4                   |
| libpangocairo-1.0-0        | 1.44.7-2ubuntu4                   |
| libpangoft2-1.0-0          | 1.44.7-2ubuntu4                   |
| libpaper1                  | 1.1.28                            |
| libpciaccess0              | 0.16-0ubuntu1                     |
| libpcre2-16-0              | 10.34-7                           |
| libpcre2-32-0              | 10.34-7                           |
| libpcre2-8-0               | 10.34-7                           |
| libpcre2-posix2            | 10.34-7                           |
| libpcre3                   | 2:8.39-12build1                   |
| libperl5.30                | 5.30.0-9ubuntu0.2                 |
| libpixman-1-0              | 0.38.4-0ubuntu1                   |
| libpng-dev                 | 1.6.37-2                          |
| libpng16-16                | 1.6.37-2                          |
| libprocps8                 | 2:3.3.16-1ubuntu2.2               |
| libpsl5                    | 0.21.0-1ubuntu1                   |
| libpython3-dev             | 3.8.2-0ubuntu2                    |
| libpython3-stdlib          | 3.8.2-0ubuntu2                    |
| libpython3.8               | 3.8.10-0ubuntu1\~20.04            |
| libpython3.8-dev           | 3.8.10-0ubuntu1\~20.04            |
| libpython3.8-minimal       | 3.8.10-0ubuntu1\~20.04            |
| libpython3.8-stdlib        | 3.8.10-0ubuntu1\~20.04            |
| libquadmath0               | 10.3.0-1ubuntu1\~20.04            |
| libreadline8               | 8.0-4                             |
| libroken18-heimdal         | 7.7.0+dfsg-1ubuntu1               |
| librtmp1                   | 2.4+20151223.gitfa8646d.1-2build1 |
| libsasl2-2                 | 2.1.27+dfsg-2                     |
| libsasl2-modules-db        | 2.1.27+dfsg-2                     |
| libseccomp2                | 2.5.1-1ubuntu1\~20.04.1           |
| libselinux1                | 3.0-1build2                       |
| libsemanage-common         | 3.0-1build2                       |
| libsemanage1               | 3.0-1build2                       |
| libsensors-config          | 1:3.6.0-2ubuntu1                  |
| libsensors5                | 1:3.6.0-2ubuntu1                  |
| libsepol1                  | 3.0-1                             |
| libsmartcols1              | 2.34-0.1ubuntu9.1                 |
| libsqlite3-0               | 3.31.1-4ubuntu0.2                 |
| libss2                     | 1.45.5-2ubuntu1                   |
| libssh-4                   | 0.9.3-2ubuntu2.2                  |
| libssl1.1                  | 1.1.1f-1ubuntu2.4                 |
| libstdc++-9-dev            | 9.3.0-17ubuntu1\~20.04            |
| libstdc++6                 | 10.3.0-1ubuntu1\~20.04            |
| libsystemd0                | 245.4-4ubuntu3.11                 |
| libtasn1-6                 | 4.16.0-2                          |
| libthai-data               | 0.1.28-3                          |
| libthai0                   | 0.1.28-3                          |
| libtiff-doc                | 4.1.0+git191117-2ubuntu0.20.04.1  |
| libtiff-opengl             | 4.1.0+git191117-2ubuntu0.20.04.1  |
| libtiff-tools              | 4.1.0+git191117-2ubuntu0.20.04.1  |
| libtiff5                   | 4.1.0+git191117-2ubuntu0.20.04.1  |
| libtiffxx5                 | 4.1.0+git191117-2ubuntu0.20.04.1  |
| libtinfo5                  | 6.2-0ubuntu2                      |
| libtinfo6                  | 6.2-0ubuntu2                      |
| libtsan0                   | 10.3.0-1ubuntu1\~20.04            |
| libturbojpeg               | 2.0.3-0ubuntu1.20.04.1            |
| libubsan1                  | 10.3.0-1ubuntu1\~20.04            |
| libudev1                   | 245.4-4ubuntu3.11                 |
| libunistring2              | 0.9.10-2                          |
| libuuid1                   | 2.34-0.1ubuntu9.1                 |
| libvulkan1                 | 1.2.131.2-1                       |
| libwebp6                   | 0.6.1-2ubuntu0.20.04.1            |
| libwind0-heimdal           | 7.7.0+dfsg-1ubuntu1               |
| libx11-6                   | 2:1.6.9-2ubuntu1.2                |
| libx11-data                | 2:1.6.9-2ubuntu1.2                |
| libx11-xcb1                | 2:1.6.9-2ubuntu1.2                |
| libxau6                    | 1:1.0.9-0ubuntu1                  |
| libxaw7                    | 2:1.0.13-1                        |
| libxcb-dri2-0              | 1.14-2                            |
| libxcb-dri3-0              | 1.14-2                            |
| libxcb-glx0                | 1.14-2                            |
| libxcb-present0            | 1.14-2                            |
| libxcb-render0             | 1.14-2                            |
| libxcb-shm0                | 1.14-2                            |
| libxcb-sync1               | 1.14-2                            |
| libxcb-xfixes0             | 1.14-2                            |
| libxcb1                    | 1.14-2                            |
| libxdmcp6                  | 1:1.1.3-0ubuntu1                  |
| libxext6                   | 2:1.3.4-0ubuntu1                  |
| libxfixes3                 | 1:5.0.3-2                         |
| libxi6                     | 2:1.7.10-0ubuntu1                 |
| libxrender1                | 1:0.9.10-1                        |
| libxshmfence1              | 1.3-1                             |
| libxxf86vm1                | 1:1.1.4-1build1                   |
| libzstd1                   | 1.4.4+dfsg-3ubuntu0.1             |
| linux-libc-dev             | 5.4.0-80.90                       |
| locales                    | 2.31-0ubuntu9.2                   |
| login                      | 1:4.8.1-1ubuntu5.20.04            |
| logsave                    | 1.45.5-2ubuntu1                   |
| lsb-base                   | 11.1.0ubuntu2                     |
| lsb-release                | 11.1.0ubuntu2                     |
| make                       | 4.2.1-1.2                         |
| mawk                       | 1.3.4.20200120-2                  |
| mime-support               | 3.64ubuntu1                       |
| mount                      | 2.34-0.1ubuntu9.1                 |
| ncurses-base               | 6.2-0ubuntu2                      |
| ncurses-bin                | 6.2-0ubuntu2                      |
| netbase                    | 6.1                               |
| ocaml-base-nox             | 4.08.1-8                          |
| ocaml-nox                  | 4.08.1-8                          |
| openjdk-11-jre-headless    | 11.0.11+9-0ubuntu2\~20.04         |
| openssl                    | 1.1.1f-1ubuntu2.4                 |
| passwd                     | 1:4.8.1-1ubuntu5.20.04            |
| perl                       | 5.30.0-9ubuntu0.2                 |
| perl-base                  | 5.30.0-9ubuntu0.2                 |
| perl-modules-5.30          | 5.30.0-9ubuntu0.2                 |
| pinentry-curses            | 1.1.0-3build1                     |
| preview-latex-style        | 11.91-2ubuntu2                    |
| procps                     | 2:3.3.16-1ubuntu2.2               |
| python-pip-whl             | 20.0.2-5ubuntu1.6                 |
| python3                    | 3.8.2-0ubuntu2                    |
| python3-appdirs            | 1.4.3-2.1                         |
| python3-dev                | 3.8.2-0ubuntu2                    |
| python3-distlib            | 0.3.0-1                           |
| python3-distutils          | 3.8.10-0ubuntu1\~20.04            |
| python3-filelock           | 3.0.12-2                          |
| python3-importlib-metadata | 1.5.0-1                           |
| python3-lib2to3            | 3.8.10-0ubuntu1\~20.04            |
| python3-minimal            | 3.8.2-0ubuntu2                    |
| python3-more-itertools     | 4.2.0-1build1                     |
| python3-pip                | 20.0.2-5ubuntu1.6                 |
| python3-pkg-resources      | 45.2.0-1                          |
| python3-setuptools         | 45.2.0-1                          |
| python3-six                | 1.14.0-2                          |
| python3-venv               | 3.8.2-0ubuntu2                    |
| python3-virtualenv         | 20.0.17-1ubuntu0.4                |
| python3-wheel              | 0.34.2-1                          |
| python3-zipp               | 1.0.0-1                           |
| python3.8                  | 3.8.10-0ubuntu1\~20.04            |
| python3.8-dev              | 3.8.10-0ubuntu1\~20.04            |
| python3.8-minimal          | 3.8.10-0ubuntu1\~20.04            |
| python3.8-venv             | 3.8.10-0ubuntu1\~20.04            |
| readline-common            | 8.0-4                             |
| sed                        | 4.7-1                             |
| sensible-utils             | 0.0.12+nmu1                       |
| swig                       | 4.0.1-5build1                     |
| swig4.0                    | 4.0.1-5build1                     |
| sysvinit-utils             | 2.96-2.1ubuntu1                   |
| tar                        | 1.30+dfsg-7ubuntu0.20.04.1        |
| tcl8.6                     | 8.6.10+dfsg-1                     |
| tex-common                 | 6.13                              |
| tk8.6                      | 8.6.10-1                          |
| tzdata                     | 2021a-0ubuntu0.20.04              |
| ubuntu-keyring             | 2020.02.11.4                      |
| ucf                        | 3.0038+nmu1                       |
| unzip                      | 6.0-25ubuntu1                     |
| util-linux                 | 2.34-0.1ubuntu9.1                 |
| x11-common                 | 1:7.7+19ubuntu14                  |
| xfonts-utils               | 1:7.7+6                           |
| xz-utils                   | 5.2.4-1ubuntu1                    |
| zip                        | 3.0-11build1                      |
| zlib1g                     | 1:1.2.11.dfsg-2ubuntu1.2          |
| zlib1g-dev                 | 1:1.2.11.dfsg-2ubuntu1.2          |

</div>

### R packages

<div class="kable-table">

| package    | version |
|:-----------|:--------|
| docopt     | 0.7.1   |
| jsonlite   | 1.7.2   |
| littler    | 0.3.13  |
| png        | 0.1-7   |
| rappdirs   | 0.3.3   |
| Rcpp       | 1.0.7   |
| reticulate | 1.20    |
| withr      | 2.4.2   |
| base       | 4.1.1   |
| boot       | 1.3-28  |
| class      | 7.3-19  |
| cluster    | 2.1.2   |
| codetools  | 0.2-18  |
| compiler   | 4.1.1   |
| datasets   | 4.1.1   |
| foreign    | 0.8-81  |
| graphics   | 4.1.1   |
| grDevices  | 4.1.1   |
| grid       | 4.1.1   |
| KernSmooth | 2.23-20 |
| lattice    | 0.20-44 |
| MASS       | 7.3-54  |
| Matrix     | 1.3-4   |
| methods    | 4.1.1   |
| mgcv       | 1.8-36  |
| nlme       | 3.1-152 |
| nnet       | 7.3-16  |
| parallel   | 4.1.1   |
| rpart      | 4.1-15  |
| spatial    | 7.3-14  |
| splines    | 4.1.1   |
| stats      | 4.1.1   |
| stats4     | 4.1.1   |
| survival   | 3.2-11  |
| tcltk      | 4.1.1   |
| tools      | 4.1.1   |
| utils      | 4.1.1   |

</div>

### Python3 pip packages

<div class="kable-table">

| package                           | version   |
|:----------------------------------|:----------|
| backports.entry-points-selectable | 1.1.0     |
| certifi                           | 2021.5.30 |
| distlib                           | 0.3.2     |
| filelock                          | 3.0.12    |
| pip                               | 21.2.4    |
| pipenv                            | 2021.5.29 |
| pkg\_resources                    | 0.0.0     |
| platformdirs                      | 2.3.0     |
| setuptools                        | 57.4.0    |
| six                               | 1.16.0    |
| virtualenv                        | 20.7.2    |
| virtualenv-clone                  | 0.5.6     |

</div>
