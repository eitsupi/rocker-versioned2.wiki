cf66bc0cc989
================
2021-09-24 14:51:37 UTC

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

| name          | value                                                                                                                                                                                                                                                                                                                                   |
|:--------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ImageID       | `sha256:cf66bc0cc9891a8f8130b55df47dcb233b1524ddf73bcbfde615f29ebc561a79`                                                                                                                                                                                                                                                               |
| RepoTags      | `rocker/shiny:4.0`, `rocker/shiny:4.0.5`                                                                                                                                                                                                                                                                                                |
| RepoDigests   | `rocker/shiny@sha256:c80faec93eaca29a35706e830d9ed4ba8fb9a238535127a148f7b06fda6037c9`                                                                                                                                                                                                                                                  |
| ImageSource   | <https://github.com/rocker-org/rocker-versioned2>                                                                                                                                                                                                                                                                                       |
| ImageRevision | 30fca60a9241fc1e3abc8ec9f16d4639f4343f29                                                                                                                                                                                                                                                                                                |
| CreatedTime   | 2021-08-20T02:56:54.944823715Z                                                                                                                                                                                                                                                                                                          |
| Size          | 1,388MB                                                                                                                                                                                                                                                                                                                                 |
| Env           | PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin, R\_VERSION=4.0.5, TERM=xterm, LC\_ALL=en\_US.UTF-8, LANG=en\_US.UTF-8, R\_HOME=/usr/local/lib/R, CRAN=<https://packagemanager.rstudio.com/cran/__linux__/focal/2021-05-17>, TZ=Etc/UTC, S6\_VERSION=v2.1.0.2, SHINY\_SERVER\_VERSION=latest, PANDOC\_VERSION=default |

</div>

You can install this image with a command with a RepoDigests, like the
following:

``` shell
docker pull rocker/shiny@sha256:c80faec93eaca29a35706e830d9ed4ba8fb9a238535127a148f7b06fda6037c9
```

## Installed packages

### apt packages

<div class="kable-table">

| package                      | version                           |
|:-----------------------------|:----------------------------------|
| adduser                      | 3.118ubuntu2                      |
| apt                          | 2.0.6                             |
| base-files                   | 11ubuntu5.3                       |
| base-passwd                  | 3.5.47                            |
| bash                         | 5.0-6ubuntu1.1                    |
| bash-completion              | 1:2.10-1ubuntu1                   |
| binutils                     | 2.34-6ubuntu1.1                   |
| binutils-common              | 2.34-6ubuntu1.1                   |
| binutils-x86-64-linux-gnu    | 2.34-6ubuntu1.1                   |
| bsdutils                     | 1:2.34-0.1ubuntu9.1               |
| bzip2                        | 1.0.8-2                           |
| ca-certificates              | 20210119\~20.04.1                 |
| ca-certificates-java         | 20190405ubuntu1                   |
| coreutils                    | 8.30-3ubuntu2                     |
| cpp                          | 4:9.3.0-1ubuntu2                  |
| cpp-9                        | 9.3.0-17ubuntu1\~20.04            |
| dash                         | 0.5.10.2-6                        |
| debconf                      | 1.5.73                            |
| debianutils                  | 4.9.1                             |
| diffutils                    | 1:3.7-3                           |
| dirmngr                      | 2.2.19-3ubuntu2.1                 |
| distro-info-data             | 0.43ubuntu1.6                     |
| dpkg                         | 1.19.7ubuntu3                     |
| e2fsprogs                    | 1.45.5-2ubuntu1                   |
| fdisk                        | 2.34-0.1ubuntu9.1                 |
| file                         | 1:5.38-4                          |
| findutils                    | 4.7.0-1ubuntu1                    |
| fontconfig                   | 2.13.1-2ubuntu3                   |
| fontconfig-config            | 2.13.1-2ubuntu3                   |
| fonts-dejavu-core            | 2.37-1                            |
| fonts-lmodern                | 2.004.5-6                         |
| fonts-texgyre                | 20180621-3                        |
| freeglut3                    | 2.8.1-3                           |
| g++                          | 4:9.3.0-1ubuntu2                  |
| g++-9                        | 9.3.0-17ubuntu1\~20.04            |
| gcc                          | 4:9.3.0-1ubuntu2                  |
| gcc-10-base                  | 10.3.0-1ubuntu1\~20.04            |
| gcc-9                        | 9.3.0-17ubuntu1\~20.04            |
| gcc-9-base                   | 9.3.0-17ubuntu1\~20.04            |
| gdebi-core                   | 0.9.5.7+nmu3                      |
| gfortran                     | 4:9.3.0-1ubuntu2                  |
| gfortran-9                   | 9.3.0-17ubuntu1\~20.04            |
| gpg-agent                    | 2.2.19-3ubuntu2.1                 |
| gpgv                         | 2.2.19-3ubuntu2.1                 |
| grep                         | 3.4-1                             |
| gsfonts                      | 1:8.11+urwcyr1.0.7\~pre44-4.4     |
| gzip                         | 1.10-0ubuntu4                     |
| hostname                     | 3.23                              |
| init-system-helpers          | 1.57                              |
| java-common                  | 0.72                              |
| libacl1                      | 2.2.53-6                          |
| libapt-pkg6.0                | 2.0.6                             |
| libasan5                     | 9.3.0-17ubuntu1\~20.04            |
| libasn1-8-heimdal            | 7.7.0+dfsg-1ubuntu1               |
| libatomic1                   | 10.3.0-1ubuntu1\~20.04            |
| libattr1                     | 1:2.4.48-5                        |
| libaudit-common              | 1:2.8.5-2ubuntu6                  |
| libaudit1                    | 1:2.8.5-2ubuntu6                  |
| libbinutils                  | 2.34-6ubuntu1.1                   |
| libblas-dev                  | 3.9.0-1build1                     |
| libblas3                     | 3.9.0-1build1                     |
| libblkid-dev                 | 2.34-0.1ubuntu9.1                 |
| libblkid1                    | 2.34-0.1ubuntu9.1                 |
| libbrotli1                   | 1.0.7-6ubuntu0.1                  |
| libbsd0                      | 0.10.0-1                          |
| libbz2-1.0                   | 1.0.8-2                           |
| libbz2-ocaml                 | 0.6.0-10build1                    |
| libc-bin                     | 2.31-0ubuntu9.2                   |
| libc-dev-bin                 | 2.31-0ubuntu9.2                   |
| libc6                        | 2.31-0ubuntu9.2                   |
| libc6-dev                    | 2.31-0ubuntu9.2                   |
| libcairo-gobject2            | 1.16.0-4ubuntu1                   |
| libcairo-script-interpreter2 | 1.16.0-4ubuntu1                   |
| libcairo2                    | 1.16.0-4ubuntu1                   |
| libcairo2-dev                | 1.16.0-4ubuntu1                   |
| libcap-ng0                   | 0.7.9-2.1build1                   |
| libcc1-0                     | 10.3.0-1ubuntu1\~20.04            |
| libcom-err2                  | 1.45.5-2ubuntu1                   |
| libcrypt-dev                 | 1:4.4.10-10ubuntu4                |
| libcrypt1                    | 1:4.4.10-10ubuntu4                |
| libctf-nobfd0                | 2.34-6ubuntu1.1                   |
| libctf0                      | 2.34-6ubuntu1.1                   |
| libcurl3-gnutls              | 7.68.0-1ubuntu2.6                 |
| libcurl4                     | 7.68.0-1ubuntu2.6                 |
| libcurl4-gnutls-dev          | 7.68.0-1ubuntu2.6                 |
| libdatrie1                   | 0.2.12-3                          |
| libdb5.3                     | 5.3.28+dfsg1-0.6ubuntu2           |
| libdebconfclient0            | 0.251ubuntu1                      |
| libdpkg-perl                 | 1.19.7ubuntu3                     |
| libdrm-amdgpu1               | 2.4.105-3\~20.04.1                |
| libdrm-common                | 2.4.105-3\~20.04.1                |
| libdrm-intel1                | 2.4.105-3\~20.04.1                |
| libdrm-nouveau2              | 2.4.105-3\~20.04.1                |
| libdrm-radeon1               | 2.4.105-3\~20.04.1                |
| libdrm2                      | 2.4.105-3\~20.04.1                |
| libedit2                     | 3.1-20191231-1                    |
| libelf1                      | 0.176-1.1build1                   |
| libexpat1                    | 2.2.9-1build1                     |
| libexpat1-dev                | 2.2.9-1build1                     |
| libext2fs2                   | 1.45.5-2ubuntu1                   |
| libfakeroot                  | 1.24-1                            |
| libfdisk1                    | 2.34-0.1ubuntu9.1                 |
| libffi-dev                   | 3.3-4                             |
| libffi7                      | 3.3-4                             |
| libfindlib-ocaml             | 1.8.1-1build3                     |
| libfontconfig1               | 2.13.1-2ubuntu3                   |
| libfontconfig1-dev           | 2.13.1-2ubuntu3                   |
| libfreetype-dev              | 2.10.1-2ubuntu0.1                 |
| libfreetype6                 | 2.10.1-2ubuntu0.1                 |
| libfreetype6-dev             | 2.10.1-2ubuntu0.1                 |
| libfribidi0                  | 1.0.8-2                           |
| libgcc-9-dev                 | 9.3.0-17ubuntu1\~20.04            |
| libgcc-s1                    | 10.3.0-1ubuntu1\~20.04            |
| libgcrypt20                  | 1.8.5-5ubuntu1                    |
| libgdbm-compat4              | 1.18.1-5                          |
| libgdbm6                     | 1.18.1-5                          |
| libgfortran-9-dev            | 9.3.0-17ubuntu1\~20.04            |
| libgfortran5                 | 10.3.0-1ubuntu1\~20.04            |
| libgl1                       | 1.3.2-1\~ubuntu0.20.04.1          |
| libgl1-mesa-dri              | 21.0.3-0ubuntu0.3\~20.04.1        |
| libgl1-mesa-glx              | 21.0.3-0ubuntu0.3\~20.04.1        |
| libglapi-mesa                | 21.0.3-0ubuntu0.3\~20.04.1        |
| libglib2.0-0                 | 2.64.6-1\~ubuntu20.04.4           |
| libglib2.0-bin               | 2.64.6-1\~ubuntu20.04.4           |
| libglib2.0-data              | 2.64.6-1\~ubuntu20.04.4           |
| libglib2.0-dev               | 2.64.6-1\~ubuntu20.04.4           |
| libglib2.0-dev-bin           | 2.64.6-1\~ubuntu20.04.4           |
| libglvnd0                    | 1.3.2-1\~ubuntu0.20.04.1          |
| libglx-mesa0                 | 21.0.3-0ubuntu0.3\~20.04.1        |
| libglx0                      | 1.3.2-1\~ubuntu0.20.04.1          |
| libgmp10                     | 2:6.2.0+dfsg-4                    |
| libgnutls30                  | 3.6.13-2ubuntu1.3                 |
| libgomp1                     | 10.3.0-1ubuntu1\~20.04            |
| libgpg-error0                | 1.37-1                            |
| libgraphite2-3               | 1.3.13-11build1                   |
| libgssapi-krb5-2             | 1.17-6ubuntu4.1                   |
| libgssapi3-heimdal           | 7.7.0+dfsg-1ubuntu1               |
| libharfbuzz0b                | 2.6.4-1ubuntu4                    |
| libhcrypto4-heimdal          | 7.7.0+dfsg-1ubuntu1               |
| libheimbase1-heimdal         | 7.7.0+dfsg-1ubuntu1               |
| libheimntlm0-heimdal         | 7.7.0+dfsg-1ubuntu1               |
| libhogweed5                  | 3.5.1+really3.5.1-2ubuntu0.2      |
| libhx509-5-heimdal           | 7.7.0+dfsg-1ubuntu1               |
| libice-dev                   | 2:1.0.10-0ubuntu1                 |
| libice6                      | 2:1.0.10-0ubuntu1                 |
| libicu-le-hb0                | 1.0.3+git180724-3build2           |
| libicu4j-4.4-java            | 4.4.2.2-3                         |
| libicu4j-java                | 62.1-2                            |
| libicu4j-java-doc            | 62.1-2                            |
| libicu66                     | 66.1-2ubuntu2                     |
| libidn2-0                    | 2.2.0-2                           |
| libisl22                     | 0.22.1-1                          |
| libitm1                      | 10.3.0-1ubuntu1\~20.04            |
| libjbig0                     | 2.1-3.1build1                     |
| libjpeg-turbo-progs          | 2.0.3-0ubuntu1.20.04.1            |
| libjpeg-turbo-test           | 2.0.3-0ubuntu1.20.04.1            |
| libjpeg-turbo8               | 2.0.3-0ubuntu1.20.04.1            |
| libjpeg-turbo8-dbg           | 2.0.3-0ubuntu1.20.04.1            |
| libjpeg-turbo8-dev           | 2.0.3-0ubuntu1.20.04.1            |
| libjpeg8                     | 8c-2ubuntu8                       |
| libk5crypto3                 | 1.17-6ubuntu4.1                   |
| libkeyutils1                 | 1.6-6ubuntu1                      |
| libkrb5-26-heimdal           | 7.7.0+dfsg-1ubuntu1               |
| libkrb5-3                    | 1.17-6ubuntu4.1                   |
| libkrb5support0              | 1.17-6ubuntu4.1                   |
| libldap-2.4-2                | 2.4.49+dfsg-2ubuntu1.8            |
| libldap-common               | 2.4.49+dfsg-2ubuntu1.8            |
| libllvm12                    | 1:12.0.0-3ubuntu1\~20.04.3        |
| liblsan0                     | 10.3.0-1ubuntu1\~20.04            |
| liblz4-1                     | 1.9.2-2ubuntu0.20.04.1            |
| liblzma-doc                  | 5.2.4-1ubuntu1                    |
| liblzma5                     | 5.2.4-1ubuntu1                    |
| liblzo2-2                    | 2.10-2                            |
| libmagic-mgc                 | 1:5.38-4                          |
| libmagic1                    | 1:5.38-4                          |
| libmount-dev                 | 2.34-0.1ubuntu9.1                 |
| libmount1                    | 2.34-0.1ubuntu9.1                 |
| libmpc3                      | 1.1.0-1                           |
| libmpdec2                    | 2.4.2-3                           |
| libmpfr6                     | 4.0.2-1                           |
| libncurses6                  | 6.2-0ubuntu2                      |
| libncursesw6                 | 6.2-0ubuntu2                      |
| libnettle7                   | 3.5.1+really3.5.1-2ubuntu0.2      |
| libnghttp2-14                | 1.40.0-1build1                    |
| libopenblas-dev              | 0.3.8+ds-1ubuntu0.20.04.1         |
| libopenblas-pthread-dev      | 0.3.8+ds-1ubuntu0.20.04.1         |
| libopenblas0                 | 0.3.8+ds-1ubuntu0.20.04.1         |
| libopenblas0-pthread         | 0.3.8+ds-1ubuntu0.20.04.1         |
| libp11-kit0                  | 0.23.20-1ubuntu0.1                |
| libpam-modules               | 1.3.1-5ubuntu4.2                  |
| libpam-modules-bin           | 1.3.1-5ubuntu4.2                  |
| libpam-runtime               | 1.3.1-5ubuntu4.2                  |
| libpam0g                     | 1.3.1-5ubuntu4.2                  |
| libpango-1.0-0               | 1.44.7-2ubuntu4                   |
| libpangocairo-1.0-0          | 1.44.7-2ubuntu4                   |
| libpangoft2-1.0-0            | 1.44.7-2ubuntu4                   |
| libpaper1                    | 1.1.28                            |
| libpciaccess0                | 0.16-0ubuntu1                     |
| libpcre16-3                  | 2:8.39-12build1                   |
| libpcre2-16-0                | 10.34-7                           |
| libpcre2-32-0                | 10.34-7                           |
| libpcre2-8-0                 | 10.34-7                           |
| libpcre2-dev                 | 10.34-7                           |
| libpcre2-posix2              | 10.34-7                           |
| libpcre3                     | 2:8.39-12build1                   |
| libpcre3-dev                 | 2:8.39-12build1                   |
| libpcre32-3                  | 2:8.39-12build1                   |
| libpcrecpp0v5                | 2:8.39-12build1                   |
| libperl5.30                  | 5.30.0-9ubuntu0.2                 |
| libpixman-1-0                | 0.38.4-0ubuntu1                   |
| libpixman-1-dev              | 0.38.4-0ubuntu1                   |
| libpng-dev                   | 1.6.37-2                          |
| libpng16-16                  | 1.6.37-2                          |
| libprocps8                   | 2:3.3.16-1ubuntu2.2               |
| libpsl5                      | 0.21.0-1ubuntu1                   |
| libpthread-stubs0-dev        | 0.4-1                             |
| libpython3-stdlib            | 3.8.2-0ubuntu2                    |
| libpython3.8-minimal         | 3.8.10-0ubuntu1\~20.04            |
| libpython3.8-stdlib          | 3.8.10-0ubuntu1\~20.04            |
| libquadmath0                 | 10.3.0-1ubuntu1\~20.04            |
| libreadline8                 | 8.0-4                             |
| libroken18-heimdal           | 7.7.0+dfsg-1ubuntu1               |
| librtmp1                     | 2.4+20151223.gitfa8646d.1-2build1 |
| libsasl2-2                   | 2.1.27+dfsg-2                     |
| libsasl2-modules-db          | 2.1.27+dfsg-2                     |
| libseccomp2                  | 2.5.1-1ubuntu1\~20.04.1           |
| libselinux1                  | 3.0-1build2                       |
| libselinux1-dev              | 3.0-1build2                       |
| libsemanage-common           | 3.0-1build2                       |
| libsemanage1                 | 3.0-1build2                       |
| libsensors-config            | 1:3.6.0-2ubuntu1                  |
| libsensors5                  | 1:3.6.0-2ubuntu1                  |
| libsepol1                    | 3.0-1                             |
| libsepol1-dev                | 3.0-1                             |
| libsm-dev                    | 2:1.2.3-1                         |
| libsm6                       | 2:1.2.3-1                         |
| libsmartcols1                | 2.34-0.1ubuntu9.1                 |
| libsqlite3-0                 | 3.31.1-4ubuntu0.2                 |
| libss2                       | 1.45.5-2ubuntu1                   |
| libssh-4                     | 0.9.3-2ubuntu2.1                  |
| libssl1.1                    | 1.1.1f-1ubuntu2.5                 |
| libstdc++-9-dev              | 9.3.0-17ubuntu1\~20.04            |
| libstdc++6                   | 10.3.0-1ubuntu1\~20.04            |
| libsystemd0                  | 245.4-4ubuntu3.11                 |
| libtasn1-6                   | 4.16.0-2                          |
| libthai-data                 | 0.1.28-3                          |
| libthai0                     | 0.1.28-3                          |
| libtiff-doc                  | 4.1.0+git191117-2ubuntu0.20.04.1  |
| libtiff-opengl               | 4.1.0+git191117-2ubuntu0.20.04.1  |
| libtiff-tools                | 4.1.0+git191117-2ubuntu0.20.04.1  |
| libtiff5                     | 4.1.0+git191117-2ubuntu0.20.04.1  |
| libtiffxx5                   | 4.1.0+git191117-2ubuntu0.20.04.1  |
| libtinfo6                    | 6.2-0ubuntu2                      |
| libtsan0                     | 10.3.0-1ubuntu1\~20.04            |
| libturbojpeg                 | 2.0.3-0ubuntu1.20.04.1            |
| libubsan1                    | 10.3.0-1ubuntu1\~20.04            |
| libudev1                     | 245.4-4ubuntu3.11                 |
| libunistring2                | 0.9.10-2                          |
| libuuid1                     | 2.34-0.1ubuntu9.1                 |
| libvulkan1                   | 1.2.131.2-1                       |
| libwebp6                     | 0.6.1-2ubuntu0.20.04.1            |
| libwind0-heimdal             | 7.7.0+dfsg-1ubuntu1               |
| libx11-6                     | 2:1.6.9-2ubuntu1.2                |
| libx11-data                  | 2:1.6.9-2ubuntu1.2                |
| libx11-dev                   | 2:1.6.9-2ubuntu1.2                |
| libx11-xcb1                  | 2:1.6.9-2ubuntu1.2                |
| libxau-dev                   | 1:1.0.9-0ubuntu1                  |
| libxau6                      | 1:1.0.9-0ubuntu1                  |
| libxaw7                      | 2:1.0.13-1                        |
| libxcb-dri2-0                | 1.14-2                            |
| libxcb-dri3-0                | 1.14-2                            |
| libxcb-glx0                  | 1.14-2                            |
| libxcb-present0              | 1.14-2                            |
| libxcb-render0               | 1.14-2                            |
| libxcb-render0-dev           | 1.14-2                            |
| libxcb-shm0                  | 1.14-2                            |
| libxcb-shm0-dev              | 1.14-2                            |
| libxcb-sync1                 | 1.14-2                            |
| libxcb-xfixes0               | 1.14-2                            |
| libxcb1                      | 1.14-2                            |
| libxcb1-dev                  | 1.14-2                            |
| libxdmcp-dev                 | 1:1.1.3-0ubuntu1                  |
| libxdmcp6                    | 1:1.1.3-0ubuntu1                  |
| libxext-dev                  | 2:1.3.4-0ubuntu1                  |
| libxext6                     | 2:1.3.4-0ubuntu1                  |
| libxfixes3                   | 1:5.0.3-2                         |
| libxi6                       | 2:1.7.10-0ubuntu1                 |
| libxrender-dev               | 1:0.9.10-1                        |
| libxrender1                  | 1:0.9.10-1                        |
| libxshmfence1                | 1.3-1                             |
| libxt-dev                    | 1:1.1.5-1                         |
| libxt6                       | 1:1.1.5-1                         |
| libxxf86vm1                  | 1:1.1.4-1build1                   |
| libzstd1                     | 1.4.4+dfsg-3ubuntu0.1             |
| linux-libc-dev               | 5.4.0-81.91                       |
| locales                      | 2.31-0ubuntu9.2                   |
| login                        | 1:4.8.1-1ubuntu5.20.04            |
| logsave                      | 1.45.5-2ubuntu1                   |
| lsb-base                     | 11.1.0ubuntu2                     |
| lsb-release                  | 11.1.0ubuntu2                     |
| make                         | 4.2.1-1.2                         |
| mawk                         | 1.3.4.20200120-2                  |
| mime-support                 | 3.64ubuntu1                       |
| mount                        | 2.34-0.1ubuntu9.1                 |
| ncurses-base                 | 6.2-0ubuntu2                      |
| ncurses-bin                  | 6.2-0ubuntu2                      |
| netbase                      | 6.1                               |
| ocaml-base-nox               | 4.08.1-8                          |
| ocaml-nox                    | 4.08.1-8                          |
| openjdk-11-jre-headless      | 11.0.11+9-0ubuntu2\~20.04         |
| openssl                      | 1.1.1f-1ubuntu2.5                 |
| pandoc                       | 2.14.1-1                          |
| passwd                       | 1:4.8.1-1ubuntu5.20.04            |
| perl                         | 5.30.0-9ubuntu0.2                 |
| perl-base                    | 5.30.0-9ubuntu0.2                 |
| perl-modules-5.30            | 5.30.0-9ubuntu0.2                 |
| pkg-config                   | 0.29.1-0ubuntu4                   |
| preview-latex-style          | 11.91-2ubuntu2                    |
| procps                       | 2:3.3.16-1ubuntu2.2               |
| python-apt-common            | 2.0.0ubuntu0.20.04.5              |
| python3                      | 3.8.2-0ubuntu2                    |
| python3-apt                  | 2.0.0ubuntu0.20.04.5              |
| python3-chardet              | 3.0.4-4build1                     |
| python3-debian               | 0.1.36ubuntu1                     |
| python3-distutils            | 3.8.10-0ubuntu1\~20.04            |
| python3-lib2to3              | 3.8.10-0ubuntu1\~20.04            |
| python3-minimal              | 3.8.2-0ubuntu2                    |
| python3-pkg-resources        | 45.2.0-1                          |
| python3-six                  | 1.14.0-2                          |
| python3.8                    | 3.8.10-0ubuntu1\~20.04            |
| python3.8-minimal            | 3.8.10-0ubuntu1\~20.04            |
| readline-common              | 8.0-4                             |
| sed                          | 4.7-1                             |
| sensible-utils               | 0.0.12+nmu1                       |
| shiny-server                 | 1.5.17.965                        |
| sudo                         | 1.8.31-1ubuntu1.2                 |
| sysvinit-utils               | 2.96-2.1ubuntu1                   |
| tar                          | 1.30+dfsg-7ubuntu0.20.04.1        |
| tcl8.6                       | 8.6.10+dfsg-1                     |
| tex-common                   | 6.13                              |
| tk8.6                        | 8.6.10-1                          |
| tzdata                       | 2021a-0ubuntu0.20.04              |
| ubuntu-keyring               | 2020.02.11.4                      |
| ucf                          | 3.0038+nmu1                       |
| unzip                        | 6.0-25ubuntu1                     |
| util-linux                   | 2.34-0.1ubuntu9.1                 |
| uuid-dev                     | 2.34-0.1ubuntu9.1                 |
| wget                         | 1.20.3-1ubuntu1                   |
| x11-common                   | 1:7.7+19ubuntu14                  |
| x11proto-core-dev            | 2019.2-1ubuntu1                   |
| x11proto-dev                 | 2019.2-1ubuntu1                   |
| x11proto-xext-dev            | 2019.2-1ubuntu1                   |
| xfonts-utils                 | 1:7.7+6                           |
| xorg-sgml-doctools           | 1:1.11-1                          |
| xtail                        | 2.1-6                             |
| xtrans-dev                   | 1.4.0-1                           |
| xz-utils                     | 5.2.4-1ubuntu1                    |
| zip                          | 3.0-11build1                      |
| zlib1g                       | 1:1.2.11.dfsg-2ubuntu1.2          |
| zlib1g-dev                   | 1:1.2.11.dfsg-2ubuntu1.2          |

</div>

### R packages

<div class="kable-table">

| package     | version  |
|:------------|:---------|
| base64enc   | 0.1-3    |
| bslib       | 0.2.5    |
| cachem      | 1.0.5    |
| commonmark  | 1.7      |
| crayon      | 1.4.1    |
| digest      | 0.6.27   |
| docopt      | 0.7.1    |
| ellipsis    | 0.3.2    |
| evaluate    | 0.14     |
| fastmap     | 1.1.0    |
| fs          | 1.5.0    |
| glue        | 1.4.2    |
| highr       | 0.9      |
| htmltools   | 0.5.1.1  |
| httpuv      | 1.6.1    |
| jquerylib   | 0.1.4    |
| jsonlite    | 1.7.2    |
| knitr       | 1.33     |
| later       | 1.2.0    |
| lifecycle   | 1.0.0    |
| littler     | 0.3.12   |
| magrittr    | 2.0.1    |
| markdown    | 1.1      |
| mime        | 0.10     |
| promises    | 1.2.0.1  |
| R6          | 2.5.0    |
| rappdirs    | 0.3.3    |
| Rcpp        | 1.0.6    |
| rlang       | 0.4.11   |
| rmarkdown   | 2.8      |
| sass        | 0.4.0    |
| shiny       | 1.6.0    |
| sourcetools | 0.1.7    |
| stringi     | 1.6.1    |
| stringr     | 1.4.0    |
| tinytex     | 0.31     |
| withr       | 2.4.2    |
| xfun        | 0.23     |
| xtable      | 1.8-4    |
| yaml        | 2.2.1    |
| base        | 4.0.5    |
| boot        | 1.3-27   |
| class       | 7.3-18   |
| cluster     | 2.1.1    |
| codetools   | 0.2-18   |
| compiler    | 4.0.5    |
| datasets    | 4.0.5    |
| foreign     | 0.8-81   |
| graphics    | 4.0.5    |
| grDevices   | 4.0.5    |
| grid        | 4.0.5    |
| KernSmooth  | 2.23-18  |
| lattice     | 0.20-41  |
| MASS        | 7.3-53.1 |
| Matrix      | 1.3-2    |
| methods     | 4.0.5    |
| mgcv        | 1.8-34   |
| nlme        | 3.1-152  |
| nnet        | 7.3-15   |
| parallel    | 4.0.5    |
| rpart       | 4.1-15   |
| spatial     | 7.3-13   |
| splines     | 4.0.5    |
| stats       | 4.0.5    |
| stats4      | 4.0.5    |
| survival    | 3.2-10   |
| tcltk       | 4.0.5    |
| tools       | 4.0.5    |
| utils       | 4.0.5    |

</div>

### Python3 pip packages
