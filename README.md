# 🏝️ 海岛小屋 · 三渲二 3D 场景

一个使用原生 WebGL2 编写的交互式海岛场景。HTML、CSS、JavaScript 与 GLSL 着色器集中在 `index.html` 中，无需安装前端依赖或进行构建。

## 在线预览

| 镜像仓库 | 打开网页 |
| --- | --- |
| [YSJ-cli/island-cottage](https://github.com/YSJ-cli/island-cottage) | [YSJ-cli 在线预览](https://ysj-cli.github.io/island-cottage/) |
| [Cl0ud-99/island-cottage](https://github.com/Cl0ud-99/island-cottage) | [Cl0ud-99 在线预览](https://cl0ud-99.github.io/island-cottage/) |

预览由 GitHub Pages 托管，首次发布或更新后需要等待部署完成。

**[下载完整 ZIP](island-cottage.zip)** · [原始发布页](https://x1fx32f5bbjqi.space.mcode.cn/)

## 预览截图

![海岛小屋：黄昏海面、岛屿与交互控制栏](assets/preview.webp)

截图来自用户提供的原始发布页画面，已裁去浏览器工具栏；不是本次打包后的自动化运行截图。

## 文件结构

```text
island-cottage/
├── index.html          # 原样保留的单文件页面
├── README.md           # 中文说明与预览入口
├── assets/
│   └── preview.webp    # 预览截图
├── .nojekyll           # 直接发布静态文件
├── .gitattributes      # 保持源文件字节与二进制文件不被换行转换
├── .gitignore
└── island-cottage.zip  # 离线包，不包含自身或 git 历史
```

ZIP 解压后可直接打开其中的 `index.html`；README 中的在线预览入口仍可使用，ZIP 下载链接用于仓库页面。

## 场景内容

- 海岛、沙滩、房屋、庭院、树木、码头、小船及海鸥。
- 天空、日月、星空、云层和昼夜变化。
- 海水波纹、浅滩渐变、反射、阴影及后处理效果。
- 炊烟、萤火虫和流星等动态元素。
- 通过 Web Audio 实时合成的音乐与环境音效。

## 操作方式

| 操作 | 功能 |
| --- | --- |
| 拖动场景 | 旋转视角 |
| 鼠标滚轮 | 缩放视角 |
| 点击木门 | 开关门 |
| 点击烟囱 | 切换炊烟 |
| 点击窗户 | 开关灯 |
| 点击海面 | 产生涟漪 |
| 底部时间滑块及预设按钮 | 切换时间与光照 |
| 播放按钮或空格键 | 暂停或继续时间推进 |
| 速度按钮 | 切换时间流速 |
| 声音按钮 | 开关音乐与音效 |

## 本地运行

使用支持 WebGL2 的现代浏览器打开 `index.html`。

如果希望通过本地 HTTP 服务访问，可在项目目录中运行以下命令（需要安装 Python）：

```powershell
python -I -m http.server 8000 --bind 127.0.0.1
```

然后访问 http://127.0.0.1:8000/ 。声音通常需要点击页面中的声音按钮后才会启动。

## GitHub Pages 发布

本项目为静态页面，可使用仓库 `main` 分支的根目录发布：

1. 将 `index.html` 放在仓库根目录。
2. 在仓库的 Settings → Pages 中选择 Deploy from a branch。
3. 选择 `main` 分支和 `/ (root)` 目录并保存。
4. 等待 GitHub Pages 部署完成，再验证预览地址。

## 网络请求与来源说明

场景本身使用代码生成几何、着色效果和音频，不依赖外部 3D 模型、贴图或音频文件。

原始页面附带 MiniMax 访问统计脚本及 “Created by MiniMax Code” 悬浮标识。保留原文件时，统计脚本会尝试向 MiniMax 发送访问记录；因此不能将该版本描述为完全不发起外部网络请求。

本仓库整理自用户提供的网页源码；不额外声明或变更原始内容的授权许可。
