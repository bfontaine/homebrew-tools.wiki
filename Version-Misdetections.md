The goal of this page is to list all version misdetections and then make a pull request to fix most of them.

* `http://ftpmirror.gnu.org/gettext/gettext-tools-0.13.1.bin.woe32.zip` -> `32` instead of `0.13.1`
* `http://ftpmirror.gnu.org/gsasl/gsasl-1.8.0-x86-kfw322.zip` -> `322` instead of `1.8.0`
* `http://ftpmirror.gnu.org/mtools/mtools-4.0.10-1.x86_64.rpm` -> `86.64` instead of `4.0.10-1`
* `http://ftpmirror.gnu.org/unrtf/unrtf_0.20.4-1.tar.gz` -> `1` instead of `0.20.4-1`
* `http://ftpmirror.gnu.org/gettext/gettext-tools-0.13.1.bin.woe32.zip` -> `32` instead of `0.13.1`
* `https://github.com/IDPF/epubcheck/archive/v4.0.0-alpha8.tar.gz` -> `4.0` instead of `4.0.0-alpha8`
* `https://github.com/fail2ban/fail2ban/archive/debian/0.9.1+git44-gd65c4f8-1.tar.gz` -> `0.9` instead of `0.9.1+git44-gd65c4f8-1`

## Wontfix

These are probably un-fixable.

* `http://ftpmirror.gnu.org/mailutils/mailutils-2.2.tar.lzma` -> `2.2.tar` instead of `2.2` (this is an issue with `Pathname#stem`, fixing this would mean adding support for LZMA)

## Unknown Versions

* `http://ftpmirror.gnu.org/libcdio/libcdio-paranoia-10.2+0.93+1.tar.gz` -> `1` instead of ???