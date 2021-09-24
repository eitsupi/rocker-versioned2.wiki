aa376a24064a
================
2021-09-24 14:53:40 UTC

-   [Image info](#image-info)
-   [Installed packages](#installed-packages)
    -   [apt packages](#apt-packages)
    -   [R packages](#r-packages)
    -   [Python3 pip packages](#python3-pip-packages)

*This report was generated from
[`6a7e951`](https://github.com/rocker-org/rocker-versioned2/tree/6a7e951262ae61f945ca655913a861d656cae01c),
and based on the amd64 architecture image.*

## Image info

<div class="kable-table">

| name        | value                                                                                                                                                                                                                                                                                                                            |
|:------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ImageID     | `sha256:aa376a24064a913e18473405524d9824df7f0025524e0762d9a1732a5ee53e8a`                                                                                                                                                                                                                                                        |
| RepoTags    | `rocker/rstudio:4.0.0-ubuntu18.04`                                                                                                                                                                                                                                                                                               |
| RepoDigests | `rocker/rstudio@sha256:a52656dd362ca36e8e49e3fa78d2e00d561e3346fe6bdf8f6ecf03a60980fdd2`                                                                                                                                                                                                                                         |
| CreatedTime | 2021-04-16T02:31:43.735247899Z                                                                                                                                                                                                                                                                                                   |
| Size        | 1,956MB                                                                                                                                                                                                                                                                                                                          |
| Env         | PATH=/usr/lib/rstudio-server/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin, R\_VERSION=4.0.0, TERM=xterm, LC\_ALL=en\_US.UTF-8, LANG=en\_US.UTF-8, R\_HOME=/usr/local/lib/R, CRAN=<https://packagemanager.rstudio.com/cran/__linux__/bionic/291>, TZ=Etc/UTC, S6\_VERSION=v1.21.7.0, RSTUDIO\_VERSION=1.3.959 |

</div>

You can install this image with a command with a RepoDigests, like the
following:

``` shell
docker pull rocker/rstudio@sha256:a52656dd362ca36e8e49e3fa78d2e00d561e3346fe6bdf8f6ecf03a60980fdd2
```

## Installed packages

### apt packages

<div class="kable-table">

| package                   | version                              |
|:--------------------------|:-------------------------------------|
| adduser                   | 3.116ubuntu1                         |
| apt                       | 1.6.12ubuntu0.2                      |
| base-files                | 10.1ubuntu2.10                       |
| base-passwd               | 3.5.44                               |
| bash                      | 4.4.18-2ubuntu1.2                    |
| bash-completion           | 1:2.8-1ubuntu1                       |
| binutils                  | 2.30-21ubuntu1\~18.04.5              |
| binutils-common           | 2.30-21ubuntu1\~18.04.5              |
| binutils-x86-64-linux-gnu | 2.30-21ubuntu1\~18.04.5              |
| bsdutils                  | 1:2.31.1-0.4ubuntu3.7                |
| bzip2                     | 1.0.6-8.1ubuntu0.2                   |
| ca-certificates           | 20210119\~18.04.1                    |
| ca-certificates-java      | 20180516ubuntu1\~18.04.1             |
| coreutils                 | 8.28-1ubuntu1                        |
| cpp                       | 4:7.4.0-1ubuntu2.3                   |
| cpp-7                     | 7.5.0-3ubuntu1\~18.04                |
| dash                      | 0.5.8-2.10                           |
| debconf                   | 1.5.66ubuntu1                        |
| debianutils               | 4.8.4                                |
| diffutils                 | 1:3.6-1                              |
| distro-info-data          | 0.37ubuntu0.9                        |
| dpkg                      | 1.19.0.5ubuntu2.3                    |
| e2fsprogs                 | 1.44.1-1ubuntu1.3                    |
| fdisk                     | 2.31.1-0.4ubuntu3.7                  |
| file                      | 1:5.32-2ubuntu0.4                    |
| findutils                 | 4.6.0+git+20170828-2                 |
| fontconfig                | 2.12.6-0ubuntu2                      |
| fontconfig-config         | 2.12.6-0ubuntu2                      |
| fonts-dejavu-core         | 2.37-1                               |
| fonts-lmodern             | 2.004.5-3                            |
| fonts-texgyre             | 20160520-1                           |
| freeglut3                 | 2.8.1-3                              |
| g++                       | 4:7.4.0-1ubuntu2.3                   |
| g++-7                     | 7.5.0-3ubuntu1\~18.04                |
| gcc                       | 4:7.4.0-1ubuntu2.3                   |
| gcc-7                     | 7.5.0-3ubuntu1\~18.04                |
| gcc-7-base                | 7.5.0-3ubuntu1\~18.04                |
| gcc-8-base                | 8.4.0-1ubuntu1\~18.04                |
| gfortran                  | 4:7.4.0-1ubuntu2.3                   |
| gfortran-7                | 7.5.0-3ubuntu1\~18.04                |
| git                       | 1:2.17.1-1ubuntu0.8                  |
| git-man                   | 1:2.17.1-1ubuntu0.8                  |
| gpgv                      | 2.2.4-1ubuntu1.4                     |
| grep                      | 3.1-2build1                          |
| gsfonts                   | 1:8.11+urwcyr1.0.7\~pre44-4.4        |
| gzip                      | 1.6-5ubuntu1                         |
| hostname                  | 3.20                                 |
| init-system-helpers       | 1.51                                 |
| java-common               | 0.68ubuntu1\~18.04.1                 |
| lib32gcc1                 | 1:8.4.0-1ubuntu1\~18.04              |
| lib32stdc++6              | 8.4.0-1ubuntu1\~18.04                |
| libacl1                   | 2.2.52-3build1                       |
| libapparmor1              | 2.12-4ubuntu5.1                      |
| libapt-pkg5.0             | 1.6.12ubuntu0.2                      |
| libasan4                  | 7.5.0-3ubuntu1\~18.04                |
| libasn1-8-heimdal         | 7.5.0+dfsg-1                         |
| libatomic1                | 8.4.0-1ubuntu1\~18.04                |
| libattr1                  | 1:2.4.47-2build1                     |
| libaudit-common           | 1:2.8.2-1ubuntu1.1                   |
| libaudit1                 | 1:2.8.2-1ubuntu1.1                   |
| libbinutils               | 2.30-21ubuntu1\~18.04.5              |
| libblas-dev               | 3.7.1-4ubuntu1                       |
| libblas3                  | 3.7.1-4ubuntu1                       |
| libblkid1                 | 2.31.1-0.4ubuntu3.7                  |
| libbsd0                   | 0.8.7-1ubuntu0.1                     |
| libbz2-1.0                | 1.0.6-8.1ubuntu0.2                   |
| libbz2-ocaml              | 0.6.0-7build2                        |
| libc-bin                  | 2.27-3ubuntu1.4                      |
| libc-dev-bin              | 2.27-3ubuntu1.4                      |
| libc6                     | 2.27-3ubuntu1.4                      |
| libc6-dev                 | 2.27-3ubuntu1.4                      |
| libc6-i386                | 2.27-3ubuntu1.4                      |
| libcairo2                 | 1.15.10-2ubuntu0.1                   |
| libcap-ng0                | 0.7.7-3.1                            |
| libcc1-0                  | 8.4.0-1ubuntu1\~18.04                |
| libcilkrts5               | 7.5.0-3ubuntu1\~18.04                |
| libclang-6.0-dev          | 1:6.0-1ubuntu2                       |
| libclang-common-6.0-dev   | 1:6.0-1ubuntu2                       |
| libclang-dev              | 1:6.0-41<sub>exp5</sub>ubuntu1       |
| libclang1-6.0             | 1:6.0-1ubuntu2                       |
| libcom-err2               | 1.44.1-1ubuntu1.3                    |
| libcurl3-gnutls           | 7.58.0-2ubuntu3.13                   |
| libcurl4                  | 7.58.0-2ubuntu3.13                   |
| libcurl4-openssl-dev      | 7.58.0-2ubuntu3.13                   |
| libdatrie1                | 0.2.10-7                             |
| libdb5.3                  | 5.3.28-13.1ubuntu1.1                 |
| libdebconfclient0         | 0.213ubuntu1                         |
| libdrm-amdgpu1            | 2.4.101-2\~18.04.1                   |
| libdrm-common             | 2.4.101-2\~18.04.1                   |
| libdrm-intel1             | 2.4.101-2\~18.04.1                   |
| libdrm-nouveau2           | 2.4.101-2\~18.04.1                   |
| libdrm-radeon1            | 2.4.101-2\~18.04.1                   |
| libdrm2                   | 2.4.101-2\~18.04.1                   |
| libedit2                  | 3.1-20170329-1                       |
| libelf1                   | 0.170-0.4ubuntu0.1                   |
| liberror-perl             | 0.17025-1                            |
| libexpat1                 | 2.2.5-3ubuntu0.2                     |
| libext2fs2                | 1.44.1-1ubuntu1.3                    |
| libfdisk1                 | 2.31.1-0.4ubuntu3.7                  |
| libffi6                   | 3.2.1-8                              |
| libfindlib-ocaml          | 1.7.3-2                              |
| libfontconfig1            | 2.12.6-0ubuntu2                      |
| libfontenc1               | 1:1.1.3-1                            |
| libfreetype6              | 2.8.1-2ubuntu2.1                     |
| libgc1c2                  | 1:7.4.2-8ubuntu1                     |
| libgcc-7-dev              | 7.5.0-3ubuntu1\~18.04                |
| libgcc1                   | 1:8.4.0-1ubuntu1\~18.04              |
| libgcrypt20               | 1.8.1-4ubuntu1.2                     |
| libgdbm-compat4           | 1.14.1-6                             |
| libgdbm5                  | 1.14.1-6                             |
| libgfortran-7-dev         | 7.5.0-3ubuntu1\~18.04                |
| libgfortran4              | 7.5.0-3ubuntu1\~18.04                |
| libgl1                    | 1.0.0-2ubuntu2.3                     |
| libgl1-mesa-dri           | 20.0.8-0ubuntu1\~18.04.1             |
| libgl1-mesa-glx           | 20.0.8-0ubuntu1\~18.04.1             |
| libglapi-mesa             | 20.0.8-0ubuntu1\~18.04.1             |
| libglib2.0-0              | 2.56.4-0ubuntu0.18.04.8              |
| libglib2.0-data           | 2.56.4-0ubuntu0.18.04.8              |
| libglvnd0                 | 1.0.0-2ubuntu2.3                     |
| libglx-mesa0              | 20.0.8-0ubuntu1\~18.04.1             |
| libglx0                   | 1.0.0-2ubuntu2.3                     |
| libgmp10                  | 2:6.1.2+dfsg-2                       |
| libgnutls30               | 3.5.18-1ubuntu1.4                    |
| libgomp1                  | 8.4.0-1ubuntu1\~18.04                |
| libgpg-error0             | 1.27-6                               |
| libgraphite2-3            | 1.3.11-2                             |
| libgs9-common             | 9.26\~dfsg+0-0ubuntu0.18.04.14       |
| libgssapi-krb5-2          | 1.16-2ubuntu0.2                      |
| libgssapi3-heimdal        | 7.5.0+dfsg-1                         |
| libharfbuzz0b             | 1.7.2-1ubuntu1                       |
| libhcrypto4-heimdal       | 7.5.0+dfsg-1                         |
| libheimbase1-heimdal      | 7.5.0+dfsg-1                         |
| libheimntlm0-heimdal      | 7.5.0+dfsg-1                         |
| libhogweed4               | 3.4-1                                |
| libhx509-5-heimdal        | 7.5.0+dfsg-1                         |
| libicu-le-hb0             | 1.0.3+git161113-4                    |
| libicu4j-4.2-java         | 4.2.1.1-6fakesync                    |
| libicu4j-4.4-java         | 4.4.2.2-3                            |
| libicu4j-49-java          | 49.1-3                               |
| libicu4j-java             | 60.2-1                               |
| libicu4j-java-doc         | 60.2-1                               |
| libicu60                  | 60.2-3ubuntu3.1                      |
| libiculx60                | 60.2-3ubuntu3.1                      |
| libidn2-0                 | 2.0.4-1.1ubuntu0.2                   |
| libisl19                  | 0.19-1                               |
| libitm1                   | 8.4.0-1ubuntu1\~18.04                |
| libjbig0                  | 2.1-3.1build1                        |
| libjpeg-turbo-progs       | 1.5.2-0ubuntu5.18.04.4               |
| libjpeg-turbo-test        | 1.5.2-0ubuntu5.18.04.4               |
| libjpeg-turbo8            | 1.5.2-0ubuntu5.18.04.4               |
| libjpeg-turbo8-dbg        | 1.5.2-0ubuntu5.18.04.4               |
| libjpeg-turbo8-dev        | 1.5.2-0ubuntu5.18.04.4               |
| libjpeg8                  | 8c-2ubuntu8                          |
| libk5crypto3              | 1.16-2ubuntu0.2                      |
| libkeyutils1              | 1.5.9-9.2ubuntu2                     |
| libkrb5-26-heimdal        | 7.5.0+dfsg-1                         |
| libkrb5-3                 | 1.16-2ubuntu0.2                      |
| libkrb5support0           | 1.16-2ubuntu0.2                      |
| libldap-2.4-2             | 2.4.45+dfsg-1ubuntu1.10              |
| libldap-common            | 2.4.45+dfsg-1ubuntu1.10              |
| libllvm10                 | 1:10.0.0-4ubuntu1\~18.04.2           |
| libllvm6.0                | 1:6.0-1ubuntu2                       |
| liblsan0                  | 8.4.0-1ubuntu1\~18.04                |
| liblz4-1                  | 0.0\~r131-2ubuntu3                   |
| liblzma-doc               | 5.2.2-1.3                            |
| liblzma5                  | 5.2.2-1.3                            |
| liblzo2-2                 | 2.08-1.2                             |
| libmagic-mgc              | 1:5.32-2ubuntu0.4                    |
| libmagic1                 | 1:5.32-2ubuntu0.4                    |
| libmount1                 | 2.31.1-0.4ubuntu3.7                  |
| libmpc3                   | 1.1.0-1                              |
| libmpdec2                 | 2.4.2-1ubuntu1                       |
| libmpfr6                  | 4.0.1-1                              |
| libmpx2                   | 8.4.0-1ubuntu1\~18.04                |
| libncurses5               | 6.1-1ubuntu1.18.04                   |
| libncursesw5              | 6.1-1ubuntu1.18.04                   |
| libnettle6                | 3.4-1                                |
| libnghttp2-14             | 1.30.0-1ubuntu1                      |
| libobjc-7-dev             | 7.5.0-3ubuntu1\~18.04                |
| libobjc4                  | 8.4.0-1ubuntu1\~18.04                |
| libopenblas-base          | 0.2.20+ds-4                          |
| libopenblas-dev           | 0.2.20+ds-4                          |
| libp11-kit0               | 0.23.9-2ubuntu0.1                    |
| libpam-modules            | 1.1.8-3.6ubuntu2.18.04.2             |
| libpam-modules-bin        | 1.1.8-3.6ubuntu2.18.04.2             |
| libpam-runtime            | 1.1.8-3.6ubuntu2.18.04.2             |
| libpam0g                  | 1.1.8-3.6ubuntu2.18.04.2             |
| libpango-1.0-0            | 1.40.14-1ubuntu0.1                   |
| libpangocairo-1.0-0       | 1.40.14-1ubuntu0.1                   |
| libpangoft2-1.0-0         | 1.40.14-1ubuntu0.1                   |
| libpaper1                 | 1.1.24+nmu5ubuntu1                   |
| libpciaccess0             | 0.14-1                               |
| libpcre2-16-0             | 10.31-2                              |
| libpcre2-32-0             | 10.31-2                              |
| libpcre2-8-0              | 10.31-2                              |
| libpcre2-dbg              | 10.31-2                              |
| libpcre2-posix0           | 10.31-2                              |
| libpcre3                  | 2:8.39-9                             |
| libperl5.26               | 5.26.1-6ubuntu0.5                    |
| libpixman-1-0             | 0.34.0-2                             |
| libpng16-16               | 1.6.34-1ubuntu0.18.04.2              |
| libpq5                    | 10.16-0ubuntu0.18.04.1               |
| libprocps6                | 2:3.3.12-3ubuntu1.2                  |
| libpsl5                   | 0.19.1-5build1                       |
| libpython-stdlib          | 2.7.15\~rc1-1                        |
| libpython2.7-minimal      | 2.7.17-1\~18.04ubuntu1.6             |
| libpython2.7-stdlib       | 2.7.17-1\~18.04ubuntu1.6             |
| libpython3-stdlib         | 3.6.7-1\~18.04                       |
| libpython3.6-minimal      | 3.6.9-1\~18.04ubuntu1.4              |
| libpython3.6-stdlib       | 3.6.9-1\~18.04ubuntu1.4              |
| libquadmath0              | 8.4.0-1ubuntu1\~18.04                |
| libreadline7              | 7.0-3                                |
| libroken18-heimdal        | 7.5.0+dfsg-1                         |
| librtmp1                  | 2.4+20151223.gitfa8646d.1-1          |
| libsasl2-2                | 2.1.27\~101-g0780600+dfsg-3ubuntu2.3 |
| libsasl2-modules-db       | 2.1.27\~101-g0780600+dfsg-3ubuntu2.3 |
| libseccomp2               | 2.4.3-1ubuntu3.18.04.3               |
| libselinux1               | 2.7-2build2                          |
| libsemanage-common        | 2.7-2build2                          |
| libsemanage1              | 2.7-2build2                          |
| libsensors4               | 1:3.4.0-4                            |
| libsepol1                 | 2.7-1                                |
| libsm6                    | 2:1.2.2-1                            |
| libsmartcols1             | 2.31.1-0.4ubuntu3.7                  |
| libsombok3                | 2.4.0-1                              |
| libsqlite3-0              | 3.22.0-1ubuntu0.4                    |
| libss2                    | 1.44.1-1ubuntu1.3                    |
| libssl-dev                | 1.1.1-1ubuntu2.1\~18.04.9            |
| libssl1.1                 | 1.1.1-1ubuntu2.1\~18.04.9            |
| libstdc++-7-dev           | 7.5.0-3ubuntu1\~18.04                |
| libstdc++6                | 8.4.0-1ubuntu1\~18.04                |
| libsystemd0               | 237-3ubuntu10.45                     |
| libtasn1-6                | 4.13-2                               |
| libthai-data              | 0.1.27-2                             |
| libthai0                  | 0.1.27-2                             |
| libtiff-doc               | 4.0.9-5ubuntu0.4                     |
| libtiff-opengl            | 4.0.9-5ubuntu0.4                     |
| libtiff-tools             | 4.0.9-5ubuntu0.4                     |
| libtiff5                  | 4.0.9-5ubuntu0.4                     |
| libtiffxx5                | 4.0.9-5ubuntu0.4                     |
| libtinfo5                 | 6.1-1ubuntu1.18.04                   |
| libtsan0                  | 8.4.0-1ubuntu1\~18.04                |
| libturbojpeg              | 1.5.2-0ubuntu5.18.04.4               |
| libubsan0                 | 7.5.0-3ubuntu1\~18.04                |
| libudev1                  | 237-3ubuntu10.45                     |
| libunistring2             | 0.9.9-0ubuntu2                       |
| libuuid1                  | 2.31.1-0.4ubuntu3.7                  |
| libwind0-heimdal          | 7.5.0+dfsg-1                         |
| libx11-6                  | 2:1.6.4-3ubuntu0.3                   |
| libx11-data               | 2:1.6.4-3ubuntu0.3                   |
| libx11-xcb1               | 2:1.6.4-3ubuntu0.3                   |
| libxau6                   | 1:1.0.8-1ubuntu1                     |
| libxaw7                   | 2:1.0.13-1                           |
| libxcb-dri2-0             | 1.13-2\~ubuntu18.04                  |
| libxcb-dri3-0             | 1.13-2\~ubuntu18.04                  |
| libxcb-glx0               | 1.13-2\~ubuntu18.04                  |
| libxcb-present0           | 1.13-2\~ubuntu18.04                  |
| libxcb-render0            | 1.13-2\~ubuntu18.04                  |
| libxcb-shm0               | 1.13-2\~ubuntu18.04                  |
| libxcb-sync1              | 1.13-2\~ubuntu18.04                  |
| libxcb1                   | 1.13-2\~ubuntu18.04                  |
| libxdamage1               | 1:1.1.4-3                            |
| libxdmcp6                 | 1:1.1.2-3                            |
| libxext6                  | 2:1.3.3-1                            |
| libxfixes3                | 1:5.0.3-1                            |
| libxft2                   | 2.3.2-1                              |
| libxi6                    | 2:1.7.9-1                            |
| libxrender1               | 1:0.9.10-1                           |
| libxshmfence1             | 1.3-1                                |
| libxss1                   | 1:1.2.2-1                            |
| libxxf86vm1               | 1:1.1.4-1                            |
| libzstd1                  | 1.3.3+dfsg-2ubuntu1.2                |
| linux-libc-dev            | 4.15.0-142.146                       |
| locales                   | 2.27-3ubuntu1.4                      |
| login                     | 1:4.5-1ubuntu2                       |
| lsb-base                  | 9.20170808ubuntu1                    |
| lsb-release               | 9.20170808ubuntu1                    |
| make                      | 4.1-9.1ubuntu1                       |
| mawk                      | 1.3.3-17ubuntu3                      |
| mime-support              | 3.60ubuntu1                          |
| mount                     | 2.31.1-0.4ubuntu3.7                  |
| multiarch-support         | 2.27-3ubuntu1.4                      |
| ncurses-base              | 6.1-1ubuntu1.18.04                   |
| ncurses-bin               | 6.1-1ubuntu1.18.04                   |
| ocaml-base-nox            | 4.05.0-10ubuntu1                     |
| ocaml-nox                 | 4.05.0-10ubuntu1                     |
| openjdk-11-jre-headless   | 11.0.10+9-0ubuntu1\~18.04            |
| openssl                   | 1.1.1-1ubuntu2.1\~18.04.9            |
| passwd                    | 1:4.5-1ubuntu2                       |
| perl                      | 5.26.1-6ubuntu0.5                    |
| perl-base                 | 5.26.1-6ubuntu0.5                    |
| perl-modules-5.26         | 5.26.1-6ubuntu0.5                    |
| poppler-data              | 0.4.8-2                              |
| preview-latex-style       | 11.91-1ubuntu1                       |
| procps                    | 2:3.3.12-3ubuntu1.2                  |
| psmisc                    | 23.1-1ubuntu0.1                      |
| python                    | 2.7.15\~rc1-1                        |
| python-minimal            | 2.7.15\~rc1-1                        |
| python-pkg-resources      | 39.0.1-2                             |
| python-setuptools         | 39.0.1-2                             |
| python2.7                 | 2.7.17-1\~18.04ubuntu1.6             |
| python2.7-minimal         | 2.7.17-1\~18.04ubuntu1.6             |
| python3                   | 3.6.7-1\~18.04                       |
| python3-minimal           | 3.6.7-1\~18.04                       |
| python3.6                 | 3.6.9-1\~18.04ubuntu1.4              |
| python3.6-minimal         | 3.6.9-1\~18.04ubuntu1.4              |
| readline-common           | 7.0-3                                |
| rstudio-server            | 1.3.959                              |
| sed                       | 4.4-2                                |
| sensible-utils            | 0.0.12                               |
| sudo                      | 1.8.21p2-3ubuntu1.4                  |
| sysvinit-utils            | 2.88dsf-59.10ubuntu1                 |
| tar                       | 1.29b-2ubuntu0.2                     |
| tcl8.6                    | 8.6.8+dfsg-3                         |
| tex-common                | 6.09                                 |
| tk8.6                     | 8.6.8-4                              |
| tzdata                    | 2021a-0ubuntu0.18.04                 |
| ubuntu-keyring            | 2018.09.18.1\~18.04.0                |
| ucf                       | 3.0038                               |
| unzip                     | 6.0-21ubuntu1.1                      |
| util-linux                | 2.31.1-0.4ubuntu3.7                  |
| wget                      | 1.19.4-1ubuntu2.2                    |
| x11-common                | 1:7.7+19ubuntu7.1                    |
| xfonts-utils              | 1:7.7+6                              |
| xz-utils                  | 5.2.2-1.3                            |
| zip                       | 3.0-11build1                         |
| zlib1g                    | 1:1.2.11.dfsg-0ubuntu2               |

</div>

### R packages

<div class="kable-table">

| package    | version  |
|:-----------|:---------|
| docopt     | 0.6.1    |
| littler    | 0.3.10   |
| base       | 4.0.0    |
| boot       | 1.3-24   |
| class      | 7.3-16   |
| cluster    | 2.1.0    |
| codetools  | 0.2-16   |
| compiler   | 4.0.0    |
| datasets   | 4.0.0    |
| foreign    | 0.8-78   |
| graphics   | 4.0.0    |
| grDevices  | 4.0.0    |
| grid       | 4.0.0    |
| KernSmooth | 2.23-16  |
| lattice    | 0.20-41  |
| MASS       | 7.3-51.5 |
| Matrix     | 1.2-18   |
| methods    | 4.0.0    |
| mgcv       | 1.8-31   |
| nlme       | 3.1-147  |
| nnet       | 7.3-13   |
| parallel   | 4.0.0    |
| rpart      | 4.1-15   |
| spatial    | 7.3-11   |
| splines    | 4.0.0    |
| stats      | 4.0.0    |
| stats4     | 4.0.0    |
| survival   | 3.1-12   |
| tcltk      | 4.0.0    |
| tools      | 4.0.0    |
| utils      | 4.0.0    |

</div>

### Python3 pip packages
