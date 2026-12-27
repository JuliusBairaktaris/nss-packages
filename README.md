# NSS packages for OpenWrt on IPQ807x and IPQ60xx

nss-packages is an OpenWrt package feed for the NSS cores of Qualcomm IPQ807x and IPQ60xx routers. Its `ppe-nss` branch carries the NSS firmware that [openwrt-ppe-nss](https://github.com/JuliusBairaktaris/openwrt-ppe-nss) needs for its Wi-Fi offload.

To run a router with NSS offload, you do not need this feed: the images on [ppenss.github.io](https://ppenss.github.io/) contain the firmware. You need it to build the `ppe-nss` branch of openwrt-ppe-nss yourself.

## Which branch?

| Branch | Packages | Use it with |
|---|---|---|
| `ppe-nss` | `nss-firmware` | [openwrt-ppe-nss](https://github.com/JuliusBairaktaris/openwrt-ppe-nss), branch `ppe-nss`, on Linux 7.3 |
| `edma-nss` | `nss-firmware`, `qca-nss-drv`, `qca-nss-ecm`, `qca-nss-clients`, `nss-userspace-oss`, `sqm-scripts-nss` | the archived `nss-edma-rework` branch of openwrt-ppe-nss, on Linux 6.18; the packages also build for 7.3 |

The `ppe-wifi-offload` branch of openwrt-ppe-nss has no NSS and does not use this feed.

On `ppe-nss` the kernel does the work of the vendor packages. `nss-wifi-drv`, which is in openwrt-ppe-nss, boots the firmware and offloads Wi-Fi. The PPE in the switch forwards wired traffic through the nftables flowtable, switchdev and tc.

## Use the feed

Add it to `feeds.conf` in the OpenWrt tree:

```sh
echo "src-git nss https://github.com/JuliusBairaktaris/nss-packages.git;ppe-nss" >> feeds.conf
./scripts/feeds update nss && ./scripts/feeds install -a -p nss
```

`kmod-nss-wifi-drv` selects `nss-firmware` with the files for the SoC. The [build steps](https://github.com/JuliusBairaktaris/openwrt-ppe-nss#build) of openwrt-ppe-nss cover the rest.

## NSS firmware versions

The package installs both firmware lines, and the router boots 12.5.

| Version | Use |
|---|---|
| 12.5 release 210 | The default |
| 11.4.0.5 release 6 | 802.11s mesh. Newer lines refuse a mesh interface |

Switch on the router with:

```sh
uci set nss-wifi.general.firmware='11.4'; uci commit nss-wifi; reboot
```

The firmware comes from [qosmio/qca-sdk-nss-fw](https://github.com/qosmio/qca-sdk-nss-fw) and keeps its own license.

## The archived `edma-nss` branch

It holds the vendor NSS stack on OpenWrt's `qca_edma` and `qca_ppe` drivers in place of `qca-nss-dp` and `qca-ssdk`. No image is built from it any more.

| Package | Source | Version |
|---|---|---|
| `qca-nss-drv` | [lklm/nss-drv](https://git.codelinaro.org/clo/qsdk/oss/lklm/nss-drv) | `win.nss.1.0.r39`, `705629d` |
| `qca-nss-ecm` | [lklm/qca-nss-ecm](https://git.codelinaro.org/clo/qsdk/oss/lklm/qca-nss-ecm) | `win.nss.1.0.r39`, `7894b76` |
| `qca-nss-clients` | [lklm/nss-clients](https://git.codelinaro.org/clo/qsdk/oss/lklm/nss-clients) | `NHSS.QSDK.12.5.5`, `51be82d` |
| `nss-userspace-oss` | [nss-userspace](https://git.codelinaro.org/clo/qsdk/oss/nss-userspace) | `win.nss.1.0.r39`, `dc142b3` |
| `sqm-scripts-nss` | local | `nss-edma.qos` for SQM |

To move a router from an `edma-nss` image to `ppe-nss`, follow [Migrating from edma-nss](https://github.com/JuliusBairaktaris/openwrt-ppe-nss/wiki/Migrating-from-edma-nss).

## Acknowledgements

- [qosmio/nss-packages](https://github.com/qosmio/nss-packages) for the packaging, the kernel compatibility patches and the firmware tarballs.
- [Christian Marangi (Ansuel)](https://github.com/Ansuel), [John Crispin (blogic)](https://github.com/blogic) and [Robert Marko (robimarko)](https://github.com/robimarko) for the EDMA and PPE drivers and the OpenWrt qualcommax target.

## Support

[GitHub Sponsors](https://github.com/sponsors/JuliusBairaktaris) or [PayPal](https://paypal.me/JuliusBairaktaris).
