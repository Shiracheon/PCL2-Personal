# PCL2-Personal

基于龙腾猫跃开发的 [Plain Craft Launcher](https://github.com/Meloong-Git/PCL) 独立修改的 Windows 启动器，供自己和朋友使用。

## 个人版的改动

- 游戏本体和依赖可使用 Mojang 官方源与 BMCLAPI 镜像。模组和整合包支持按来源筛选。
- 关闭启动器自动更新、官方公告和遥测。保留本地主页与自定义主页，更新启动器需手动更换版本。
- 导出包含启动器的整合包时，使用当前个人版及其对应源码。
- 反馈入口改为打开本地诊断日志。内置邀请码联机、赞助主题解锁和百宝箱的部分功能暂不可用。

## 从源码构建

仓库保存了[构建工作流](.github/workflows/windows-build.yml)和[个人版补丁](personal-build.patch.gz.b64)。GitHub 页面上的 **Code → Download ZIP** 下载的是构建材料。要获取可运行的 Windows 测试包，可按以下步骤构建。

1. 有仓库写入权限时，在 **Actions** 中选择 **Build Personal Windows Launcher**。其他使用者可以先 Fork 仓库，在自己的仓库中启用 Actions。
2. 点击 **Run workflow**，保留 `distribution=false`，启动测试构建。
3. 构建成功后，在该次运行的 **Artifacts** 中下载 `PCL2-Personal-Windows`。构建产物保留 14 天。
4. 解压产物，再解压里面的测试包。随包提供的 `Personal-Source.zip` 包含本次构建对应的完整源码和构建脚本。

工作流下载固定版本的 [PCL 2.99.0.0](https://github.com/Meloong-Git/PCL/commit/6b9a50df911c9d68b69b24c979efba477fb14b67) 和 [MeloongCore](https://github.com/Meloong-Git/MeloongCore/commit/98157d65c7627721c816c02e8be96ac4fe61d615)，解码补丁并校验 SHA-256，随后应用补丁、运行检查、编译并打包。

## 署名与反馈

感谢原作者 [龙腾猫跃](https://afdian.com/a/LTCat) 和所有上游贡献者。项目沿用 [PCL 分发有限许可与存储库合理使用指南](https://github.com/Meloong-Git/PCL/blob/6b9a50df911c9d68b69b24c979efba477fb14b67/LICENCE)，对应源码中保留了原许可及第三方组件说明。

这是第三方个人修改版。遇到问题请在本仓库的 **Issues** 中提供游戏版本、加载器版本、复现步骤和相关日志片段。提交前请移除账号、令牌和其他个人信息。
