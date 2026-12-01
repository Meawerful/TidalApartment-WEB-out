# 单身公寓的潮汐与幽灵

[网页版](https://resume.meawyo.fun/tidal/) · [下载 Windows 版](https://github.com/Meawerful/TidalApartment-WEB-out/releases/latest/download/TidalApartment-Windows.zip)

每次启动可填写自己的 DeepSeek API Key，或选择离线游玩。输入的密钥只在本次会话内存中使用，在线对白由游戏直接向 DeepSeek 请求。

## 发布

在 Releases 建立草稿，使用以 `v` 开头的版本标签，上传同版的 `tidal-apartment-web.zip` 和 `TidalApartment-Windows.zip`。发布草稿后，GitHub Actions 将网页包部署到 Pages 的 `/play/`。需要回滚时，从 Actions 手动指定已验收的版本标签。
