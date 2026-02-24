# 单词伙伴 - 产品落地页

本目录为 **单词伙伴 Vocab Buddy** 的产品落地页，可用于 GitHub Pages 或任意静态托管。

## 本地预览

在项目根目录或本目录下用任意静态服务器打开，例如：

```bash
# 在 website 目录下
cd website
npx serve .
# 或
python3 -m http.server 8080
```

然后访问 `http://localhost:8080`（或对应端口）。

## 截图

将 App 截图放入本目录下的 `screenshot/` 目录，命名为 `1.png`～`5.png`。若截图在仓库其他位置（如项目根目录的 `screenshot/`），请复制到 `website/screenshot/` 并按要求命名。详见 `screenshot/README.md`。

## 部署到 GitHub Pages

### 方式一：以本目录为站点根目录

1. 在仓库 **Settings → Pages** 中，Source 选择 **Deploy from a branch**。
2. Branch 选择 `main`（或你的默认分支），Folder 选择 **/ (root)**。
3. 将本目录（`website/`）下的**所有文件**复制到仓库根目录后推送；或把整个站点内容放在仓库根目录，再推送。

即：GitHub 拉取的是仓库根目录下的 `index.html`、`css/`、`screenshot/` 等，因此需保证根目录有这些文件。

### 方式二：保留 website 目录在仓库中

若你希望保留 `website/` 在仓库里、且用 GitHub Pages 只发布该目录：

1. 创建分支 `gh-pages`，只包含 `website/` 里的内容（把 `website/` 里的文件放到 `gh-pages` 的根目录）。
2. 在 **Settings → Pages** 里，Source 选 **Deploy from a branch**，Branch 选 `gh-pages`，Folder 选 **/ (root)**。

或使用 GitHub Actions 从 `main` 的 `website/` 目录构建并发布到 `gh-pages`（可自行搜索 “GitHub Actions deploy static site”）。

## 修改下载链接

在 `index.html` 中搜索 `download-ios` 和 `download-android`，将 `href="#"` 改为你的 App Store 链接和 Android 下载链接（或 APK 地址）。

## 技术说明

- 纯静态：`index.html` + `css/style.css`，无构建步骤。
- 字体：使用 Google Fonts 的 Noto Sans SC（中文），可离线化或改用系统字体以提升加载速度。
- 风格：深色主题，品牌色与 App 一致（#6366F1、#818CF8、#4F46E5）。
