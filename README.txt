硬件工程师 · 成长手册（iOS 可安装网页版 / PWA）发布包  ·  v1.3
==========================================================
压缩包最外层有 5 个要上传的文件（不要改名字）：
  index.html              主程序（单文件应用 + iOS 全屏标签）
  manifest.webmanifest    应用名称 / 图标 / 全屏配置
  sw.js                   离线缓存（第一次打开后断网也能用）
  icon-180.png            手机桌面图标（180×180）
  icon-512.png            大图标（512×512）

============ 情况 A：第一次上传（还没有 yingjian 仓库） ============
 1. 手机 Safari 或电脑浏览器打开 github.com → 登录 leoleo12123
 2. 右上角「+」→ New repository → Repository name 填 yingjian
    → 选 Public（公开）→ 直接点最下面 Create repository
 3. 在新仓库页中间点蓝色字 “uploading an existing file”
    → 点 choose your files → 把这 5 个文件一起选上（README.txt 不用传）
    → 等文件列表出来 → 点绿色按钮 Commit changes
 4. 仓库顶部 Settings → 左侧栏 Pages → Source 选 “Deploy from a branch”
    → Branch 选 main，右边选 /(root) → Save
 5. 等 1~3 分钟刷新这个 Pages 页面，顶部会出现网址：
    https://leoleo12123.github.io/yingjian/
 6. 用 iPhone 的「Safari」打开这个网址（必须 Safari，微信/抖音里打开的不算）
 7. 点底部中间的「分享」图标 → 往下滑找到「添加到主屏幕」→ 右上角「添加」
 8. 桌面出现「硬件成长」图标，点开就是全屏 App；打开过一次之后断网也能用

============ 情况 B：已经有 yingjian 仓库，只是换成新版 v1.3 ============
 1. 打开 github.com/leoleo12123/yingjian（登录后）
 2. 点右上角 “Add file” → “Upload files”
 3. 把这 5 个文件（index.html、manifest.webmanifest、sw.js、icon-180.png、icon-512.png）
    从解压后的文件夹里一起拖进去 → 下面 Commit changes 保持默认 → 点绿色 Commit changes
    （同名文件会自动覆盖成新版，不用删旧的）
 4. 等 1~2 分钟发布完成；README.txt 里写的 CACHE 版本已经改成 hwmanual-v1.3.0，不用手动改
 5. iPhone 上先打开一次「硬件成长」图标（此时可能还是旧界面，它在后台下载新文件）
    → 把 App 从后台划掉关掉 → 再点开一次，就是 v1.3 新界面
    （如果两次之后还是旧版：长按桌面图标 → 删除 App → Safari 重新打开网址 → 分享 → 添加到主屏幕）
 6. 学习进度保存在桌面图标自己的浏览器存储里：覆盖升级不会丢；删除图标重加会清空

============ 如果 github.com 打不开（备选） ============
 腾讯云 EdgeOne Pages 或 Cloudflare Pages（都免费）：
 新建项目 → 直接上传 → 把这个 ZIP（或解压后的文件夹）拖进去 → 部署完得到网址
 → Safari 打开 → 分享 → 添加到主屏幕

【本版 v1.3 内容】
 · 37 课 × 5 页 = 185 页（新增：MOS 管选型与驱动、运放与比较器进阶、电流检测、
   电池与充电管理、反激电源与隔离安全、CAN 与 RS485 总线、热设计与低功耗）
 · 28 张交互原理图（新增 PMOS 防反接、高边电流采样、运放跟随、反激电源、
   锂电池充电、CAN 收发器、迟滞比较器、步进电机驱动），共 130+ 个可点讲解点
 · 318 道题（课程 222 + 识图 56 + 综合 40），10 题 / 20 题挑战、错题本
 · 40 个元器件百科、12 个工程计算器
 · 以后每次改内容：换掉 index.html，并把 sw.js 里 CACHE='hwmanual-v1.3.0' 的版本号加一
   （比如 hwmanual-v1.3.1）再上传，手机才会认为有新版本。
