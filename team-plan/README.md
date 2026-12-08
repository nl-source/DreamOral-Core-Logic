# 团队两周计划 · Team sprint plan

一个独立的网站：团队成员用 Google 登录后，可以认领任务、改状态、写笔记，所有人的编辑都保存在 Firebase 数据库里。
**任务内容都在数据库里，网站文件本身不带任务**，没登录或不在名单里的人什么都看不到。

| 文件 | 作用 |
|---|---|
| `index.html` | 网站页面 |
| `firebase-config.js` | Firebase 项目的连接信息（需要你填） |
| `firestore.rules` | 访问规则：只有名单里的 Google 邮箱能读写 |
| `setup.html`（不在仓库里，单独发给管理员） | 第一次把 40 个任务导入数据库，只运行一次 |

## 第一次设置（约 20 分钟，只做一次）

### 1. 建 Firebase 项目（免费）
1. 打开 https://console.firebase.google.com ，用你的 Google 账号登录，点「创建项目」。Google Analytics 可以关掉。
2. 项目首页点 **</>（Web）** 添加一个网页应用，名字随便填，**不用**勾选 Firebase Hosting。
3. 页面会显示一段 `const firebaseConfig = { apiKey: ..., ... }`。把这 6 个值填进 `firebase-config.js`（仓库里这份，和 setup.html 旁边那份）。这些值不是密码，放在网站上是正常的。

### 2. 打开 Google 登录
左边菜单 **Authentication → 开始 → 登录方法 → Google → 启用**，选一个支持邮箱，保存。

### 3. 建数据库并设好名单
1. 左边菜单 **Firestore Database → 创建数据库**，位置选 `nam5 (us-central)`，选 **生产模式**。
2. 进 **规则** 标签，把 `firestore.rules` 的内容整段粘贴进去，**把邮箱名单改成团队成员的 Google 邮箱**（全部小写），点 **发布**。

### 4. 导入任务（只做一次）
1. 把 `setup.html` 和填好的 `firebase-config.js` 放在同一个文件夹。
2. 在这个文件夹里打开终端，运行 `python3 -m http.server 8000`。
3. 浏览器打开 http://localhost:8000/setup.html ，点「登录并导入」。看到"完成"就好了。
   - 再运行一次也不会覆盖已有的任务和大家的编辑。

### 5. 部署到 Vercel（免费）
1. 打开 https://vercel.com ，用 GitHub 登录，点 **Add New → Project**，选这个仓库 `DreamOral-Core-Logic`。
2. **Root Directory** 选 `team-plan`，Framework Preset 选 **Other**，不用填 Build 命令，点 **Deploy**。
3. 部署好会得到一个网址，比如 `xxx.vercel.app`。

### 6. 允许这个网址登录
回到 Firebase：**Authentication → 设置 → 已获授权的网域 → 添加网域**，填 `xxx.vercel.app`（不要 https://）。

完成！把网址发给队友，他们用名单里的 Google 账号登录即可。

## 以后怎么管理
- **加人 / 删人：** Firebase → Firestore Database → 规则，改邮箱名单，点发布。马上生效。
- **加任务：** 网站最下面「加一个任务」。
- **备份：** 网站上「复制为表格」可以粘贴到 Google Sheets 存一份。
- **改网站：** 改 `team-plan/` 里的文件推到 main，Vercel 会自动重新部署。
- 名单外的人登录后只会看到"还不在团队名单里"，看不到任何任务。
