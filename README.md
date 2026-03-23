# RouterOS China IP List / RouterOS 中国 IP 地址列表

[![Update CN Address List](https://github.com/LOVECHEN/routeros-cnip/actions/workflows/update.yml/badge.svg)](https://github.com/LOVECHEN/routeros-cnip/actions/workflows/update.yml)

Auto-generated RouterOS address list for Chinese mainland IP ranges, sourced from [Loyalsoldier/geoip](https://github.com/Loyalsoldier/geoip).

基于 [Loyalsoldier/geoip](https://github.com/Loyalsoldier/geoip) 自动生成的 RouterOS 中国大陆 IP 地址列表。

---

## Features / 特性

- 🔄 **Weekly auto-sync** on Thursdays (2h after Loyalsoldier builds)
- 📦 **Ready to import** — `CN.rsc` works directly with RouterOS `/import`
- 🎯 **Same source as Xray/Passwall** — Identical `geoip:cn` data used by Xray-core, sing-box, Clash
- ⚡ **Memory-optimized** batch array format for efficient RouterOS import
- 🧹 **Clean repo** — generated files live in [Releases](https://github.com/LOVECHEN/routeros-cnip/releases), code stays minimal

---

- 🔄 每周四**自动同步**（Loyalsoldier 构建后 2 小时）
- 📦 **即导即用** — `CN.rsc` 可直接通过 `/import` 导入 RouterOS
- 🎯 **与 Xray/Passwall 一致** — 使用与 Xray-core、sing-box、Clash 相同的 `geoip:cn` 数据源
- ⚡ **内存优化**批量数组格式，高效导入 RouterOS
- 🧹 **代码库干净** — 生成文件存放在 [Releases](https://github.com/LOVECHEN/routeros-cnip/releases)，代码库保持精简

## Download / 下载

| File / 文件 | Link / 链接 |
|---|---|
| **CN.rsc** | [Latest Release](https://github.com/LOVECHEN/routeros-cnip/releases/latest/download/CN.rsc) |
| **cn.txt** | [Latest Release](https://github.com/LOVECHEN/routeros-cnip/releases/latest/download/cn.txt) |

## Data Source / 数据源

| Item / 项目 | Detail / 详情 |
|---|---|
| **Upstream** | [Loyalsoldier/geoip](https://github.com/Loyalsoldier/geoip) `release` branch → [`text/cn.txt`](https://raw.githubusercontent.com/Loyalsoldier/geoip/release/text/cn.txt) |
| **Original sources** | IPIP.NET + MaxMind GeoLite2 + APNIC |
| **Schedule** | Loyalsoldier: Thu UTC 00:00 → This repo: Thu UTC 02:00 |

## Usage / 使用方法

### Quick Import / 快速导入

```routeros
/tool fetch url="https://github.com/LOVECHEN/routeros-cnip/releases/latest/download/CN.rsc" dst-path=CN.rsc
/import file-name=CN.rsc
```

### Auto-Update Script / 自动更新脚本

```routeros
/system script add name=update-cnip source={
    :log warning "*** Starting CN list auto-update ***"
    :do {
        /tool fetch url="https://github.com/LOVECHEN/routeros-cnip/releases/latest/download/CN.rsc" \
            dst-path=CN_update.rsc mode=https
        /import file-name=CN_update.rsc
        :local cnt [/ip firewall address-list print count-only where list=CN]
        :log warning ("*** CN list updated: " . $cnt . " entries ***")
        /file remove CN_update.rsc
    } on-error={ :log error "*** CN list update FAILED ***" }
}

# Run weekly (after this repo releases at ~02:00 UTC Thursday)
/system scheduler add name=weekly-cnip-update interval=7d start-time=03:30:00 on-event=update-cnip
```

### Mangle Example / Mangle 示例

```routeros
# Route non-CN traffic from proxy pool devices through gateway
/ip firewall mangle add chain=prerouting action=mark-routing \
    new-routing-mark=Proxy passthrough=yes \
    src-address-list=Proxy_Pool dst-address-list=!CN \
    comment="Route non-CN traffic to proxy"
```

## Why This Repo? / 为什么用这个？

| | This repo | ruijzhan/chnroute | 17mon/china_ip_list |
|---|---|---|---|
| **Source** | IPIP.NET + MaxMind + APNIC | IANA only | IPIP.NET only |
| **Update** | Weekly (Thu) | Daily | Quarterly |
| **Xray/Passwall match** | ✅ Yes | ❌ No | ❌ No |
| **RouterOS format** | ✅ Yes | ✅ Yes | ❌ No |
| **Storage** | GitHub Releases (clean) | Git commits | Git commits |

## License / 许可

- Data: [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/) (from [Loyalsoldier/geoip](https://github.com/Loyalsoldier/geoip))
- Code: [MIT](https://opensource.org/licenses/MIT)

## Credits / 致谢

- [Loyalsoldier/geoip](https://github.com/Loyalsoldier/geoip) — Upstream data
- [IPIP.NET](https://www.ipip.net/) — China IP database
- [MaxMind](https://www.maxmind.com/) — GeoLite2 database
