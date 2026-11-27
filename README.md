# ImmortalWrt 25.12 Build for Cudy TR3000 v1 (128MB U-Boot Layout)

基于 `chasey-dev/immortalwrt-mt798x-rebase` (`25.12` 分支) 的 GitHub Actions 自动编译配置。

## 包含的主要插件与特性
- `luci-theme-argon` + `luci-i18n-argon-config-zh-cn`
- `luci-app-daed`（含 `daed-geoip`、`daed-geosite` 及完整 eBPF/BTF/XDP 内核支持）
- `luci-app-frpc`
- `luci-app-upnp`
- `luci-app-ksmbd`（配合 USB 3.0 存储、自动挂载及 ext4/exfat/ntfs3/vfat）
- `luci-app-turboacc-mtk`（含 `kmod-mediatek_hnat`、`kmod-nft-offload`、`kmod-nft-fullcone`、`kmod-tcp-bbr`）

## 使用方式
- 修改 `seed.config` 并推送到 `main`，或在 **Actions** 页面点击 **Run workflow** 触发编译。
- 编译完成后可在 **Releases** 或 **Actions Artifacts** 中下载固件。
