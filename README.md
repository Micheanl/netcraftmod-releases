<h1 align="center">NetcraftMod</h1>

<p align="center">适用于 Minecraft Java 版的 NeoForge 模组</p>

<p align="center">
  <a href="https://github.com/Micheanl/netcraftmod-releases/releases" title="版本下载与更新记录"><img src="assets/buttons/download.svg" width="154" alt="版本下载"></a>
  <a href="https://neoforged.net/" title="前往 NeoForge 官网"><img src="assets/buttons/neoforge.svg" width="154" alt="NeoForge 官网"></a>
  <a href="#qq-交流群" title="查看 QQ 交流群二维码"><img src="assets/buttons/qq.svg" width="154" alt="QQ 交流群"></a>
  <a href="https://space.bilibili.com/392864661" title="BiliBili"><img src="assets/buttons/bilibili.svg" width="154" alt="BiliBili"></a>
  <a href="https://github.com/Micheanl/netcraftmod-releases/issues" title="在 GitHub 上反馈问题"><img src="assets/buttons/issues.svg" width="154" alt="问题反馈"></a>
</p>

<p align="center">
  <a href="#下载与安装">下载与安装</a> ·
  <a href="#设备授权">设备授权</a> ·
  <a href="#开发者与联系方式">联系开发者</a> ·
  <a href="#使用许可">使用许可</a> ·
  <a href="#奶块官方素材与权利归属">《奶块》官方链接与素材声明</a>
</p>

## 下载与安装

| 运行环境 | 版本要求 |
| --- | --- |
| Minecraft Java 版 | 26.4 |
| NeoForge | 适用于 Minecraft 26.4 的 26.4.0.24-beta 或更高版本 |
| Java | 25 |
| 操作系统 | Windows 或 Linux |

1. 打开 [Releases](https://github.com/Micheanl/netcraftmod-releases/releases)，在对应版本的 **Assets** 中下载 `.jar` 文件。如果页面还没有版本，说明暂未开放下载。
2. 将完整的 `.jar` 文件放入游戏实例的 `mods` 文件夹。更新时请先移除旧版，避免重复加载。
3. 首次使用请按下方步骤申请设备许可证。

GitHub 自动生成的 **Source code** 压缩包只包含本仓库的文档和页面图片，无法作为模组安装。

## 设备授权

**运行模组需要作者为当前设备签发的许可证**，授权后可离线验证。

首次加载时，模组会生成申请文件 `device.request`。如果尚未取得有效许可证，模组会停止加载，这是正常的授权流程。

| 系统 | 授权文件夹 |
| --- | --- |
| Windows | `%USERPROFILE%\.micheanl` |
| Linux | `~/.micheanl` |

1. 打开上方文件夹，通过与[模组作者](#开发者与联系方式)约定的私密渠道发送 **`device.request`**。申请只需要这一个文件。
2. 收到作者签发的 **`access.license`** 后，将它放在 `device.request` 所在的文件夹中，保留原文件名。
3. 重新启动游戏。更换设备或丢失 `device.key` 后，需要重新申请授权。

> [!IMPORTANT]
> 请勿将授权文件发到公开的 Issue 或群聊中，也不要在截图里暴露文件内容。请始终将 `device.key` 保留在原设备上，不要发给任何人，包括作者。请勿分享 `access.license`。

## 开发者与联系方式

<table>
  <tr>
    <td align="center" width="140">
      <a href="https://github.com/Micheanl"><img src="https://avatars.githubusercontent.com/u/242192592?v=4&amp;s=160" width="72" height="72" alt="Micheanl 的头像"><br><strong>Micheanl</strong></a>
    </td>
    <td align="center" width="140">
      <a href="https://github.com/rim5432"><img src="https://avatars.githubusercontent.com/u/186524051?v=4&amp;s=160" width="72" height="72" alt="rim5432 的头像"><br><strong>rim5432</strong></a>
    </td>
  </tr>
</table>

点击头像可访问两位作者的 GitHub 主页。遇到安装问题或想提出建议，欢迎在 [GitHub Issues](https://github.com/Micheanl/netcraftmod-releases/issues) 留言。反馈故障时，请说明复现步骤，并附上模组和 NeoForge 的版本号。

### QQ 交流群

<p>
  <a href="https://qm.qq.com/q/Z9hhK8ITmI"><img src="assets/group-qr.svg" alt="QQ 交流群二维码" width="246" height="246"></a>
</p>

## 使用许可

**© 2026 [Micheanl](https://github.com/Micheanl) · All Rights Reserved（保留所有权利）**

本许可仅涵盖模组作者有权许可的 NetcraftMod 原创作品，包括代码及相关资源和文档。你可以分享本仓库及版本下载页的链接，下载官方发布包并申请设备授权。获得授权后，你可以在获准的设备上安装并运行未经修改的模组，供本人非商业游玩。设备许可证仅用于验证该项授权，不可转让。

除非适用法律允许或已事先取得权利人的书面许可，以下行为均被禁止。

- 转载或重新上传模组及其组成部分，或通过镜像站和整合包等方式分发。
- 提取或复制原创代码及资源，擅自修改或移植这些内容，或将其用于其他项目。受保护的资源包括模型和纹理，也包括音效和 JSON 数据。
- 对模组进行反编译或反汇编等逆向分析。
- 绕过设备授权，破解资源加密或规避完整性校验。
- 伪造或共享设备凭据，包括设备许可证和设备密钥。也不得转让或出售这些凭据。
- 将模组及其资源用于商业用途。

未明确授予的权利均由权利人保留。本许可不限制适用法律保障的权利，也不影响 [GitHub 服务条款](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service)允许的站内查看和 Fork 等操作。第三方内容归各自权利人所有，适用各自的许可条款。

## 奶块官方素材与权利归属

<p>
  <a href="https://nk.huya.com/" title="访问《奶块》"><img src="assets/buttons/naikuai.svg" width="164" alt="《奶块》"></a>
  <a href="https://nk.huya.com/legal/agreement.html" title="查看游戏许可及服务协议"><img src="assets/buttons/agreement.svg" width="164" alt="游戏许可及服务协议"></a>
  <a href="https://nk.huya.com/legal/info_privacy.html" title="查看虎牙游戏隐私政策"><img src="assets/buttons/privacy.svg" width="164" alt="虎牙游戏隐私政策"></a>
</p>

《奶块》官方素材的著作权和商标权等相关权利归广州虎牙信息科技有限公司或相应的原权利人所有。保护范围涵盖游戏图标和按钮贴图，界面设计和标识，以及模型和纹理等美术资源与游戏音效。NetcraftMod 作者不对这些素材主张所有权。

**本模组的使用许可和设备许可证均不授予任何《奶块》官方素材的使用权。** 除适用法律或官方协议明确允许外，未经相应权利人事先书面许可，不得提取或复制这些素材，也不得对其进行修改或移植。未经许可，禁止再分发这些素材或将其用于其他模组和游戏，包括制作资源包或用于商业项目。

有关使用范围与知识产权的规定，请参阅[《奶块》官方网站](https://nk.huya.com/)公布的[《游戏许可及服务协议》](https://nk.huya.com/legal/agreement.html)第 4.2 至 4.3 条及第 6.1 条。

---

NetcraftMod 是独立制作的非官方模组。本项目与《奶块》官方及广州虎牙信息科技有限公司无隶属关系，也不隶属于 Mojang 或 Microsoft。提及这些名称或链接至官方协议不代表双方存在合作关系，也不代表本项目已获得官方授权或认可。
