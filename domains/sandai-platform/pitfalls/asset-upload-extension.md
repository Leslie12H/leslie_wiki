---
name: sandai-asset-upload-extension
type: pitfall
created: 2026-12-21
updated: 2026-12-21
tags: [sandai-platform, openapi, asset]
links: [sandai-api-platform-development-entrypoints]
---

# 素材上传的文件名与扩展名错误

**Why**　2026-12-21 在美西测试组织调用 POST /v1/assets，保持 PNG 字节和 image/png 不变，使用 .png 文件名上传并回读成功，改为 cat.bin 得到 00200，改为 blob 得到 00003。Magi 上传入口先校验文件名、再按扩展名推断类型，MIME 不能替代扩展名。

**How**　核对 multipart 的 file 分段中实际发送的 filename，尤其注意临时文件和 URL 查询参数。用与真实编码一致的后缀复测，核对返回 ID 和同组织 GET 结果。聊天附件可能经过转码，原请求需凭请求 ID 查证。实现见 [Zeus 上传控制器](https://github.com/world-sim-dev/zeus/blob/dcc119fa189bd4b98070093a89b380e9485516fe/modules/openapi/src/main/java/co/sandai/zeus/openapi/v1/asset/PlatformAssetController.java#L113-L119)。
