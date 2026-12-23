# 万兴脑图编辑器 Mac

万兴脑图编辑器是本地运行的 Electron 脑图编辑器，支持打开、编辑、保存 `.emmx` / `.mm` 文件，提供大纲与图形化看板两种视图，并可导出 PDF、Word（.docx）、Markdown（.md）、Excel（.xlsx）。

## 下载安装

安装包作为 Release 附件提供，不放在仓库文件里。最新版本：**v1.4.0**

- [mindmaster-editor-macOS-arm64.zip](https://github.com/236360769/mindmaster-editor-mac/releases/latest/download/mindmaster-editor-macOS-arm64.zip)：Apple 芯片（M1 / M2 / M3 / M4）
- [mindmaster-editor-macOS-x64.zip](https://github.com/236360769/mindmaster-editor-mac/releases/latest/download/mindmaster-editor-macOS-x64.zip)：Intel 芯片

解压后把 `万兴脑图编辑器.app` 拖入「应用程序」。应用使用 ad-hoc 签名，首次打开如提示“无法验证开发者”，请右键点击应用选择「打开」。

## 功能

- 新建、打开、编辑、保存 `.emmx` 与 `.mm` 导图
- 添加 / 删除节点，升级 / 降级，上移 / 下移
- **思维导图看板**：支持 5 种布局、3 种连线样式、5 套配色主题；支持折叠 / 展开、拖拽平移、Ctrl/⌘ + 滚轮缩放、适应窗口、全屏查看，点击节点即可在右侧编辑文字
  - 布局：左右放射脑图型、树状图型、文档树型、组织架构型、逻辑图型
  - 连线：跟随布局、曲线、折线、直线
  - 主题：海洋蓝、森系绿、日落橙、莓果紫、石墨灰
- **节点样式**：字体（黑体·苹方 / 宋体 / 楷体 / Arial / Times New Roman）、字号 10–48 px、文字颜色、填充颜色、边框颜色、加粗、斜体，一键清除样式；样式随 `.emmx` / `.mm` 保存并在 PDF、Word 导出中生效
- **导出 PDF（可设置）**：纸张大小（A4 / A3 / A5 / B5 / Letter / Legal）、横向 / 纵向、页边距（窄 / 标准 / 宽）、自动分页或缩放到一页、页脚页码开关，支持实时预览并记忆设置
- 导出 Word（.docx）、Markdown（.md）、Excel（.xlsx）
- 导出 FreeMind（.mm）、万兴脑图（.emmx）

## 版本记录

- **v1.4.0**：新增节点样式编辑（字体、字号、文字颜色、填充色、边框色、加粗、斜体）；样式随 `.emmx` / `.mm` 保存并同步到 PDF / Word 导出
- **v1.3.1**：修复看板连接线相对节点整体偏移、与节点边缘对不上的问题
- **v1.3.0**：看板新增 5 种布局（左右放射 / 树状 / 文档树 / 组织架构 / 逻辑图）、3 种连线样式（曲线 / 折线 / 直线）、5 套配色主题
- **v1.2.0**：新增思维导图看板；新增 PDF 导出设置（纸张大小、方向、页边距、分页方式、页脚页码）
- **v1.1.0**：新增 PDF、Word、Markdown、Excel 导出；导出成功状态栏提示；版本号更新
- **v1.0.0**：首个版本（`.emmx` / `.mm` 编辑与导出）
