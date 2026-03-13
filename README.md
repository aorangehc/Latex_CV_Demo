# CV LaTeX 模板

该目录是一个可直接使用的 LaTeX 简历模板项目，包含：

- 无照片模板：cv_template.tex
- 带照片模板：cv_template_photo.tex
- 图片目录：images/


## 使用方法

### 1) 编辑内容

打开模板文件，将以下占位符替换为你的信息：

- [姓名]
- [岗位方向]
- [邮箱地址]
- [手机号]
- [学校名称] / [学历] / [专业] / [起止时间]
- [公司名称] / [岗位名称] / [项目名称] / [技术栈]

建议按 STAR 原则编写经历，并尽量量化结果（如性能提升、成本下降、效率提升）。

### 2) 照片模板说明

- 使用带照片版本：cv_template_photo.tex
- 默认读取图片：images/image.png
- 如需隐藏照片：将文件中的\showphototrue改为\showphotofalse

### 3) 编译方式（XeLaTeX）

在本目录下执行：

- xelatex cv_template.tex
- xelatex cv_template_photo.tex

编译后会生成对应 PDF。

### 4) 清理中间文件（仅保留 PDF 与模板）

如果你只想保留 `*.pdf`、`*.tex` 和 `images/`，可以在本目录执行：

- macOS / Linux / Git Bash：
	- find . -maxdepth 1 -type f \( -name "*.aux" -o -name "*.log" -o -name "*.out" -o -name "*.toc" -o -name "*.xdv" -o -name "*.synctex.gz" -o -name "*.fls" -o -name "*.fdb_latexmk" \) -delete
- Windows PowerShell：
	- Remove-Item -Force *.aux,*.log,*.out,*.toc,*.xdv,*.synctex.gz,*.fls,*.fdb_latexmk -ErrorAction SilentlyContinue
- Windows CMD：
	- del /Q *.aux *.log *.out *.toc *.xdv *.synctex.gz *.fls *.fdb_latexmk

说明：上述命令会删除常见 LaTeX 编译中间文件，不会删除 PDF、模板 tex 文件和图片目录。

### 5) XeLaTeX 安装

- macOS（推荐 MacTeX）
	- 安装：`brew install --cask mactex-no-gui`
	- 验证：`xelatex --version`

- Windows（推荐 MiKTeX 或 TeX Live）
	- MiKTeX：下载安装后，在 PowerShell 执行 `xelatex --version`
	- TeX Live：安装 TeX Live 后，在 PowerShell 执行 `xelatex --version`

- Linux（TeX Live）
	- Ubuntu / Debian：`sudo apt update && sudo apt install -y texlive-xetex texlive-lang-chinese`
	- Fedora：`sudo dnf install texlive-xetex texlive-collection-langchinese`
	- Arch：`sudo pacman -S texlive-bin texlive-langchinese`
	- 验证：`xelatex --version`

说明：中文字体在不同系统下会有差异。模板已配置字体回退；如缺字形，可额外安装中文字体包。

## 许可证

本项目采用 [LICENSE](LICENSE) 中声明的许可证。
