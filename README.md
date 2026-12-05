# geo-release

自建 Geo 规则产物的公共数据分支（`release`，仅存放构建产物，非本仓库源码构建）。

## 溯源

- **生成管线**：[SnowCore8/mihomo_config](https://github.com/SnowCore8/mihomo_config) 的 `workflows/`（Go，从零实现；可复现构建，`SOURCE_DATE_EPOCH` 固定为本地构建时间）
- **同步方式**：本地 `workflows/build.sh` 完成后由 `publish-geo.sh` 将 `out/` 全量同步到本分支并 `git push`；不创建 tag、不创建 Release；CI 只做输入快照离线复现与门禁，不推送
- **运行时**：mihomo `geox-url` 指向本分支 raw 文件；推送后 `publish-geo.sh` 调用 `POST /configs/geo` 热更新，`geo-auto-update` 24h 兜底
- **可核验性**：`manifest.json` 记录每个数据源文件的 SHA-256 指纹与各分类计数；`sha256sums.txt` 可通过 `sha256sum -c sha256sums.txt` 校验全部产物

## 数据源与许可

| 类别 | 来源 | 许可 | 用途 |
|---|---|---|---|
| RIR ×5 | APNIC / ARIN / RIPE / AFRINIC / LACNIC delegated-stats（互为全量镜像） | RIR 公开注册数据 | `Country.mmdb`；geoip `cn` |
| ASN 映射 | iptoasn.com ip2asn v4/v6 | Public Domain (PDDL v1.0) | `ASN.mmdb`；geoip ASN 分类 |
| 域名库 | v2fly/domain-list-community | MIT | geosite 基础分类 |
| GFW 列表 | gfwlist/gfwlist | LGPL-2.1 | geosite `gfw` |
| 增强源 | felixonmars/dnsmasq-china-list | 待确认（GitHub 标识 NOASSERTION） | geosite `cn` |
| 增强源 | Loyalsoldier/v2ray-rules-dat（`CN`/`GFW` 分类） | **GPL-3.0** | geosite `cn` / `gfw` |
| 增强源 | gaoyifan/china-operator-ip | MIT | geoip `cn` |
| 本地标准源 | mihomo_config 仓库 `workflows/data/sources/`（`sources.local` 混合清单） | 本项目维护 | 各分类补充 |

参考的开源项目（格式与数据体系）：MetaCubeX/mihomo（MRS 格式）、SagerNet/sing-box（SRS 格式）、v2fly/domain-list-community（geosite 体系）、Loyalsoldier/v2ray-rules-dat、gfwlist、dnsmasq-china-list、china-operator-ip。完整清单与参考项目见 [mihomo_config/docs/DATA_SOURCES.md](https://github.com/SnowCore8/mihomo_config/blob/master/docs/DATA_SOURCES.md)。

> **再分发提示**：本仓库产物为派生数据集合，包含基于 LGPL-2.1（gfwlist）与 GPL-3.0（Loyalsoldier）数据源的分类；再分发或再许可时请自行评估并满足相应署名/许可要求。数据仅供个人使用，按现状提供、不附带任何担保。

## 文件

| 文件 | 用途 |
|---|---|
| `geoip.dat` / `geosite.dat` | v2ray 格式（mihomo geox 下载源） |
| `Country.mmdb` / `ASN.mmdb` | MaxMind 格式（国家库 / ASN 全量库；`geodata-mode: true` 时 Country.mmdb 不参与路由） |
| `geoip-*.mrs`、`geosite-*.mrs` | mihomo MRS 规则集 |
| `geoip-*.srs`、`geosite-*.srs` | sing-box SRS 规则集 |
| `manifest.json` / `sha256sums.txt` | 产物清单（分类计数、数据源指纹）与 SHA-256 校验和 |

## 校验

```sh
curl -LO https://raw.githubusercontent.com/SnowCore8/geo-release/release/sha256sums.txt
# 下载同目录产物后:
sha256sum -c sha256sums.txt
```
