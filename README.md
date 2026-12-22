# 课表小助手 · 宣传页（GitHub Pages 版）

这是一个**纯静态页面**（只有 `index.html` 和 `assets/`），不需要服务器、不需要数据库、不需要备案，直接放到 GitHub Pages 就能访问。

## 目录结构

```
site/
├── index.html                    # 整个宣传页（样式和脚本都内联在这一个文件里）
├── assets/
│   ├── donate-qr.png             # ← 可选：你的微信赞赏码，放这里就会自动显示
│   └── apk/
│       └── kc-assistant.apk      # v0.11 安装包（已放好，约 54.9 MB）
└── README.md                     # 本说明
```

## 第一步：APK 安装包（已放好）

`assets/apk/kc-assistant.apk` 已经是桌面上的 **v0.11（三校区天气与移除电量）** 安装包，
不用再手动复制或改名。网页里的「下载 APK 安装包」按钮直接指向它。

> GitHub 单个文件限制 100 MB，这个 APK 约 54.9 MB，可以直接上传。

### 可选：放你的赞赏码

1. 在微信里保存你自己的收款 / 赞赏码图片，改名为 `donate-qr.png`，放到 `assets/` 下。
2. 网页会自动识别并显示二维码；没放图片时，赞助区显示「微信赞赏码」占位框，不会报错。
3. 不放赞赏码、只保留文字说明也可以正常使用。

### 可选：更新赞助名单

打开 `index.html`，搜索 `id="donorList"`，把注释里的示例复制几份、去掉 `hidden` 并填上对方同意公开的昵称即可；没有名字时保留「暂时还没有公开昵称」。请只公开对方明确同意的昵称，不要公开金额或其他信息。

## 第二步：上传到 GitHub

### 方法 A：网页上传（不用装 Git，推荐）

1. 打开 https://github.com 并登录你的账号。
2. 右上角 `+` → **New repository**。
3. Repository name 填 `kc-assistant`（或你喜欢的英文名），选择 **Public**，点击 **Create repository**。
4. 在新仓库页面点击 **uploading an existing file** 链接。
5. 把 `site/` 里的 `index.html` 和 `assets` 文件夹一起拖进上传区域（本说明文件 `README.md` 不用上传）。
   - 注意：要拖 `site/` **里面**的文件，不要多套一层 `site` 文件夹，保证仓库根目录直接能看到 `index.html`。
6. 等文件上传完成，底部 Commit changes 填一句说明（如 `add site`），点 **Commit changes**。

### 方法 B：命令行（装过 Git 的话）

在本目录执行：

```bash
git init
git add .
git commit -m "add kc-assistant landing page"
git branch -M main
git remote add origin https://github.com/<你的用户名>/kc-assistant.git
git push -u origin main
```

## 第三步：开启 GitHub Pages

1. 进入仓库的 **Settings** → 左侧 **Pages**。
2. **Build and deployment** → Source 选 **Deploy from a branch**。
3. Branch 选 `main`，目录选 `/ (root)`，点击 **Save**。
4. 等 1～2 分钟刷新页面，顶部会出现：
   `Your site is live at https://<你的用户名>.github.io/kc-assistant/`
5. 打开这个网址即可访问。

## 以后怎么更新

- **换新版本 APK**：在仓库里进入 `assets/apk/`，删除旧的 `kc-assistant.apk`，上传新的并保持同名即可；同时记得修改 `index.html` 里的版本号、更新说明和 SHA-256 校验值（搜索 `SHA-256` 和 `v0.11`）。
- **改页面文字/样式**：直接编辑仓库里的 `index.html`，提交后 1～2 分钟自动生效。

## 几点提醒

- 页面已包含：功能介绍、界面示意、APK 下载、隐私说明、非官方免责声明、赞助说明与赞助名单、MIT 开源署名；**不包含任何校名、校徽等官方元素**。
- 赞助文案已写明：完全自愿、不影响任何功能、不构成交易；如之后不想保留赞助模块，直接删掉 `<!-- ===== 赞助 ===== -->` 到 `</section>` 之间那段即可。
- 网页链接发到微信 / QQ 时可能被提示“外部链接”或拦截，属于平台行为；可以让同学复制链接到手机浏览器打开。
- 国内访问 `github.io` 的速度因网络环境而异，偶尔会慢或打不开，属正常现象。
- 若以后想换成国内访问更快的托管：注册 **Cloudflare Pages**，连接同一个 GitHub 仓库即可自动同步部署，同样免费且免备案。