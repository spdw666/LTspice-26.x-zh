# 给 agent 的仓库约定

本仓库是 **LTspice 26.x 界面汉化**（PE 资源原地等长替换）。部署方式见
[docs/SKILL.md](docs/SKILL.md) 与 README。

## 你要做的事

用户要求"汉化 LTspice"时：

1. 定位安装目录：`%LOCALAPPDATA%\Programs\ADI\LTspice` 或 `C:\Program Files\ADI\LTspice`。
2. `pip install pefile`。
3. 首次部署（**不要加 `--restore`，本机还没有备份**）。先按安装目录的版本选补丁：
   - 26.2.1.3 → `patches/ltspice-26.2.1.3-zh.patch.json`
   - 26.1.1 → `patches/ltspice-26.1.1-zh.patch.json`

   ```
   python tools/apply_patch.py --patch <对应版本的补丁> --exe "<目录>/LTspice.exe" --backup
   ```

   不要把 26.1.1 的补丁直接用于 26.2.1.3；版本不符时 `--check` 会报未定位与歧义并拒绝写入。

   重复部署或想重置时，才加上 `--restore`（会先从备份还原再打补丁）。

4. 验收：退出码必须是 **0**，且输出含 `未定位 0 处`、`长度不合规 0 处`。
5. 启动后确认菜单为「文件 / 视图 / 工具 / 帮助」；对话框能正常打开（元件属性编辑器等）。

## 绝对不能做

- **不要手写替换逻辑绕过 `make_patch.py`**。三类资源的字段都以 NUL 结尾，
  **字段边界由 NUL 位置决定**：译文短于原文后再填 NUL，等于提前终止字段，
  紧随其后的字体名 / 控件类 / 控件字段会全部错位，`CreateDialogIndirectParamW` 直接失败。
  正确做法是一律补空格到与原文字符数**完全相同**。
- **不要把"已汉化的 exe"当基准去扫 `slots.json`**，那会得到中文原文，基准就废了。
  基准必须来自原始英文 exe。
- 不要提交任何 ADI 二进制文件（`*.exe` 已在 `.gitignore` 中）。
- 不要动 `LTspiceHelp\*.htm`。

## 验证基线

### 26.1.1

- `patches/ltspice-26.1.1-zh.patch.json` 打完后产物 sha256 应为
  `e7759a9c113a290b2ec92843281f0fff386bf30891640b5c892396d547419651`
- `tools/scan_slots.py` 对 26.1.1 原始 exe 应扫出 **2745** 个槽位
  （菜单 1047 / 对话框 1199 可翻译字段 / 字符串表 499）
- 130 个对话框模板必须 **全部可解析**；88 个实际存在的对话框资源，
  其 `CreateDialogIndirectParamW` 成/败状态必须与原始英文版**逐一相同**

### 26.2.1.3

- 原始英文 sha256：`df55998a759798712b74552d126255320e3555fbaac38b6b65f4994be7ee703f`
- `patches/ltspice-26.2.1.3-zh.patch.json` 打完后产物 sha256：
  `8c8f9d0a0bfb5f2e03d0b60eedd3a47e3d2e5c7451f2d9e5a352fa4e552fffec`
- `dict/slots-26.2.1.3.json` 应记录 **2776** 个槽位（菜单 1061 / 对话框 1214 / 字符串 501）；
  补丁命中 **2577** 条，未命中 199 条，超长、歧义、坏槽位均为 0
- 131 个对话框模板、17 个菜单资源、60 个字符串块的结构与译文校验通过；安装版实际启动后
  中文主菜单与元件选择对话框可正常打开，10 V 分压仿真输出 5 V 且波形数据与原版逐字节一致
- 重跑回归：`LTSPICE_EN_EXE_262` 指向 26.2.1.3 原始英文备份，其余说明见 README
