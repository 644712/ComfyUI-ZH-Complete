# ComfyUI-ZH-Complete

**ComfyUI 简体中文完整汉化插件** —— 在 [ComfyUI-Global-Translation](https://github.com/a63976659/ComfyUI-Global-Translation)（MIT）的基础上，保留其成熟的界面翻译引擎，对中文词典做合并、补全与校验。

> 跟随 ComfyUI 官方语言设置（`Comfy.Locale`），为 ComfyUI 前端、内置节点、工作流模板、菜单、设置以及常用自定义节点提供简体中文译文。

## 特性

- ✅ **内置节点 + 自定义节点**：合并并补齐 1976 个已安装节点的词条（含 BizyAirPlus 新增节点、Fill Nodes、KJNodes、Jimeng API、ZhipuAI、GLM4、Agnes-AI 及内置/合作节点）。
- ✅ **界面全覆盖**：主菜单、右键菜单、节点库、模型库、模板浏览器、设置面板各分页、Agnes-AI / BizyAirPlus / KJNodes 设置面板、翻译插件自身设置面板。
- ✅ **节点细节**：节点标题、输入/输出端口、控件标签、描述、输入提示、文本占位提示、下拉选项。
- ✅ **提示词补全**：本项目额外补充 737 条控件提示、67 条节点描述、480 个节点标题、937 个输入/输出标签、173 个分类片段。
- ✅ **修复上游问题**：修复身份译文（identity translation）导致「API Key」等词条无法翻译的问题；补全运行时生成的控件标签；移除无法解析的空词典文件。
- ✅ **无需 Python 依赖**：只使用 ComfyUI 自带的 aiohttp、server、folder_paths 等模块。
- ✅ **跟随 ComfyUI 语言**：设置 → 通用 → 语言选择「中文」即可；支持在界面内开关翻译、按插件停用节点译文、翻译下拉选项。
- ✅ **实时翻译**：MutationObserver + 每秒守护轮询，新出现的菜单/节点/控件标签会立即翻译；修复了第三方节点英文显示名被误判为「已翻译」的问题，新增节点无需刷新页面即可显示中文。
- ✅ **可维护**：词典按节点包拆分，新增/修改 JSON 后刷新页面即可生效。

## 安装

1. 将本仓库克隆或解压到 ComfyUI 的 `custom_nodes` 目录，文件夹名建议为 `ComfyUI-ZH-Complete`：

   ```bash
   cd ComfyUI/custom_nodes
   git clone https://github.com/644712/ComfyUI-ZH-Complete.git
   ```

2. 重启 ComfyUI。
3. 打开 **设置 → 通用 → 语言**，选择 **中文**（即设置 `Comfy.Locale = zh`）。
4. 刷新浏览器页面。命令栏会出现「翻译开启 / 翻译关闭」开关，默认开启。

> 如果同时安装了其它翻译插件（如 AIGODLIKE-ComfyUI-Translation、DD-Translation 等），请先停用它们，避免重复翻译或冲突。

## 使用说明

- **总开关**：命令栏/工具栏上的「翻译开启 / 翻译关闭」按钮，保存后自动刷新页面。
- **语言**：自动跟随 **设置 → 通用 → 语言**（`Comfy.Locale`）。选中文时使用本插件 `zh-CN` 词典与 ComfyUI 内置中文语言包。
- **下拉选项翻译**：设置 → 🌐 翻译设置 → 可开关是否翻译下拉框（COMBO）内的选项文本；词典只改显示，不改变工作流里保存的实际值。
- **按插件停用**：设置 → 🌐 翻译设置 → 「插件翻译管理」中取消勾选对应词典文件，保存并刷新后即可停用该包的节点译文。
- **刷新词典**：新增或修改 `zh-CN/` 下的 JSON 后刷新页面即可加载最新译文；升级插件后需先重启 ComfyUI 再刷新页面。

## 翻译词典结构

```text
ComfyUI-ZH-Complete/
├── __init__.py                 # 后端：词典编译、缓存、配置与 HTTP API
├── js/                         # 前端：翻译引擎、菜单/设置/DOM 翻译
│   ├── main.js                 # 节点、控件、DOM 面板翻译
│   ├── MenuTranslate.js        # 菜单与通用文本翻译
│   ├── SettingsPanel.js        # 设置面板与翻译开关
│   ├── BlueprintTranslate.js   # 蓝图与子图翻译
│   └── utils.js
├── zh-CN/
│   ├── Nodes/                  # 按节点包拆分的节点词典（含 zz_ZH-Complete_supplement.json）
│   ├── Categories/             # 节点分类词典（含补充文件）
│   └── Menus/                  # 菜单、设置、界面文本词典（含补充文件）
├── en-US/                      # 回退语言词典
├── LICENSE                     # MIT
├── CREDITS.md                  # 上游项目与致谢
└── pyproject.toml
```

节点词典格式（示例）：

```json
{
  "NodeClassName": {
    "title": "节点中文名称",
    "inputs": { "input_name": "输入名翻译" },
    "widgets": { "widget_name": "控件名翻译" },
    "outputs": { "output_name": "输出名翻译" },
    "description": "节点描述翻译",
    "ui": { "English text in panel": "面板中的中文翻译" }
  }
}
```

菜单/界面词典（`zh-CN/Menus/*.json`）为扁平对象：

```json
{
  "English text": "中文译文"
}
```

> 注意：词典的**键**必须与源码中的真实名称或界面英文原文完全一致；不要添加值与键相同的「恒等翻译」，否则可能导致该英文文本被误判为已翻译而全局跳过。

## 验证情况

已在以下环境实测：

| 项目 | 版本 |
|---|---|
| ComfyUI | 0.46.3 |
| ComfyUI Frontend | 1.61.16 |
| Python | 3.13.12 |
| 测试方式 | 独立临时实例（端口 8190）+ 无头 Chrome (CDP) |

验证内容与结果：

- 对 `/object_info` 中全部节点做了词典覆盖检查：**1976 个节点均已具备节点词典条目**；所有加载节点的分类片段均有译文。
- 节点库实测：搜索并检查新增节点，标题/输入/输出/控件均已显示中文（例如 Video Deflicker → 「视频去闪烁」；FL Replace Color → 「FL 替换颜色」等）。
- 设置面板所有分页逐页扫描（常规、用户、Comfy、画面、外观、3D、遮罩编辑器、快捷键、扩展、关于、其他、Comfy MCP Agent、KJNodes、Agnes-AI、BizyAirPlus、翻译设置）：除品牌名、版本号、模型 ID、API Key 掩码、扩展标识等不应翻译的内容外，没有发现未翻译的英文界面文案。
- 主界面、节点库、模型库、模板浏览器、资产侧栏、菜单实测：界面文案均为中文（`Latent`、`CLIP`、`LoRA` 等公认技术缩写按行业习惯保留）。
- 额外审计了运行时动态生成的节点控件标签，补充翻译了 FL_ReplaceColor 的颜色通道、Fill Nodes 的音频节拍控件、KJNodes 的引导/图像数量、Load3D 等动态标签。

### 已知边界

- **模型名、品牌名、节点类名、文件夹标识、文件名、采样器/调度器算法名**（如 Kling、Seedance、MiniMax、Qwen、FLUX、CLIP、VAE、CFG、res_multistep 等）保持原文，不强行翻译，以免影响识别与检索。
- ComfyUI 官方更新引入的新节点/新文案和你的自定义节点，若不在词典中会回退为英文；可在 `zh-CN/` 下补充词典，或提 Issue 提供英文原文。
- 浏览器兼容性沿用上游实现，推荐 Chrome / Edge；与其它同类翻译插件同时安装可能冲突。
- 某些第三方节点在运行时用自己的脚本重写控件标签，极少数情况下可能覆盖翻译结果，刷新页面或重新添加节点即可恢复。

### v1.1.0 实时翻译修复

- 修复运行时英文 label 被误判为已翻译的问题：第三方节点自带英文显示名的控件（如 LTXVAddGuideMulti 的 Number of Guides、LTXVImgToVideoInplaceKJ 的 Number of Images、FL 音频节拍控件的标签）在节点创建后 1 秒内自动显示中文，无需刷新页面。

## 许可与致谢

- 本项目使用 **MIT License**，保留并致谢上游 [ComfyUI-Global-Translation](https://github.com/a63976659/ComfyUI-Global-Translation)（作者：猪的飞行梦）及其来源项目 [ComfyUI-DD-Translation](https://github.com/Dontdrunk/ComfyUI-DD-Translation)、[AIGODLIKE-ComfyUI-Translation](https://github.com/AIGODLIKE/AIGODLIKE-ComfyUI-Translation)。
- 详细来源与补充内容见 [CREDITS.md](CREDITS.md)。

## 免责声明

本插件仅提供界面文本翻译，不修改 ComfyUI 程序文件，也不改变工作流保存的参数值。因使用本插件产生的任何问题，请自行评估并承担风险。
