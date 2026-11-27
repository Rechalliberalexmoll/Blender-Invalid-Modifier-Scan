# Blender Invalid Modifier Scan

一个很小的 Blender 插件：扫描场景里**目标丢失**的修改器，把「哪个物体 · 哪个修改器 · 缺什么」打到日志里。适合引用别人工程、或者批量删过物体之后，找出那些已经失效的废修改器再手工删掉。

版本 **1.0.0** ｜ Blender **3.0+**（4.x 实测可用）｜ 单文件插件，无第三方依赖 ｜ [GPL-3.0](LICENSE)

目前只检查两类最容易出问题的修改器：

| 修改器 | 判定为无效的条件 |
|--------|------------------|
| Boolean（布尔） | `object` 为空——布尔对象被删了或没指定 |
| Shrinkwrap（缩裹） | `target` 为空——包裹目标不存在 |

## 安装

需要 Blender 3.0 或更新版本。

**方式一：Install from Disk**

1. 下载本仓库的 `InvalidModifierScan.py`
2. `Edit → Preferences → Add-ons`，右上角下拉选 **Install from Disk…**
3. 选中 `InvalidModifierScan.py`，勾选列表里的 **Invalid Modifier Scan Lite** 启用

**方式二：手动放进插件目录**

把 `InvalidModifierScan.py` 拷到：

```
%APPDATA%\Blender Foundation\Blender\<版本>\scripts\addons\
```

重启 Blender，在 `Edit → Preferences → Add-ons` 里搜 `Invalid Modifier` 启用。

## 使用

1. 3D 视图里按 `N` 打开侧栏，找到 **Invalid Mod** 标签页
2. 点 **Scan Invalid Targets**
3. 结果在 **Info 编辑器**（顶部信息栏）里，每条一行：

   ```
   物体名 · 修改器名 : Boolean → 无目标
   ```

   全部正常时提示 `✅ 所有布尔 & 缩裹目标均有效`
4. 想看成批的完整列表，把 Info 编辑器的日志刷出来看，或在 **Window → Toggle System Console** 里看控制台

## 说明与限制

- 只报「目标为空」，不判断循环依赖、自引用、同类嵌套这类问题。
- 只读扫描，不会自动删修改器——确认后再手工移除，避免误删。
- 扫描范围是整个 `bpy.data.objects`（**所有场景**，含未链接到当前场景的物体），不只是当前选中的。
- 插件本身不创建 UI 列表，结果只走 Blender 的报告机制，因此几十条以上的结果建议看 Info 编辑器。

## 常见问题

**为什么只查布尔和缩裹？** 这两类的「目标」是单个物体引用，引用被删掉后 Blender 会把字段置空，判据明确、不会误报。其它修改器的失效表现各异（如边框/曲线目标仍存在但形状变了），不适合用「为空」来判断。

**扫描不出问题但我明明觉得有失效修改器？** 先确认修改器还挂在物体上（本插件扫的是 `bpy.data.objects` 全库，含未链接进当前场景的物体）；再确认类型是不是布尔/缩裹。另外这里只判「目标为空」，不检查循环依赖、自引用、目标存在但类型不匹配这类情况。

**会改我的工程吗？** 不会。纯只读扫描，只发报告，不增删任何数据、不改选择集。

**能一键删掉这些修改器吗？** 有意不做。误删一次代价太高，请看过报告后手工移除。

**结果太多看不过来？** 结果走 Blender 的报告机制，只在 Info 编辑器与状态栏逐条显示。几十条以上建议直接看 Info 编辑器（或 Windows 下 `Window → Toggle System Console` 的控制台输出）。

## 许可

[GPL-3.0](LICENSE)（Blender 插件惯例使用 GPL 兼容许可）
