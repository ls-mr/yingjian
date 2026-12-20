# 硬件学习室 Android 版

把网页版装进一个 Android 外壳（WebView）。网页内容在 `app/src/main/assets/index.html`。

## 用 GitHub 构建 APK

1. 在 GitHub 新建一个仓库（私有也行）。
2. 把这个文件夹里的所有文件传上去，包括隐藏文件夹 `.github`。
   在电脑浏览器里，把文件夹里的内容全选，拖进仓库的上传页即可。
   如果 `.github` 没有传上去，就用 Add file → Create new file，文件名填 `.github/workflows/build.yml`，把内容粘进去。
3. 打开仓库的 Actions 页，选 Build APK，点 Run workflow。大约 3 到 5 分钟。
4. 完成后到仓库的 Releases 页，下载 `app-debug.apk`，用手机安装。
   第一次装需要允许浏览器“安装未知应用”。

## 更新内容

用新的网页文件覆盖 `app/src/main/assets/index.html`，提交后重新构建，再装一次新 APK（直接覆盖安装，数据会保留）。

## 说明

- 这是调试签名的 APK，只用来自己安装。
- 需要联网才能加载网页字体，没网时用系统字体。
- 学习进度存在 app 自己的数据里，卸载会清空，请先在设置里备份。
