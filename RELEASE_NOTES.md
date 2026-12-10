# LGC_VRCMAFury_中文拓展 2.3.9

本版修复中文扩展导致 VRC Parent / Scale 等约束检查器显示失败并抛出 `InvalidCastException` 的问题。扩展不再改写闭合泛型 `VRCConstraintEditor<T>` 本体，改用白名单原文与约束调用栈双重确认的安全显示补丁，补译 `Activate`、`Zero`、`Advanced Settings`、`Constraint Settings`、`Sources` 及约束固定警告。

同时完成以下更新：

- VRC Aim / Look At / Parent / Position / Rotation / Scale / World Up Constraint 标题统一显示为“中文（官方英文名）”，关闭 SDK 标题开关后恢复纯英文。
- 补齐 VRCRaycast 字段、帮助、枚举、警告、标题与添加组件菜单。
- 补齐 SDK 内容管理页的推荐说明、测试人物、记录刷新、网页入口、复制 ID、删除确认与当前世界等显示。
- 补齐 VRCFury 1.1530.0 的 CS Retarget 帮助、组件层级警告、空列表状态、完整控制器帮助、SPS 与常用新增说明。
- 将 MA Shape Changer 修正为“形态键切换”，Blend Shape / BlendShape / blendshape 统一译为“形态键”。
- MA、VRCFury、SDK 分别增加“组件标题中文前缀”开关；关闭标题翻译不影响字段、说明和菜单翻译。

安装或升级：在 VCC / ALCOM 刷新订阅 `https://lgcchina.github.io/LGC-VRC-Packages/index.json`，将本包更新至 2.3.9。也可下载 Release ZIP，解压到 `Packages/com.lgcchina.ma-fury-localization`。包 ID、程序集名、配置键、词典路径及已有 GUID 保持不变；更新前请备份自行修改的包内 JSON。

更新后请让 Unity 完成脚本重载，并重新选中约束、VRCRaycast、VRCFury 或 MA 组件。若已展开问号说明或打开 SDK 页面，可关闭后重新打开。扩展不会修改原版 VRChat SDK、Modular Avatar、VRCFury 文件，也不会改名人物参数、动画、形态键、预制件或其他运行资源。

本版已在 Unity 2022.3.22f1 沙盒中强制刷新并完成编译；实际检查 VRCParentConstraint、VRCRaycast、VRCFury 与 MA Shape Changer，隔离测试控制台为 0 errors / 0 warnings。测试场景未保存，未执行登录、上传、发布状态修改或删除 VRChat 线上内容。
