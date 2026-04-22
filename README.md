# xhs-generative-design

小红书生成式设计 Skill —— 用代码生成高质量、像素级精确的图文海报。

## 核心能力

通过 HTML/CSS + Playwright 截图的方式，生成适合小红书（XHS）平台的 3:4 或 16:9 图片。完全规避传统 AI 绘图模型的"塑料感"和文字渲染问题。

## 适用场景

- 小红书封面图、轮播图、海报
- 需要精确排版的大量文字内容（标题、要点、数据）
- 追求深色极简、粗野主义、科技风、金融咨询报告等风格
- 需要完美中英文字体渲染的设计

## 视觉风格

- **几何与数学**：SVG 噪声纹理 + 线性渐变网格营造深邃质感
- **字体至上**：Google Fonts（Space Grotesk、Noto Sans SC、Inter 等），字重推向极致
- **环境光效**：径向渐变模拟霓虹辉光（青色、翡翠绿、蓝色）
- **绝对精确**：Flexbox + CSS Grid + 绝对定位，像素级控制

## 技术原理

不写死调用图像生成 API，而是用 Python 脚本启动无头 Chromium 浏览器，注入精心设计的 HTML/CSS，等待字体加载完成后截取高 DPI 截图。

## 环境依赖

```bash
python3 -m venv venv
source venv/bin/activate
pip install playwright
playwright install chromium
```

## 文件结构

```
xhs-generative-design/
├── SKILL.md      # Skill 定义与模板
└── README.md     # 本文件
```

## 使用方式

在 Claude Code 中输入相关指令即可触发此 Skill，例如：

> "帮我生成一张小红书封面，主题是 AI 工具推荐"

Claude 会自动调用此 Skill，生成对应的 Python 脚本并执行，输出高清 PNG 图片。

## 关键参数

- **画布尺寸**：1080 x 1440（小红书 3:4）
- **DPI 缩放**：device_scale_factor=2（Retina 级清晰度）
- **配色原则**：不超过 3 种主色（深色背景 + 强调色 + 副文字灰）

---

作者：Antigravity | 版本：1.0.0
