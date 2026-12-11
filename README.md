# 星樱幻境 · Hoshizora Studio

拉满 Mira **全部实际支持的主题扩展点**的二次元满配主题插件（Tier 1 零权限，浅深共 4 套主题）。

A full-stack anime theme pack for Mira showcasing every supported theme extension point: 5-area layered wallpapers & transparent character stickers, mobile portrait overrides, translucent surfaces, controlled `style` presets (`corners`, `depth`, `bubble`), custom glows, syntax & ANSI-16 palettes — zero permissions required (Tier 1).

## 内含 4 套主题

| 主题 | 家族 | 质感参数 `style`（圆角 / 深度 / 气泡） | 面板透明度 | 视觉与贴图特色 |
|---|---|---|---|---|
| **樱庭晴空 · 看板娘** (`sakura-atelier`) | 浅色 | `round` · `raised` · `round` | `0.78` | 晴空樱庭全窗壁纸 + 手机独立竖屏壁纸 + 樱瓣无缝纹理平铺 + 透明底樱花看板娘大立绘（欢迎页）& 挂角立绘（会话）+ Q 版樱花萌妹侧栏贴图 + 绯樱粉 Mira 团子 |
| **漫格白昼 · 网点** (`manga-sketch`) | 浅色 | `sharp` · `flat` · `square` | `0.88` | 日系漫画网点全窗 `repeat: true` 无缝平铺 + 纯锐角零阴影墨线分镜 + 方形气泡 + 透明底看板娘与侧栏 Q 版贴图 + 墨黑朱红 Mira 团子 |
| **星夜赛博 · 霓虹** (`cyber-shibuya`) | 深色 | `sharp` · `raised` · `square` | `0.76` | 雨夜涩谷赛博全窗壁纸（`blur: 1.5` + `brightness: 0.82` + 靛紫暗罩）+ 手机竖屏壁纸 + 赛博 HUD 纹理平铺 + 透明底发光猫耳耳机少女大立绘 & 挂角立绘 + Q 版抱键盘萌妹侧栏 + 洋红/电光青霓虹阴影与电光紫 Mira 团子 |
| **星海梦境 · 幻光** (`starlight-ocean`) | 深色 | `round` · `raised` · `round` | `0.78` | 极光星海镜面全窗壁纸 + 手机竖屏壁纸 + 星座轨线平铺 + 透明底星海魔法少女大立绘 + 鎏金星光柔影与冰青 Mira 团子 |

## 用到的扩展点清单

- `contributes.themes`：运行时接入外观选择器与手机端同步
- `style` 受控质感参数：`corners` / `depth` / `bubble`
- `surfaceOpacity`：全窗面板半透明透底
- `images`：全部 5 大渲染区（`window` / `workbench` / `conversation` / `sidebar` / `welcome`）
- 全部 7 项图像参数（`size` / `position` / `repeat` / `opacity` / `blur` / `brightness` / `overlay`）+ `mobile` 独立竖屏贴图与自动隐藏
- 120+ 项语义 CSS Token（含彩色发光阴影、渐变按钮、流式呼吸光环、Mira Bot 团子换肤、输入框五档墨色、状态与徽章、工作区色调、代码语法高亮及 Monaco 联动、终端 ANSI 16 色）

## 安装方式 · Install

- **从 Mira 插件市场安装**：在 **设置 › 插件 › Mira 插件 › 主题** 中搜索「星樱幻境 / Hoshizora Studio」并安装（审核通过后可见）。
- **手动添加**：在 **设置 › 插件 › Mira 插件 › 手动添加 › 从 Git 添加** 输入 `dijkstraplus-ux/hoshizora-studio`（或从本地目录添加）。
- **使用方式**：安装并启用后，4 套主题直接出现在右下角外观面板与 **设置 › 外观与语言** 中，随插件启停/卸载自动同步。

## 许可证 · License

[MIT](LICENSE) © fulin
