# redfox-dist

公开产物分发仓库：**只放公开的 hosts、APK、资源包与校验清单，不放任何源码/私钥/构建脚本**喵。

## 内容

| 路径/资产 | 位置 | 说明 |
|---|---|---|
| `hosts` | 仓库根 | 设备 hosts / Virtual Hosts 规则，含域名 → 私服 IP 映射 |
| APK / 差分补丁 | GitHub Releases（`apk-v*`） | 客户端 APK 与更新清单 |
| 资源包 `.ifs` 分片 / `data*.bytes` | GitHub Releases（`res-v*`） | 完整资源包与独立容器 |
| `manifest.json` / `deploy.json` / `SHA256SUMS` | 对应 Release | 校验与服务端部署信息 |

## hosts 使用

```text
# 设备侧（Virtual Hosts 软件）：直接导入仓库根 hosts 文件
# 换服务器 IP：改 hosts 第一段的 192.168.10.8 后重新导入
```

## 发布约定

- 私有构建仓 `client-res` 构建资源包后，通过发布流程上传到本仓库 Release `res-v<version>`喵。
- 私有构建仓 `client-apk` 构建 APK/补丁后，上传到本仓库 Release `apk-v<version>`喵。
- 大文件一律走 GitHub Release，分片保证单资产 <2GiB喵。
- 本仓库不提交任何源码、签名私钥、服务器配置密钥喵。
