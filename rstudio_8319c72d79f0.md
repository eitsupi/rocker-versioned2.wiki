8319c72d79f0
================
2024-04-06 11:06:00 UTC

- [Image info](#image-info)
  - [Platforms](#platforms)
- [Installed packages](#installed-packages)
  - [apt packages](#apt-packages)
  - [R packages](#r-packages)

*This report was generated from
[`2ef60b7`](https://github.com/rocker-org/rocker-versioned2/tree/2ef60b79993496e79356d403cd43955bbbd74804),
and based on the amd64 architecture image.*

## Image info

| name          | value                                                                                                                                                                                                                                                                                                                   |
|:--------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ImageID       | `sha256:8319c72d79f04d1616d405595d149581883246a368e136597f8a34bb3fb9cbb7`                                                                                                                                                                                                                                               |
| RepoTags      | `rocker/rstudio:4`, `rocker/rstudio:4.3`, `rocker/rstudio:4.3.3`, `rocker/rstudio:latest`, `ghcr.io/rocker-org/rstudio:4`, `ghcr.io/rocker-org/rstudio:4.3`, `ghcr.io/rocker-org/rstudio:4.3.3`, `ghcr.io/rocker-org/rstudio:latest`                                                                                    |
| RepoDigests   | `rocker/rstudio@sha256:f31d918529c84a6448feef54f1bcfa55f9ac3b78ed47ea8db55e4745b9e0c5b6`, `ghcr.io/rocker-org/rstudio@sha256:f31d918529c84a6448feef54f1bcfa55f9ac3b78ed47ea8db55e4745b9e0c5b6`                                                                                                                          |
| ImageSource   | <https://github.com/rocker-org/rocker-versioned2>                                                                                                                                                                                                                                                                       |
| ImageRevision | cfe88aa25654edf9cbf620b478e9357887525f7a                                                                                                                                                                                                                                                                                |
| BaseImage     | `docker.io/rocker/r-ver:4.3.3`                                                                                                                                                                                                                                                                                          |
| CreatedTime   | 2024-03-29T18:12:17.681232918Z                                                                                                                                                                                                                                                                                          |
| Size          | 2,058MB                                                                                                                                                                                                                                                                                                                 |
| Env           | PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin, R_VERSION=4.3.3, R_HOME=/usr/local/lib/R, TZ=Etc/UTC, CRAN=<https://p3m.dev/cran/__linux__/jammy/latest>, LANG=en_US.UTF-8, S6_VERSION=v2.1.0.2, RSTUDIO_VERSION=2023.12.0+369, DEFAULT_USER=rstudio, PANDOC_VERSION=default, QUARTO_VERSION=default |
| ExposedPorts  | 8787/tcp                                                                                                                                                                                                                                                                                                                |
| Entrypoint    |                                                                                                                                                                                                                                                                                                                         |
| Cmd           | \["/init"\]                                                                                                                                                                                                                                                                                                             |

You can install this image with a command with a RepoDigests, like the
following:

``` shell
docker pull rocker/rstudio@sha256:f31d918529c84a6448feef54f1bcfa55f9ac3b78ed47ea8db55e4745b9e0c5b6
```

### Platforms

The digests for each platform are as follows.

| platform    | RepoDigests                                                                                          |
|:------------|:-----------------------------------------------------------------------------------------------------|
| linux/amd64 | `docker.io/rocker/rstudio@sha256:a2c1143729b88f64f5e5f9779c35ab5e7dee543bb212c7b1d2a588aefe104a23`   |
| linux/arm64 | `docker.io/rocker/rstudio@sha256:df7a26543b541ec68683fb53f2dc9e0aa05260b5840051b0609c1fda68253882`   |
| linux/amd64 | `ghcr.io/rocker-org/rstudio@sha256:a2c1143729b88f64f5e5f9779c35ab5e7dee543bb212c7b1d2a588aefe104a23` |
| linux/arm64 | `ghcr.io/rocker-org/rstudio@sha256:df7a26543b541ec68683fb53f2dc9e0aa05260b5840051b0609c1fda68253882` |

## Installed packages

### apt packages

| package                   | version                                 |
|:--------------------------|:----------------------------------------|
| adduser                   | 3.118ubuntu5                            |
| apt                       | 2.4.11                                  |
| base-files                | 12ubuntu4.6                             |
| base-passwd               | 3.5.52build1                            |
| bash                      | 5.1-6ubuntu1                            |
| bash-completion           | 1:2.11-5ubuntu1                         |
| binutils                  | 2.38-4ubuntu2.6                         |
| binutils-common           | 2.38-4ubuntu2.6                         |
| binutils-x86-64-linux-gnu | 2.38-4ubuntu2.6                         |
| bsdutils                  | 1:2.37.2-4ubuntu3                       |
| ca-certificates           | 20230311ubuntu0.22.04.1                 |
| coreutils                 | 8.32-4.1ubuntu1.1                       |
| cpp                       | 4:11.2.0-1ubuntu1                       |
| cpp-11                    | 11.4.0-1ubuntu1~22.04                   |
| dash                      | 0.5.11+git20210903+057cd650a4ed-3build1 |
| debconf                   | 1.5.79ubuntu1                           |
| debianutils               | 5.5-1ubuntu2                            |
| diffutils                 | 1:3.8-0ubuntu2                          |
| distro-info-data          | 0.52ubuntu0.6                           |
| dpkg                      | 1.21.1ubuntu2.2                         |
| e2fsprogs                 | 1.46.5-2ubuntu1.1                       |
| file                      | 1:5.41-3ubuntu0.1                       |
| findutils                 | 4.8.0-1ubuntu3                          |
| fontconfig                | 2.13.1-4.2ubuntu5                       |
| fontconfig-config         | 2.13.1-4.2ubuntu5                       |
| fonts-texgyre             | 20180621-3.1                            |
| freeglut3                 | 2.8.1-6                                 |
| g++                       | 4:11.2.0-1ubuntu1                       |
| g++-11                    | 11.4.0-1ubuntu1~22.04                   |
| gcc                       | 4:11.2.0-1ubuntu1                       |
| gcc-11                    | 11.4.0-1ubuntu1~22.04                   |
| gcc-11-base               | 11.4.0-1ubuntu1~22.04                   |
| gcc-12-base               | 12.3.0-1ubuntu1~22.04                   |
| gfortran                  | 4:11.2.0-1ubuntu1                       |
| gfortran-11               | 11.4.0-1ubuntu1~22.04                   |
| git                       | 1:2.34.1-1ubuntu1.10                    |
| git-man                   | 1:2.34.1-1ubuntu1.10                    |
| gpgv                      | 2.2.27-3ubuntu2.1                       |
| grep                      | 3.7-1build1                             |
| gsfonts                   | 1:8.11+urwcyr1.0.7~pre44-4.5            |
| gzip                      | 1.10-4ubuntu4.1                         |
| hostname                  | 3.23ubuntu2                             |
| init-system-helpers       | 1.62                                    |
| lib32gcc-s1               | 12.3.0-1ubuntu1~22.04                   |
| lib32stdc++6              | 12.3.0-1ubuntu1~22.04                   |
| libacl1                   | 2.3.1-1                                 |
| libapparmor1              | 3.0.4-2ubuntu2.3                        |
| libapt-pkg6.0             | 2.4.11                                  |
| libasan6                  | 11.4.0-1ubuntu1~22.04                   |
| libatomic1                | 12.3.0-1ubuntu1~22.04                   |
| libattr1                  | 1:2.5.1-1build1                         |
| libaudit-common           | 1:3.0.7-1build1                         |
| libaudit1                 | 1:3.0.7-1build1                         |
| libbinutils               | 2.38-4ubuntu2.6                         |
| libblas-dev               | 3.10.0-2ubuntu1                         |
| libblas3                  | 3.10.0-2ubuntu1                         |
| libblkid1                 | 2.37.2-4ubuntu3.3                       |
| libbrotli1                | 1.0.9-2build6                           |
| libbsd0                   | 0.11.5-1                                |
| libbz2-1.0                | 1.0.8-5build1                           |
| libbz2-ocaml              | 0.7.0-1build1                           |
| libc-bin                  | 2.35-0ubuntu3.6                         |
| libc-dev-bin              | 2.35-0ubuntu3.6                         |
| libc6                     | 2.35-0ubuntu3.6                         |
| libc6-dev                 | 2.35-0ubuntu3.6                         |
| libc6-i386                | 2.35-0ubuntu3.6                         |
| libcairo2                 | 1.16.0-5ubuntu2                         |
| libcap-ng0                | 0.7.9-2.2build3                         |
| libcap2                   | 1:2.44-1ubuntu0.22.04.1                 |
| libcc1-0                  | 12.3.0-1ubuntu1~22.04                   |
| libclang-14-dev           | 1:14.0.0-1ubuntu1.1                     |
| libclang-common-14-dev    | 1:14.0.0-1ubuntu1.1                     |
| libclang-dev              | 1:14.0-55~exp2                          |
| libclang1-14              | 1:14.0.0-1ubuntu1.1                     |
| libcom-err2               | 1.46.5-2ubuntu1.1                       |
| libcrypt-dev              | 1:4.4.27-1                              |
| libcrypt1                 | 1:4.4.27-1                              |
| libctf-nobfd0             | 2.38-4ubuntu2.6                         |
| libctf0                   | 2.38-4ubuntu2.6                         |
| libcurl3-gnutls           | 7.81.0-1ubuntu1.16                      |
| libcurl4                  | 7.81.0-1ubuntu1.16                      |
| libcurl4-openssl-dev      | 7.81.0-1ubuntu1.16                      |
| libdatrie1                | 0.2.13-2                                |
| libdb5.3                  | 5.3.28+dfsg1-0.8ubuntu3                 |
| libdebconfclient0         | 0.261ubuntu1                            |
| libdeflate0               | 1.10-2                                  |
| libdrm-amdgpu1            | 2.4.113-2~ubuntu0.22.04.1               |
| libdrm-common             | 2.4.113-2~ubuntu0.22.04.1               |
| libdrm-intel1             | 2.4.113-2~ubuntu0.22.04.1               |
| libdrm-nouveau2           | 2.4.113-2~ubuntu0.22.04.1               |
| libdrm-radeon1            | 2.4.113-2~ubuntu0.22.04.1               |
| libdrm2                   | 2.4.113-2~ubuntu0.22.04.1               |
| libedit2                  | 3.1-20210910-1build1                    |
| libelf1                   | 0.186-1build1                           |
| liberror-perl             | 0.17029-1                               |
| libexpat1                 | 2.4.7-1ubuntu0.3                        |
| libext2fs2                | 1.46.5-2ubuntu1.1                       |
| libffi8                   | 3.4.2-4                                 |
| libfontconfig1            | 2.13.1-4.2ubuntu5                       |
| libfreetype6              | 2.11.1+dfsg-1ubuntu0.2                  |
| libfribidi0               | 1.0.8-2ubuntu3.1                        |
| libgc1                    | 1:8.0.6-1.1build1                       |
| libgcc-11-dev             | 11.4.0-1ubuntu1~22.04                   |
| libgcc-s1                 | 12.3.0-1ubuntu1~22.04                   |
| libgcrypt20               | 1.9.4-3ubuntu3                          |
| libgdbm-compat4           | 1.23-1                                  |
| libgdbm6                  | 1.23-1                                  |
| libgfortran-11-dev        | 11.4.0-1ubuntu1~22.04                   |
| libgfortran5              | 12.3.0-1ubuntu1~22.04                   |
| libgl1                    | 1.4.0-1                                 |
| libgl1-mesa-dri           | 23.2.1-1ubuntu3.1~22.04.2               |
| libglapi-mesa             | 23.2.1-1ubuntu3.1~22.04.2               |
| libglib2.0-0              | 2.72.4-0ubuntu2.2                       |
| libglib2.0-data           | 2.72.4-0ubuntu2.2                       |
| libglvnd0                 | 1.4.0-1                                 |
| libglx-mesa0              | 23.2.1-1ubuntu3.1~22.04.2               |
| libglx0                   | 1.4.0-1                                 |
| libgmp10                  | 2:6.2.1+dfsg-3ubuntu1                   |
| libgnutls30               | 3.7.3-4ubuntu1.4                        |
| libgomp1                  | 12.3.0-1ubuntu1~22.04                   |
| libgpg-error0             | 1.43-3                                  |
| libgraphite2-3            | 1.3.14-1build2                          |
| libgssapi-krb5-2          | 1.19.2-2ubuntu0.3                       |
| libharfbuzz0b             | 2.7.4-1ubuntu3.1                        |
| libhogweed6               | 3.7.3-1build2                           |
| libice6                   | 2:1.0.10-1build2                        |
| libicu70                  | 70.1-2                                  |
| libidn2-0                 | 2.3.2-2build1                           |
| libisl23                  | 0.24-2build1                            |
| libitm1                   | 12.3.0-1ubuntu1~22.04                   |
| libjbig0                  | 2.1-3.1ubuntu0.22.04.1                  |
| libjpeg-turbo-progs       | 2.1.2-0ubuntu1                          |
| libjpeg-turbo-test        | 2.1.2-0ubuntu1                          |
| libjpeg-turbo8            | 2.1.2-0ubuntu1                          |
| libjpeg-turbo8-dbg        | 2.1.2-0ubuntu1                          |
| libjpeg-turbo8-dev        | 2.1.2-0ubuntu1                          |
| libjpeg8                  | 8c-2ubuntu10                            |
| libk5crypto3              | 1.19.2-2ubuntu0.3                       |
| libkeyutils1              | 1.6.1-2ubuntu3                          |
| libkrb5-3                 | 1.19.2-2ubuntu0.3                       |
| libkrb5support0           | 1.19.2-2ubuntu0.3                       |
| liblapack-dev             | 3.10.0-2ubuntu1                         |
| liblapack3                | 3.10.0-2ubuntu1                         |
| libldap-2.5-0             | 2.5.17+dfsg-0ubuntu0.22.04.1            |
| libllvm14                 | 1:14.0.0-1ubuntu1.1                     |
| libllvm15                 | 1:15.0.7-0ubuntu0.22.04.3               |
| liblsan0                  | 12.3.0-1ubuntu1~22.04                   |
| liblz4-1                  | 1.9.3-2build2                           |
| liblzma-doc               | 5.2.5-2ubuntu1                          |
| liblzma5                  | 5.2.5-2ubuntu1                          |
| libmagic-mgc              | 1:5.41-3ubuntu0.1                       |
| libmagic1                 | 1:5.41-3ubuntu0.1                       |
| libmd0                    | 1.0.4-1build1                           |
| libmount1                 | 2.37.2-4ubuntu3.3                       |
| libmpc3                   | 1.2.1-2build1                           |
| libmpdec3                 | 2.5.1-2build2                           |
| libmpfr6                  | 4.1.0-3build3                           |
| libncurses6               | 6.3-2ubuntu0.1                          |
| libncursesw6              | 6.3-2ubuntu0.1                          |
| libnettle8                | 3.7.3-1build2                           |
| libnghttp2-14             | 1.43.0-1ubuntu0.1                       |
| libnsl-dev                | 1.3.0-2build2                           |
| libnsl2                   | 1.3.0-2build2                           |
| libobjc-11-dev            | 11.4.0-1ubuntu1~22.04                   |
| libobjc4                  | 12.3.0-1ubuntu1~22.04                   |
| libopenblas-dev           | 0.3.20+ds-1                             |
| libopenblas-pthread-dev   | 0.3.20+ds-1                             |
| libopenblas0              | 0.3.20+ds-1                             |
| libopenblas0-pthread      | 0.3.20+ds-1                             |
| libp11-kit0               | 0.24.0-6build1                          |
| libpam-modules            | 1.4.0-11ubuntu2.4                       |
| libpam-modules-bin        | 1.4.0-11ubuntu2.4                       |
| libpam-runtime            | 1.4.0-11ubuntu2.4                       |
| libpam0g                  | 1.4.0-11ubuntu2.4                       |
| libpango-1.0-0            | 1.50.6+ds-2ubuntu1                      |
| libpangocairo-1.0-0       | 1.50.6+ds-2ubuntu1                      |
| libpangoft2-1.0-0         | 1.50.6+ds-2ubuntu1                      |
| libpciaccess0             | 0.16-3                                  |
| libpcre2-16-0             | 10.39-3ubuntu0.1                        |
| libpcre2-32-0             | 10.39-3ubuntu0.1                        |
| libpcre2-8-0              | 10.39-3ubuntu0.1                        |
| libpcre2-posix3           | 10.39-3ubuntu0.1                        |
| libpcre3                  | 2:8.39-13ubuntu0.22.04.1                |
| libperl5.34               | 5.34.0-3ubuntu1.3                       |
| libpixman-1-0             | 0.40.0-1ubuntu0.22.04.1                 |
| libpng16-16               | 1.6.37-3build5                          |
| libpq5                    | 14.11-0ubuntu0.22.04.1                  |
| libprocps8                | 2:3.3.17-6ubuntu2.1                     |
| libpsl5                   | 0.21.0-1.2build2                        |
| libpython2-stdlib         | 2.7.18-3                                |
| libpython2.7-minimal      | 2.7.18-13ubuntu1.2                      |
| libpython2.7-stdlib       | 2.7.18-13ubuntu1.2                      |
| libpython3-stdlib         | 3.10.6-1~22.04                          |
| libpython3.10-minimal     | 3.10.12-1~22.04.3                       |
| libpython3.10-stdlib      | 3.10.12-1~22.04.3                       |
| libquadmath0              | 12.3.0-1ubuntu1~22.04                   |
| libreadline8              | 8.1.2-1                                 |
| librtmp1                  | 2.4+20151223.gitfa8646d.1-2build4       |
| libsasl2-2                | 2.1.27+dfsg2-3ubuntu1.2                 |
| libsasl2-modules-db       | 2.1.27+dfsg2-3ubuntu1.2                 |
| libseccomp2               | 2.5.3-2ubuntu2                          |
| libselinux1               | 3.3-1build2                             |
| libsemanage-common        | 3.3-1build2                             |
| libsemanage2              | 3.3-1build2                             |
| libsensors-config         | 1:3.6.0-7ubuntu1                        |
| libsensors5               | 1:3.6.0-7ubuntu1                        |
| libsepol2                 | 3.3-1build1                             |
| libsm6                    | 2:1.2.3-1build2                         |
| libsmartcols1             | 2.37.2-4ubuntu3                         |
| libsqlite3-0              | 3.37.2-2ubuntu0.3                       |
| libss2                    | 1.46.5-2ubuntu1.1                       |
| libssh-4                  | 0.9.6-2ubuntu0.22.04.3                  |
| libssl-dev                | 3.0.2-0ubuntu1.15                       |
| libssl3                   | 3.0.2-0ubuntu1.15                       |
| libstdc++-11-dev          | 11.4.0-1ubuntu1~22.04                   |
| libstdc++6                | 12.3.0-1ubuntu1~22.04                   |
| libsystemd0               | 249.11-0ubuntu3.12                      |
| libtasn1-6                | 4.18.0-4build1                          |
| libthai-data              | 0.1.29-1build1                          |
| libthai0                  | 0.1.29-1build1                          |
| libtiff-doc               | 4.3.0-6ubuntu0.8                        |
| libtiff-opengl            | 4.3.0-6ubuntu0.8                        |
| libtiff-tools             | 4.3.0-6ubuntu0.8                        |
| libtiff5                  | 4.3.0-6ubuntu0.8                        |
| libtiffxx5                | 4.3.0-6ubuntu0.8                        |
| libtinfo6                 | 6.3-2ubuntu0.1                          |
| libtirpc-common           | 1.3.2-2ubuntu0.1                        |
| libtirpc-dev              | 1.3.2-2ubuntu0.1                        |
| libtirpc3                 | 1.3.2-2ubuntu0.1                        |
| libtsan0                  | 11.4.0-1ubuntu1~22.04                   |
| libturbojpeg              | 2.1.2-0ubuntu1                          |
| libubsan1                 | 12.3.0-1ubuntu1~22.04                   |
| libudev1                  | 249.11-0ubuntu3.12                      |
| libunistring2             | 1.0-1                                   |
| libuuid1                  | 2.37.2-4ubuntu3.3                       |
| libwebp7                  | 1.2.2-2ubuntu0.22.04.2                  |
| libx11-6                  | 2:1.7.5-1ubuntu0.3                      |
| libx11-data               | 2:1.7.5-1ubuntu0.3                      |
| libx11-xcb1               | 2:1.7.5-1ubuntu0.3                      |
| libxau6                   | 1:1.0.9-1build5                         |
| libxcb-dri2-0             | 1.14-3ubuntu3                           |
| libxcb-dri3-0             | 1.14-3ubuntu3                           |
| libxcb-glx0               | 1.14-3ubuntu3                           |
| libxcb-present0           | 1.14-3ubuntu3                           |
| libxcb-randr0             | 1.14-3ubuntu3                           |
| libxcb-render0            | 1.14-3ubuntu3                           |
| libxcb-shm0               | 1.14-3ubuntu3                           |
| libxcb-sync1              | 1.14-3ubuntu3                           |
| libxcb-xfixes0            | 1.14-3ubuntu3                           |
| libxcb1                   | 1.14-3ubuntu3                           |
| libxdmcp6                 | 1:1.1.3-0ubuntu5                        |
| libxext6                  | 2:1.3.4-1build1                         |
| libxfixes3                | 1:6.0.0-1                               |
| libxi6                    | 2:1.8-1build1                           |
| libxml2                   | 2.9.13+dfsg-1ubuntu0.4                  |
| libxrender1               | 1:0.9.10-1build4                        |
| libxshmfence1             | 1.3-1build4                             |
| libxt6                    | 1:1.2.1-1                               |
| libxxf86vm1               | 1:1.1.4-1build3                         |
| libxxhash0                | 0.8.1-1                                 |
| libzstd1                  | 1.4.8+dfsg-3build1                      |
| linux-libc-dev            | 5.15.0-101.111                          |
| locales                   | 2.35-0ubuntu3.6                         |
| login                     | 1:4.8.1-2ubuntu2.2                      |
| logsave                   | 1.46.5-2ubuntu1.1                       |
| lsb-base                  | 11.1.0ubuntu4                           |
| lsb-release               | 11.1.0ubuntu4                           |
| make                      | 4.3-4.1build1                           |
| mawk                      | 1.3.4.20200120-3                        |
| media-types               | 7.0.0                                   |
| mount                     | 2.37.2-4ubuntu3                         |
| ncurses-base              | 6.3-2ubuntu0.1                          |
| ncurses-bin               | 6.3-2ubuntu0.1                          |
| ocaml-base                | 4.13.1-3ubuntu1                         |
| openssl                   | 3.0.2-0ubuntu1.15                       |
| passwd                    | 1:4.8.1-2ubuntu2.2                      |
| perl                      | 5.34.0-3ubuntu1.3                       |
| perl-base                 | 5.34.0-3ubuntu1.3                       |
| perl-modules-5.34         | 5.34.0-3ubuntu1.3                       |
| procps                    | 2:3.3.17-6ubuntu2.1                     |
| psmisc                    | 23.4-2build3                            |
| pwgen                     | 2.08-2build1                            |
| python-pkg-resources      | 44.1.1-1.2ubuntu0.22.04.1               |
| python-setuptools         | 44.1.1-1.2ubuntu0.22.04.1               |
| python2                   | 2.7.18-3                                |
| python2-minimal           | 2.7.18-3                                |
| python2.7                 | 2.7.18-13ubuntu1.2                      |
| python2.7-minimal         | 2.7.18-13ubuntu1.2                      |
| python3                   | 3.10.6-1~22.04                          |
| python3-minimal           | 3.10.6-1~22.04                          |
| python3.10                | 3.10.12-1~22.04.3                       |
| python3.10-minimal        | 3.10.12-1~22.04.3                       |
| readline-common           | 8.1.2-1                                 |
| rpcsvc-proto              | 1.4.2-0ubuntu6                          |
| rstudio-server            | 2023.12.0+369                           |
| sed                       | 4.8-1ubuntu2                            |
| sensible-utils            | 0.0.17                                  |
| sudo                      | 1.9.9-1ubuntu2.4                        |
| sysvinit-utils            | 3.01-1ubuntu1                           |
| tar                       | 1.34+dfsg-1ubuntu0.1.22.04.2            |
| tzdata                    | 2024a-0ubuntu0.22.04                    |
| ubuntu-keyring            | 2021.03.26                              |
| ucf                       | 3.0043                                  |
| unzip                     | 6.0-26ubuntu3.2                         |
| usrmerge                  | 25ubuntu2                               |
| util-linux                | 2.37.2-4ubuntu3                         |
| wget                      | 1.21.2-2ubuntu1                         |
| x11-common                | 1:7.7+23ubuntu2                         |
| zip                       | 3.0-12build2                            |
| zlib1g                    | 1:1.2.11.dfsg-2ubuntu9.2                |

### R packages

| package    | version    |
|:-----------|:-----------|
| docopt     | 0.7.1      |
| littler    | 0.3.20     |
| base       | 4.3.3      |
| boot       | 1.3-29     |
| class      | 7.3-22     |
| cluster    | 2.1.6      |
| codetools  | 0.2-19     |
| compiler   | 4.3.3      |
| datasets   | 4.3.3      |
| foreign    | 0.8-86     |
| graphics   | 4.3.3      |
| grDevices  | 4.3.3      |
| grid       | 4.3.3      |
| KernSmooth | 2.23-22    |
| lattice    | 0.22-5     |
| MASS       | 7.3-60.0.1 |
| Matrix     | 1.6-5      |
| methods    | 4.3.3      |
| mgcv       | 1.9-1      |
| nlme       | 3.1-164    |
| nnet       | 7.3-19     |
| parallel   | 4.3.3      |
| rpart      | 4.1.23     |
| spatial    | 7.3-17     |
| splines    | 4.3.3      |
| stats      | 4.3.3      |
| stats4     | 4.3.3      |
| survival   | 3.5-8      |
| tcltk      | 4.3.3      |
| tools      | 4.3.3      |
| utils      | 4.3.3      |
