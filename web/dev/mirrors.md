# Mirrors

Our [main repo server](https://repo.msys2.org/) is located in Germany and
contains the pacman databases and packages, matching source packages and
installers. The whole content of the mirror is regularly synced to multiple
mirrors across the world.

All these servers are registered with pacman under `/etc/pacman.d/mirrorlist.*`.
The first URL in those lists is the primary mirror, all others will be used as a
fallback. You can make another mirror the primary one by moving it to the top.

In case you have problems with a particular mirror please let us know by filing
an issue: https://github.com/msys2/msys2.github.io/issues

## Primary Server

| Name | URL | Note |
| -    | -   | -    |
| repo.msys2.org | [HTTPS](https://repo.msys2.org/) \| [RSYNC](rsync://repo.msys2.org/builds/) | primary |
| mirror.msys2.org | [HTTPS](https://mirror.msys2.org/) | geo redirection service for Tier 1 mirrors |

## Tier 1 Mirrors

**Requirements:** Reliable, 1GBit/s+ with enough free bandwidth, rsync server
support (\*), HTTPS support, synced at least once per day from the primary server.

**Map**: <https://mirror.msys2.org/?mirrorstats>

| Name | URLs  |  Note |
| -    | -     | -     |
| mirror.umd.edu | [HTTPS](https://mirror.umd.edu/msys2/) \| [RSYNC](rsync://mirror.umd.edu/msys2/) | [website](https://mirror.umd.edu/)|
| mirror.accum.se | [HTTPS](https://mirror.accum.se/mirror/msys2.org/) \| [RSYNC](rsync://mirror.accum.se/mirror/msys2.org/) | [issue](https://github.com/msys2/msys2.github.io/issues/323) |
| ftp.nluug.nl | [HTTPS](https://ftp.nluug.nl/pub/os/windows/msys2/builds/) \| [RSYNC](rsync://ftp.nluug.nl/msys2/builds/) | <ftp-admin@nluug.nl> |
| ftp2.osuosl.org | [HTTPS](https://ftp2.osuosl.org/pub/msys2/) \| [RSYNC](rsync://rsync2.osuosl.org/msys2/) | <hosting-request@osuosl.org> | |
| mirror.internet.asn.au | [HTTPS](https://mirror.internet.asn.au/pub/msys2/) \| [RSYNC](rsync://mirror.internet.asn.au/msys2/) |  <peering@ix.asn.au> |
| mirror.selfnet.de | [HTTPS](https://mirror.selfnet.de/msys2/) \| [RSYNC](rsync://mirror.selfnet.de/msys2/) | [admin](https://github.com/carrotIndustries) |
| mirror.yandex.ru | [HTTPS](https://mirror.yandex.ru/mirrors/msys2/) \| [RSYNC](rsync://mirror.yandex.ru/mirrors/msys2/) | - |
| mirrors.dotsrc.org | [HTTPS](https://mirrors.dotsrc.org/msys2/) \| [RSYNC](rsync://mirrors.dotsrc.org/msys2/) | <staff@dotsrc.org> |
| mirrors.tuna.tsinghua.edu.cn | [HTTPS](https://mirrors.tuna.tsinghua.edu.cn/msys2/) \| [RSYNC](rsync://mirrors.tuna.tsinghua.edu.cn/msys2/) | - |
| mirrors.ustc.edu.cn | [HTTPS](https://mirrors.ustc.edu.cn/msys2/) \| [RSYNC](rsync://rsync.mirrors.ustc.edu.cn/repo/msys2/) | <lug@ustc.edu.cn> |
| mirror.nju.edu.cn | [HTTPS](https://mirror.nju.edu.cn/msys2/) \| [RSYNC](rsync://mirror.nju.edu.cn/msys2/) | [issue](https://github.com/msys2/msys2.github.io/issues/155) |
| mirrors.bfsu.edu.cn | [HTTPS](https://mirrors.bfsu.edu.cn/msys2/) \| [RSYNC](rsync://mirrors.bfsu.edu.cn/msys2/) | [issue](https://github.com/msys2/MSYS2-packages/issues/2775) |
| mirror.clarkson.edu | [HTTPS](https://mirror.clarkson.edu/msys2/) \| [RSYNC](rsync://mirror.clarkson.edu/msys2/) | [issue](https://github.com/msys2/msys2.github.io/issues/185) |
| distrohub.kyiv.ua | [HTTPS](https://distrohub.kyiv.ua/msys2/) \| [RSYNC](rsync://distrohub.kyiv.ua/msys2/) | [website](https://distrohub.kyiv.ua) |
| mirror.archlinux.tw | [HTTPS](https://mirror.archlinux.tw/MSYS2/) \| [RSYNC](rsync://mirror.archlinux.tw/msys2/) | [issue](https://github.com/msys2/msys2.github.io/issues/396) |
| us.mirrors.cicku.me | [HTTPS](https://us.mirrors.cicku.me/msys2/) \| [RSYNC](rsync://us.dyi.ng/msys2/) | [issue](https://github.com/msys2/msys2.github.io/issues/410) |
| ca.mirrors.cicku.me | [HTTPS](https://ca.mirrors.cicku.me/msys2/) \| [RSYNC](rsync://us.dyi.ng/msys2/) | [issue](https://github.com/msys2/msys2.github.io/issues/410) |
| mirrors.qlu.edu.cn | [HTTPS](https://mirrors.qlu.edu.cn/msys2/) \| [RSYNC](rsync://mirrors.qlu.edu.cn/msys2/) | [issue](https://github.com/msys2/msys2.github.io/issues/422) |
| mirror.download.org | [HTTPS](https://mirror.download.org/msys2/) \| [RSYNC](rsync://mirror.download.org/msys2/) | [issue](https://github.com/msys2/msys2.github.io/issues/454) |
| msys2-mirror.crueter.xyz | [HTTPS](https://msys2-mirror.crueter.xyz/) \| [RSYNC](rsync://62.83.11.124/msys2/) | [issue](https://github.com/msys2/msys2.github.io/issues/445) |
| mirror.freedif.org | [HTTPS](https://mirror.freedif.org/msys2/) \| [RSYNC](rsync://mirror.freedif.org/msys2/) | [issue](https://github.com/msys2/msys2.github.io/issues/459) |

(\*) rsync is required by [mirrorbits](https://github.com/etix/mirrorbits), which we use to auto-redirect users to a local mirror via [mirror.msys2.org](https://mirror.msys2.org)

## Tier 2 Mirrors

**Requirements:** Synced regularly.

| Name | URLs  | Note    |
| -    | -     | -       |
| ftp.cc.uoc.gr | [HTTPS](https://ftp.cc.uoc.gr/mirrors/msys2/) | <mirrors@cc.uoc.gr> |
| mirrors.bit.edu.cn | [HTTPS](https://mirrors.bit.edu.cn/msys2/) | <webmaster@bitnp.net> |
| mirror.jmu.edu | [HTTPS](https://mirror.jmu.edu/pub/msys2/) | <mirrormaster@jmu.edu> |
| mirrors.piconets.webwerks.in | [HTTPS](https://mirrors.piconets.webwerks.in/msys2-mirror/) | <mirrors@piconets.com> |
| mirrors.sjtug.sjtu.edu.cn | [HTTPS](https://mirrors.sjtug.sjtu.edu.cn/msys2/) | |
| www2.futureware.at | [HTTPS](https://www2.futureware.at/~nickoe/msys2-mirror/) | [Nick Østergaard](mailto:oe.nick@gmail.com) |
| mirrors.aliyun.com | [HTTPS](https://mirrors.aliyun.com/msys2/) | <ali-yum@alibaba-inc.com> |
| mirror.iscas.ac.cn | [HTTPS](https://mirror.iscas.ac.cn/msys2/) | |
| mirrors.cloud.tencent.com | [HTTPS](https://mirrors.cloud.tencent.com/msys2/) | <petzhou@tencent.com> |
| download.nus.edu.sg | [HTTPS](https://download.nus.edu.sg/mirror/msys2/) | <download@nus.edu.sg> |
| repo.extreme-ix.org | [HTTPS](https://repo.extreme-ix.org/msys2/) \| [RSYNC](rsync://repo.extreme-ix.org/msys2/) | <sysadmin@x3me.net> |

## Adding a New Mirror

The repository size is ~725 GiB (see https://mirror.jmu.edu/ for current stats)
with the distribution of sizes like this:

```
  -1K: ~14000 files
-100K:  ~3200 files
  -1M:  ~5000 files
 -10M:  ~4000 files
-100M:  ~1000 files
  -1G:   ~200 files
 -10G:    ~20 files
```

You can use rsync to update your mirror using

```shell
rsync-ssl -rlptH --safe-links --delete-delay --delay-updates \
    rsync://repo.msys2.org/builds/ ./msys2
```

Our repository layout is compatible with Arch Linux, which means you can use the
following script to sync everything more frequently and efficiently:

https://gitlab.archlinux.org/archlinux/infrastructure/-/blob/master/roles/syncrepo/files/syncrepo-template.sh

```shell
source_url='rsync://repo.msys2.org/builds/'
lastupdate_url='https://repo.msys2.org/lastupdate'
```

Our rsync server has TLS/SSL support, so keep `tls=1` as is.

To register your mirror please open an issue here:
https://github.com/msys2/msys2.github.io/issues

In case you don't want your rsync server to be public you can allow only our mirrorbits server
to access it. Please allow the following IP addresses:

* IPv4: `88.99.69.85`
* IPv6: `2a01:4f8:10a:15ab::2`

## Mirrors + Caching

Our mirror-redirect-service requires that some of the files served via rsync and
HTTP are identical at all times, which would break if caching or a CDN is used
in front of the HTTP server. The result would be updates failing due to
mismatched signatures or updates alternating between old and new versions.

You can cache files if necessary, but the following glob patterns should never
be cached. This covers all important files that are not versioned:

```
**/*.db
**/*.db.*
**/*.files
**/*.files.*
**/lastsync
**/lastupdate
**/distrib/*-latest.*
```

## Admin TODO List

When adding/removing/updating mirrors:

* List all mirrors in https://github.com/msys2/MSYS2-packages/tree/master/pacman-mirrors
* List tier 1 mirrors in https://github.com/msys2/msys2-main-server/blob/main/services/mirrorbits/add_mirrors.sh
* Keep this page up-to-date
