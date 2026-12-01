# 单身公寓的潮汐与幽灵

[网页版](https://tidal.meawyo.fun/) · [下载 Windows 版](https://github.com/Meawerful/TidalApartment-WEB-out/releases/latest/download/TidalApartment-Windows.zip)

每次启动可填写自己的 DeepSeek API Key，或选择离线游玩。输入的密钥只在本次会话内存中使用，在线对白由游戏直接向 DeepSeek 请求。

## 本次更新

- 走到床边按 E，可以预览醒来的时间和体力、饱腹、水分的变化，也可以选择 17:15 起身备潮。
- 可以请阿澈递来毛巾、汤碗或银鲹。对准他按 E 或点左键接过，毛巾可以留在自己手里，按 R 擦干。
- 可以约定今晚外栏由谁守，让阿澈遇险敲暗号或赶来挡，也可以当晚改口。前一晚受凉后，次日他可能提议留汤，答应后才会动用食材。
- 开启 DeepSeek 后，阿澈还会根据现场决定是否取毛巾、补水或提前守栏。这些判断使用你选择的 DeepSeek 账户。

[查看此版更新与下载](https://github.com/Meawerful/TidalApartment-WEB-out/releases/tag/v2026.12.01.2)

## 发布

在 Releases 建立草稿，使用以 `v` 开头的版本标签，上传同版的 `tidal-apartment-web.zip` 和 `TidalApartment-Windows.zip`。发布草稿后，GitHub Actions 将网页包部署到 Pages 的 `/play/`。需要回滚时，从 Actions 手动指定已验收的版本标签。
