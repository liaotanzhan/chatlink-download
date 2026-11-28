# ChatLink 静态下载页

这是一个纯静态下载页，不需要 PHP、不需要数据库。入口是 `index.html`，安装包在 `downloads/`。

## 改文字 / 换版本

用任意文本编辑器打开 `index.html`，搜索以下内容直接改：

- `ChatLink`：产品名
- `7.0.3`：版本号
- `2026-11-27`：发布日期
- `downloads/ChatAppSetup_7.0.3.exe`：安装包路径
- `downloads/ChatApp_7.0.3_windows.zip`：免安装版路径
- `downloads/ChatCompilerSetup.exe`：编译器路径

改完后把新文件放进 `downloads/`，同时更新页面里的文件大小和 SHA-256。

## 换安装包

1. 把新安装包放进 `downloads/`。
2. 在 `index.html` 里把旧文件名替换成新文件名。
3. 用命令计算新的 SHA-256：

```bash
sha256sum downloads/你的新安装包.exe
```

4. 把结果替换掉页面里对应的 64 位哈希。

## GitHub Pages 上线

1. 新建一个公开仓库（例如 `chatlink-download`）。
2. 把本目录所有文件推到仓库的 `main` 分支。
3. 仓库 Settings → Pages → Build and deployment：
   - Source 选 `Deploy from a branch`
   - Branch 选 `main`，目录选 `/ (root)`
   - 保存
4. 等 1–2 分钟，访问 `https://你的用户名.github.io/chatlink-download/`。

## 给他编辑权限，但所有权还在你手里

1. 仓库 Settings → Collaborators → Add people。
2. 输入对方的 GitHub 用户名，给他 `Write` 权限。
3. 他可以改 `index.html`、换 `downloads/` 里的文件、提交修改；仓库 owner 仍然是你。
4. 你随时可以在 Collaborators 里移除他，或把 Pages 关掉：
   - Settings → Pages → Source 改为 `None`，页面立即下线。
   - 需要恢复时再选回 `main` / `/ (root)`。

## 注意

- 这是纯静态页，不能运行 PHP。不要在页面里写 `<?php ... ?>`，GitHub Pages 不会执行。
- 安装包没有代码签名证书，Windows 可能弹 SmartScreen；页面已经写了“更多信息 → 仍要运行”的提示。
- 不要把这个仓库设成 private 后再开 Pages：免费账号的 Pages 只对公开仓库开放。
- 页面的下载按钮是相对路径，必须保持 `index.html` 和 `downloads/` 在同一级目录。
