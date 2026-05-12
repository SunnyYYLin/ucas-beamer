# UCAS Beamer 模板

> 转发自[Overleaf/Plasmid](https://www.overleaf.com/latex/templates/guo-ke-da-zhong-guo-ke-xue-yuan-da-xue-zhong-wen-mo-ban-ucas-beamer/znmqjrpxprqp)

基于 [SINTEF Presentation](https://www.overleaf.com/latex/templates/sintef-presentation/jhbhdffczpnx) 修改的 LaTeX Beamer 模板，适用于中国科学院大学（UCAS）及相关学术演示场景。

## 特性

- **16:9 宽屏比例**：默认使用 16:9 尺寸，适合现代投影和屏幕
- **中文支持**：集成 `xeCJK`，可直接编写中文内容
- **简洁专业的主题风格**：源自 SINTEF 的商务学术风格
- **数学公式优化**：使用 `serif` 字体显示数学公式
- **自定义封面**：支持标题、副标题、作者、日期等字段

## 文件结构

```
ucas_beamer/
├── beamerthemesintef.sty    # Beamer 主题文件
├── sintefcolor.sty          # 颜色定义文件
├── beamersapienza.tex       # 示例演示文稿
├── assets/
│   ├── background.png          # 封面背景图
│   ├── background_alternative.jpg
│   ├── background_negative.png # 反色背景
│   ├── logo_RGB.png            # Logo
│   └── logo_RGB_negative.png   # 反色 Logo
└── .gitignore               # Git 忽略规则（LaTeX 辅助文件）
```

## 使用方法

### 1. 编译文档

推荐使用 XeLaTeX 编译以支持中文：

```bash
xelatex beamersapienza.tex
```

或连续编译两次以确保交叉引用正确：

```bash
xelatex beamersapienza.tex
xelatex beamersapienza.tex
```

### 2. 自定义内容

编辑 `beamersapienza.tex` 中的以下字段：

```latex
\title{你的标题}
\subtitle{你的副标题}
\author{作者姓名}
\date{2025年5月}
```

### 3. 更换背景图

修改 `\titlebackground*{assets/background}` 中的路径为你的背景图片。

## 依赖

- TeX Live 或 MiKTeX 发行版
- `xeCJK` 宏包（中文支持）
- `caladea` 和 `carlito` 字体宏包

## 致谢

- 原始模板：[SINTEF Presentation](https://www.overleaf.com/latex/templates/sintef-presentation/jhbhdffczpnx) by Federico Zenith
- 衍生版本：[Beamer-LaTeX-Themes](https://github.com/TOB-KNPOB/Beamer-LaTeX-Themes) by Liu Qilong
- 中文适配：[wzl-plasmid](https://github.com/wzl-plasmid)
