# 工程检查助手 · 公开 OTA 更新通道

本仓库**只用于发布「工程检查助手」Android 应用的公开安装包与版本清单**。

## 用途

- 通过 GitHub Releases 提供 APK 更新，供已安装用户匿名下载。
- 每个 Release 包含两个资产：
  - `工程检查助手-v<版本号>-debug.apk` —— 安装包本体
  - `manifest.json` —— 版本元数据与校验信息

## 本仓库不包含

- ❌ 应用源代码
- ❌ Gradle 构建配置
- ❌ 开发文档
- ❌ 数据库文件
- ❌ 真实工程资料（检查记录、照片、台账）
- ❌ 任何服务器凭证、API Key、访问令牌

源代码仓库为私有，不在本仓库公开。

## 安全说明

所有 APK 均：

- 由固定开发者证书签名，签名指纹自 v1.0 起未变
- 在 `manifest.json` 中提供 SHA256 与签名指纹
- 客户端下载后会分别校验 SHA256 与签名证书

`manifest.json` 格式：

```json
{
  "manifest_version": 1,
  "channel": "stable",
  "package_name": "com.sitecheck.assistant",
  "version_name": "2.2.4",
  "version_code": 63,
  "tag_name": "v2.2.4",
  "apk_asset_name": "工程检查助手-v2.2.4-debug.apk",
  "apk_size": 0,
  "sha256": "（APK 实际 SHA256）",
  "signing_cert_sha256": "c660f459d508272a2de03031a3b3c4948b76712eb151828e2875ccb776f27dbb",
  "min_sdk": 26,
  "release_notes": "版本说明",
  "published_at": "（发布时间）"
}
```

## 下载

最新版本：见 [Releases](../../releases/latest)

API（无需令牌）：

```
GET https://api.github.com/repos/CCloyi/inspection-assist-ota/releases/latest
```

## 说明

本仓库不含任何商业服务，使用 GitHub 免费公开 Release 功能。
不提供 GitHub Pages，不提供域名，不提供 CDN 加速。
