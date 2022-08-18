a3ef10d7264e
================
2022-08-18 07:38:06 UTC

-   <a href="#image-info" id="toc-image-info">Image info</a>
    -   <a href="#platforms" id="toc-platforms">Platforms</a>
-   <a href="#installed-packages" id="toc-installed-packages">Installed
    packages</a>
    -   <a href="#apt-packages" id="toc-apt-packages">apt packages</a>
    -   <a href="#r-packages" id="toc-r-packages">R packages</a>

*This report was generated from
[`a585862`](https://github.com/rocker-org/rocker-versioned2/tree/a58586244cf3ac70000a1175baca37e9ffaf037d),
and based on the amd64 architecture image.*

## Image info

| name          | value                                                                                                                                                                                                                |
|:--------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ImageID       | `sha256:a3ef10d7264efa5ca30a3ba979cd96ecd3719f16adcf9fc16198c0803e061e1d`                                                                                                                                            |
| RepoTags      | `rocker/r-ver:4.1`, `rocker/r-ver:4.1.3`, `ghcr.io/rocker-org/r-ver:4.1`, `ghcr.io/rocker-org/r-ver:4.1.3`                                                                                                           |
| RepoDigests   | `rocker/r-ver@sha256:d568e199d5feef51a2a83f1b6465f97d40f3d9ce6f67fa90a53767b9e252b25d`, `ghcr.io/rocker-org/r-ver@sha256:d568e199d5feef51a2a83f1b6465f97d40f3d9ce6f67fa90a53767b9e252b25d`                           |
| ImageSource   | <https://github.com/rocker-org/rocker-versioned2>                                                                                                                                                                    |
| ImageRevision | 29e6572ae189085e22b24e821a65ce6e2b1aa72b                                                                                                                                                                             |
| BaseImage     | `docker.io/library/ubuntu:focal`                                                                                                                                                                                     |
| CreatedTime   | 2022-06-23T12:30:45.451754034Z                                                                                                                                                                                       |
| Size          | 905MB                                                                                                                                                                                                                |
| Env           | PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin, R_VERSION=4.1.3, R_HOME=/usr/local/lib/R, TZ=Etc/UTC, CRAN=<https://packagemanager.rstudio.com/cran/__linux__/focal/2022-04-21>, LANG=en_US.UTF-8 |
| ExposedPorts  |                                                                                                                                                                                                                      |
| Entrypoint    |                                                                                                                                                                                                                      |
| Cmd           | \["R"\]                                                                                                                                                                                                              |

You can install this image with a command with a RepoDigests, like the
following:

``` shell
docker pull rocker/r-ver@sha256:d568e199d5feef51a2a83f1b6465f97d40f3d9ce6f67fa90a53767b9e252b25d
```

### Platforms

This image was created by a multi-architecture build. The digests for
each platform are as follows.

| platform    | RepoDigests                                                                                        |
|:------------|:---------------------------------------------------------------------------------------------------|
| linux/amd64 | `docker.io/rocker/r-ver@sha256:7f8449361f045855420148abf27948e202391b89f745ac2f7b26871eb59459fb`   |
| linux/arm64 | `docker.io/rocker/r-ver@sha256:c085c3a08968a3429ceee4f08911626568868ad81064fd7630e57eaf31b48a0f`   |
| linux/amd64 | `ghcr.io/rocker-org/r-ver@sha256:7f8449361f045855420148abf27948e202391b89f745ac2f7b26871eb59459fb` |
| linux/arm64 | `ghcr.io/rocker-org/r-ver@sha256:c085c3a08968a3429ceee4f08911626568868ad81064fd7630e57eaf31b48a0f` |

## Installed packages

### apt packages

| package                   | version                           |
|:--------------------------|:----------------------------------|
| adduser                   | 3.118ubuntu2                      |
| apt                       | 2.0.8                             |
| base-files                | 11ubuntu5.5                       |
| base-passwd               | 3.5.47                            |
| bash                      | 5.0-6ubuntu1.2                    |
| bash-completion           | 1:2.10-1ubuntu1                   |
| binutils                  | 2.34-6ubuntu1.3                   |
| binutils-common           | 2.34-6ubuntu1.3                   |
| binutils-x86-64-linux-gnu | 2.34-6ubuntu1.3                   |
| bsdutils                  | 1:2.34-0.1ubuntu9.3               |
| bzip2                     | 1.0.8-2                           |
| ca-certificates           | 20211016\~20.04.1                 |
| ca-certificates-java      | 20190405ubuntu1                   |
| coreutils                 | 8.30-3ubuntu2                     |
| cpp                       | 4:9.3.0-1ubuntu2                  |
| cpp-9                     | 9.4.0-1ubuntu1\~20.04.1           |
| dash                      | 0.5.10.2-6                        |
| debconf                   | 1.5.73                            |
| debianutils               | 4.9.1                             |
| diffutils                 | 1:3.7-3                           |
| dirmngr                   | 2.2.19-3ubuntu2.1                 |
| distro-info-data          | 0.43ubuntu1.10                    |
| dpkg                      | 1.19.7ubuntu3.2                   |
| e2fsprogs                 | 1.45.5-2ubuntu1                   |
| fdisk                     | 2.34-0.1ubuntu9.3                 |
| file                      | 1:5.38-4                          |
| findutils                 | 4.7.0-1ubuntu1                    |
| fontconfig                | 2.13.1-2ubuntu3                   |
| fontconfig-config         | 2.13.1-2ubuntu3                   |
| fonts-dejavu-core         | 2.37-1                            |
| fonts-lmodern             | 2.004.5-6                         |
| fonts-texgyre             | 20180621-3                        |
| freeglut3                 | 2.8.1-3                           |
| g++                       | 4:9.3.0-1ubuntu2                  |
| g++-9                     | 9.4.0-1ubuntu1\~20.04.1           |
| gcc                       | 4:9.3.0-1ubuntu2                  |
| gcc-10-base               | 10.3.0-1ubuntu1\~20.04            |
| gcc-9                     | 9.4.0-1ubuntu1\~20.04.1           |
| gcc-9-base                | 9.4.0-1ubuntu1\~20.04.1           |
| gfortran                  | 4:9.3.0-1ubuntu2                  |
| gfortran-9                | 9.4.0-1ubuntu1\~20.04.1           |
| gpg-agent                 | 2.2.19-3ubuntu2.1                 |
| gpgv                      | 2.2.19-3ubuntu2.1                 |
| grep                      | 3.4-1                             |
| gsfonts                   | 1:8.11+urwcyr1.0.7\~pre44-4.4     |
| gzip                      | 1.10-0ubuntu4.1                   |
| hostname                  | 3.23                              |
| init-system-helpers       | 1.57                              |
| java-common               | 0.72                              |
| libacl1                   | 2.2.53-6                          |
| libapt-pkg6.0             | 2.0.8                             |
| libasan5                  | 9.4.0-1ubuntu1\~20.04.1           |
| libasn1-8-heimdal         | 7.7.0+dfsg-1ubuntu1               |
| libatomic1                | 10.3.0-1ubuntu1\~20.04            |
| libattr1                  | 1:2.4.48-5                        |
| libaudit-common           | 1:2.8.5-2ubuntu6                  |
| libaudit1                 | 1:2.8.5-2ubuntu6                  |
| libbinutils               | 2.34-6ubuntu1.3                   |
| libblas-dev               | 3.9.0-1build1                     |
| libblas3                  | 3.9.0-1build1                     |
| libblkid-dev              | 2.34-0.1ubuntu9.3                 |
| libblkid1                 | 2.34-0.1ubuntu9.3                 |
| libbrotli1                | 1.0.7-6ubuntu0.1                  |
| libbsd0                   | 0.10.0-1                          |
| libbz2-1.0                | 1.0.8-2                           |
| libbz2-ocaml              | 0.6.0-10build1                    |
| libc-bin                  | 2.31-0ubuntu9.9                   |
| libc-dev-bin              | 2.31-0ubuntu9.9                   |
| libc6                     | 2.31-0ubuntu9.9                   |
| libc6-dev                 | 2.31-0ubuntu9.9                   |
| libcairo2                 | 1.16.0-4ubuntu1                   |
| libcap-ng0                | 0.7.9-2.1build1                   |
| libcc1-0                  | 10.3.0-1ubuntu1\~20.04            |
| libcom-err2               | 1.45.5-2ubuntu1                   |
| libcrypt-dev              | 1:4.4.10-10ubuntu4                |
| libcrypt1                 | 1:4.4.10-10ubuntu4                |
| libctf-nobfd0             | 2.34-6ubuntu1.3                   |
| libctf0                   | 2.34-6ubuntu1.3                   |
| libcurl4                  | 7.68.0-1ubuntu2.11                |
| libdatrie1                | 0.2.12-3                          |
| libdb5.3                  | 5.3.28+dfsg1-0.6ubuntu2           |
| libdebconfclient0         | 0.251ubuntu1                      |
| libdrm-amdgpu1            | 2.4.107-8ubuntu1\~20.04.2         |
| libdrm-common             | 2.4.107-8ubuntu1\~20.04.2         |
| libdrm-intel1             | 2.4.107-8ubuntu1\~20.04.2         |
| libdrm-nouveau2           | 2.4.107-8ubuntu1\~20.04.2         |
| libdrm-radeon1            | 2.4.107-8ubuntu1\~20.04.2         |
| libdrm2                   | 2.4.107-8ubuntu1\~20.04.2         |
| libedit2                  | 3.1-20191231-1                    |
| libelf1                   | 0.176-1.1build1                   |
| libexpat1                 | 2.2.9-1ubuntu0.4                  |
| libext2fs2                | 1.45.5-2ubuntu1                   |
| libfakeroot               | 1.24-1                            |
| libfdisk1                 | 2.34-0.1ubuntu9.3                 |
| libffi7                   | 3.3-4                             |
| libfindlib-ocaml          | 1.8.1-1build3                     |
| libfontconfig1            | 2.13.1-2ubuntu3                   |
| libfreetype6              | 2.10.1-2ubuntu0.1                 |
| libfribidi0               | 1.0.8-2ubuntu0.1                  |
| libgcc-9-dev              | 9.4.0-1ubuntu1\~20.04.1           |
| libgcc-s1                 | 10.3.0-1ubuntu1\~20.04            |
| libgcrypt20               | 1.8.5-5ubuntu1.1                  |
| libgfortran-9-dev         | 9.4.0-1ubuntu1\~20.04.1           |
| libgfortran5              | 10.3.0-1ubuntu1\~20.04            |
| libgl1                    | 1.3.2-1\~ubuntu0.20.04.2          |
| libgl1-mesa-dri           | 21.2.6-0ubuntu0.1\~20.04.2        |
| libgl1-mesa-glx           | 21.2.6-0ubuntu0.1\~20.04.2        |
| libglapi-mesa             | 21.2.6-0ubuntu0.1\~20.04.2        |
| libglib2.0-0              | 2.64.6-1\~ubuntu20.04.4           |
| libglib2.0-data           | 2.64.6-1\~ubuntu20.04.4           |
| libglvnd0                 | 1.3.2-1\~ubuntu0.20.04.2          |
| libglx-mesa0              | 21.2.6-0ubuntu0.1\~20.04.2        |
| libglx0                   | 1.3.2-1\~ubuntu0.20.04.2          |
| libgmp10                  | 2:6.2.0+dfsg-4                    |
| libgnutls30               | 3.6.13-2ubuntu1.6                 |
| libgomp1                  | 10.3.0-1ubuntu1\~20.04            |
| libgpg-error0             | 1.37-1                            |
| libgraphite2-3            | 1.3.13-11build1                   |
| libgssapi-krb5-2          | 1.17-6ubuntu4.1                   |
| libgssapi3-heimdal        | 7.7.0+dfsg-1ubuntu1               |
| libharfbuzz0b             | 2.6.4-1ubuntu4                    |
| libhcrypto4-heimdal       | 7.7.0+dfsg-1ubuntu1               |
| libheimbase1-heimdal      | 7.7.0+dfsg-1ubuntu1               |
| libheimntlm0-heimdal      | 7.7.0+dfsg-1ubuntu1               |
| libhogweed5               | 3.5.1+really3.5.1-2ubuntu0.2      |
| libhx509-5-heimdal        | 7.7.0+dfsg-1ubuntu1               |
| libicu-le-hb0             | 1.0.3+git180724-3build2           |
| libicu4j-4.4-java         | 4.4.2.2-3                         |
| libicu4j-java             | 62.1-2                            |
| libicu4j-java-doc         | 62.1-2                            |
| libicu66                  | 66.1-2ubuntu2.1                   |
| libidn2-0                 | 2.2.0-2                           |
| libisl22                  | 0.22.1-1                          |
| libitm1                   | 10.3.0-1ubuntu1\~20.04            |
| libjbig0                  | 2.1-3.1build1                     |
| libjpeg-turbo-progs       | 2.0.3-0ubuntu1.20.04.1            |
| libjpeg-turbo-test        | 2.0.3-0ubuntu1.20.04.1            |
| libjpeg-turbo8            | 2.0.3-0ubuntu1.20.04.1            |
| libjpeg-turbo8-dbg        | 2.0.3-0ubuntu1.20.04.1            |
| libjpeg-turbo8-dev        | 2.0.3-0ubuntu1.20.04.1            |
| libjpeg8                  | 8c-2ubuntu8                       |
| libk5crypto3              | 1.17-6ubuntu4.1                   |
| libkeyutils1              | 1.6-6ubuntu1.1                    |
| libkrb5-26-heimdal        | 7.7.0+dfsg-1ubuntu1               |
| libkrb5-3                 | 1.17-6ubuntu4.1                   |
| libkrb5support0           | 1.17-6ubuntu4.1                   |
| liblapack-dev             | 3.9.0-1build1                     |
| liblapack3                | 3.9.0-1build1                     |
| libldap-2.4-2             | 2.4.49+dfsg-2ubuntu1.9            |
| libldap-common            | 2.4.49+dfsg-2ubuntu1.9            |
| libllvm12                 | 1:12.0.0-3ubuntu1\~20.04.5        |
| liblsan0                  | 10.3.0-1ubuntu1\~20.04            |
| liblz4-1                  | 1.9.2-2ubuntu0.20.04.1            |
| liblzma-doc               | 5.2.4-1ubuntu1.1                  |
| liblzma5                  | 5.2.4-1ubuntu1.1                  |
| libmagic-mgc              | 1:5.38-4                          |
| libmagic1                 | 1:5.38-4                          |
| libmount1                 | 2.34-0.1ubuntu9.3                 |
| libmpc3                   | 1.1.0-1                           |
| libmpdec2                 | 2.4.2-3                           |
| libmpfr6                  | 4.0.2-1                           |
| libncurses6               | 6.2-0ubuntu2                      |
| libncursesw6              | 6.2-0ubuntu2                      |
| libnettle7                | 3.5.1+really3.5.1-2ubuntu0.2      |
| libnghttp2-14             | 1.40.0-1build1                    |
| libopenblas-dev           | 0.3.8+ds-1ubuntu0.20.04.1         |
| libopenblas-pthread-dev   | 0.3.8+ds-1ubuntu0.20.04.1         |
| libopenblas0              | 0.3.8+ds-1ubuntu0.20.04.1         |
| libopenblas0-pthread      | 0.3.8+ds-1ubuntu0.20.04.1         |
| libp11-kit0               | 0.23.20-1ubuntu0.1                |
| libpam-modules            | 1.3.1-5ubuntu4.3                  |
| libpam-modules-bin        | 1.3.1-5ubuntu4.3                  |
| libpam-runtime            | 1.3.1-5ubuntu4.3                  |
| libpam0g                  | 1.3.1-5ubuntu4.3                  |
| libpango-1.0-0            | 1.44.7-2ubuntu4                   |
| libpangocairo-1.0-0       | 1.44.7-2ubuntu4                   |
| libpangoft2-1.0-0         | 1.44.7-2ubuntu4                   |
| libpaper1                 | 1.1.28                            |
| libpciaccess0             | 0.16-0ubuntu1                     |
| libpcre2-16-0             | 10.34-7                           |
| libpcre2-32-0             | 10.34-7                           |
| libpcre2-8-0              | 10.34-7                           |
| libpcre2-posix2           | 10.34-7                           |
| libpcre3                  | 2:8.39-12ubuntu0.1                |
| libpixman-1-0             | 0.38.4-0ubuntu1                   |
| libpng16-16               | 1.6.37-2                          |
| libprocps8                | 2:3.3.16-1ubuntu2.3               |
| libpsl5                   | 0.21.0-1ubuntu1                   |
| libpython3-stdlib         | 3.8.2-0ubuntu2                    |
| libpython3.8-minimal      | 3.8.10-0ubuntu1\~20.04.4          |
| libpython3.8-stdlib       | 3.8.10-0ubuntu1\~20.04.4          |
| libquadmath0              | 10.3.0-1ubuntu1\~20.04            |
| libreadline8              | 8.0-4                             |
| libroken18-heimdal        | 7.7.0+dfsg-1ubuntu1               |
| librtmp1                  | 2.4+20151223.gitfa8646d.1-2build1 |
| libsasl2-2                | 2.1.27+dfsg-2ubuntu0.1            |
| libsasl2-modules-db       | 2.1.27+dfsg-2ubuntu0.1            |
| libseccomp2               | 2.5.1-1ubuntu1\~20.04.2           |
| libselinux1               | 3.0-1build2                       |
| libsemanage-common        | 3.0-1build2                       |
| libsemanage1              | 3.0-1build2                       |
| libsensors-config         | 1:3.6.0-2ubuntu1.1                |
| libsensors5               | 1:3.6.0-2ubuntu1.1                |
| libsepol1                 | 3.0-1ubuntu0.1                    |
| libsmartcols1             | 2.34-0.1ubuntu9.3                 |
| libsqlite3-0              | 3.31.1-4ubuntu0.3                 |
| libss2                    | 1.45.5-2ubuntu1                   |
| libssh-4                  | 0.9.3-2ubuntu2.2                  |
| libssl1.1                 | 1.1.1f-1ubuntu2.15                |
| libstdc++-9-dev           | 9.4.0-1ubuntu1\~20.04.1           |
| libstdc++6                | 10.3.0-1ubuntu1\~20.04            |
| libsystemd0               | 245.4-4ubuntu3.17                 |
| libtasn1-6                | 4.16.0-2                          |
| libthai-data              | 0.1.28-3                          |
| libthai0                  | 0.1.28-3                          |
| libtiff-doc               | 4.1.0+git191117-2ubuntu0.20.04.3  |
| libtiff-opengl            | 4.1.0+git191117-2ubuntu0.20.04.3  |
| libtiff-tools             | 4.1.0+git191117-2ubuntu0.20.04.3  |
| libtiff5                  | 4.1.0+git191117-2ubuntu0.20.04.3  |
| libtiffxx5                | 4.1.0+git191117-2ubuntu0.20.04.3  |
| libtinfo6                 | 6.2-0ubuntu2                      |
| libtsan0                  | 10.3.0-1ubuntu1\~20.04            |
| libturbojpeg              | 2.0.3-0ubuntu1.20.04.1            |
| libubsan1                 | 10.3.0-1ubuntu1\~20.04            |
| libudev1                  | 245.4-4ubuntu3.17                 |
| libunistring2             | 0.9.10-2                          |
| libuuid1                  | 2.34-0.1ubuntu9.3                 |
| libvulkan1                | 1.2.131.2-1                       |
| libwebp6                  | 0.6.1-2ubuntu0.20.04.1            |
| libwind0-heimdal          | 7.7.0+dfsg-1ubuntu1               |
| libx11-6                  | 2:1.6.9-2ubuntu1.2                |
| libx11-data               | 2:1.6.9-2ubuntu1.2                |
| libx11-xcb1               | 2:1.6.9-2ubuntu1.2                |
| libxau6                   | 1:1.0.9-0ubuntu1                  |
| libxaw7                   | 2:1.0.13-1                        |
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
| libxxf86vm1               | 1:1.1.4-1build1                   |
| libzstd1                  | 1.4.4+dfsg-3ubuntu0.1             |
| linux-libc-dev            | 5.4.0-121.137                     |
| locales                   | 2.31-0ubuntu9.9                   |
| login                     | 1:4.8.1-1ubuntu5.20.04.2          |
| logsave                   | 1.45.5-2ubuntu1                   |
| lsb-base                  | 11.1.0ubuntu2                     |
| lsb-release               | 11.1.0ubuntu2                     |
| make                      | 4.2.1-1.2                         |
| mawk                      | 1.3.4.20200120-2                  |
| mime-support              | 3.64ubuntu1                       |
| mount                     | 2.34-0.1ubuntu9.3                 |
| ncurses-base              | 6.2-0ubuntu2                      |
| ncurses-bin               | 6.2-0ubuntu2                      |
| netbase                   | 6.1                               |
| ocaml-base-nox            | 4.08.1-8                          |
| ocaml-nox                 | 4.08.1-8                          |
| openjdk-11-jre-headless   | 11.0.15+10-0ubuntu0.20.04.1       |
| openssl                   | 1.1.1f-1ubuntu2.15                |
| passwd                    | 1:4.8.1-1ubuntu5.20.04.2          |
| perl-base                 | 5.30.0-9ubuntu0.2                 |
| preview-latex-style       | 11.91-2ubuntu2                    |
| procps                    | 2:3.3.16-1ubuntu2.3               |
| python3                   | 3.8.2-0ubuntu2                    |
| python3-minimal           | 3.8.2-0ubuntu2                    |
| python3.8                 | 3.8.10-0ubuntu1\~20.04.4          |
| python3.8-minimal         | 3.8.10-0ubuntu1\~20.04.4          |
| readline-common           | 8.0-4                             |
| sed                       | 4.7-1                             |
| sensible-utils            | 0.0.12+nmu1                       |
| sysvinit-utils            | 2.96-2.1ubuntu1                   |
| tar                       | 1.30+dfsg-7ubuntu0.20.04.2        |
| tcl8.6                    | 8.6.10+dfsg-1                     |
| tex-common                | 6.13                              |
| tk8.6                     | 8.6.10-1                          |
| tzdata                    | 2022a-0ubuntu0.20.04              |
| ubuntu-keyring            | 2020.02.11.4                      |
| ucf                       | 3.0038+nmu1                       |
| unzip                     | 6.0-25ubuntu1                     |
| util-linux                | 2.34-0.1ubuntu9.3                 |
| x11-common                | 1:7.7+19ubuntu14                  |
| xfonts-utils              | 1:7.7+6                           |
| xz-utils                  | 5.2.4-1ubuntu1.1                  |
| zip                       | 3.0-11build1                      |
| zlib1g                    | 1:1.2.11.dfsg-2ubuntu1.3          |

### R packages

| package    | version |
|:-----------|:--------|
| docopt     | 0.7.1   |
| littler    | 0.3.15  |
| base       | 4.1.3   |
| boot       | 1.3-28  |
| class      | 7.3-20  |
| cluster    | 2.1.2   |
| codetools  | 0.2-18  |
| compiler   | 4.1.3   |
| datasets   | 4.1.3   |
| foreign    | 0.8-82  |
| graphics   | 4.1.3   |
| grDevices  | 4.1.3   |
| grid       | 4.1.3   |
| KernSmooth | 2.23-20 |
| lattice    | 0.20-45 |
| MASS       | 7.3-55  |
| Matrix     | 1.4-0   |
| methods    | 4.1.3   |
| mgcv       | 1.8-39  |
| nlme       | 3.1-155 |
| nnet       | 7.3-17  |
| parallel   | 4.1.3   |
| rpart      | 4.1.16  |
| spatial    | 7.3-15  |
| splines    | 4.1.3   |
| stats      | 4.1.3   |
| stats4     | 4.1.3   |
| survival   | 3.2-13  |
| tcltk      | 4.1.3   |
| tools      | 4.1.3   |
| utils      | 4.1.3   |
