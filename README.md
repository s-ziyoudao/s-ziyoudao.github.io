# 字游岛

给 3–8 岁小朋友的汉字识字小岛（Pad / 手机 / 桌面 PWA，可离线使用）。

线上地址：<https://s-ziyoudao.github.io/>

## 现在有什么

- **六座小岛（3 阶段 × 2 岛）**：1-1 芽芽坡 → 1-2 叮咚谷 → 2-1 暖阳屋 → 2-2 云朵镇 → 3-1 彩虹坡 → 3-2 风铃谷。
  - 1-1 芽芽坡已导入统编版一年级上册 300 个会认字（8 单元 41 课）。其中 30 个有完整内容（字义、记忆句、2 个词语、例句），270 个为拼音轻量条目。
  - 其余 5 座小岛目前字表为空，显示「待解锁 / 字宝宝准备中」。
- **认字流程**：进入字页面立即开口（听字 + 例词短句，如「你，你好的你。」，并预载下一段语音）→ 认一认 → 写一写（真实笔迹描红、笔顺演示、写对判定）→ 用一用（完整字：句子填空；轻量字：听音找字）。
- **分享卡片**：每个字的学习页（右上角分享按钮）与每首古诗详情页（「分享卡片」）都能生成竖版图文卡片——字卡（大字、拼音、字义、例词短句）或诗卡（题目、朝代作者、逐句拼音与诗句、小诗意、想一想），**下方带平台二维码**（扫码打开该字/该诗页面）与「字游岛」品牌；支持「保存到相册」（手机端调起系统分享/存储图像，桌面端下载 PNG；也可长按/右键图片保存）。
- **自动奖励**：写好一个字立即自动收下字果（写字完成效果与「笔顺练习」一致：写对啦 + 彩带 + 「写得真棒 +N 颗星」提示，不弹表扬弹层）；「小朋友真棒！」语音、弹层彩带与爱心都在「用一用」答对后出现。跳过写字时，在「用一用」答对后自动收取并庆祝。
- **小诗园**：50 首启蒙古诗（四季 / 山水 / 田园 / 童趣 / 情意 5 类），逐句拼音、点句听读、听全诗（先读题目、朝代和作者）；**完整听完一遍自动领取星星**（首次 +2、再完整读一遍 +1），不需要手动点打卡按钮；得星时弹出带彩带的「+N 颗星」弹窗。
- **小脚印日历**：**横向月历**（周一至周日 7 列），默认展示最近一个月（当前月）；点 ‹ › 可向前翻看上个月、上上个月，翻到当前月时「下个月」不可再往后，并可一键「回到本月」。显示每天新学字数、达成目标金色描边、已读诗/游戏小圆点、当日详情，以及连续学习 / 累计天数 / 当月新学 / 已读古诗统计。
- **字果园**：300 个字果卡位、奖章、小岛筛选（未解锁小岛筛选禁用）。
- **玩一玩**：听音摘星、汉字捉迷藏、笔顺练习册；**所有获得星星的地方统一为「彩带 + 星星数量弹窗」**（古诗读完、笔顺练习每写对一个字、游戏结算、识字奖励弹层都显示本次获得的星星数量）。
- **家长中心**：算术门、六岛进度、学习报告、每日学习时长控制（默认 15 分钟，可选 10/15/20/30 或自定义 1–180 分钟）、iPhone / iPad / Mac 安装说明、学习记录导出/导入备份、重置进度（带确认）。
- **每日学习时长**：达到当天时长上限后，孩子再进入**新汉字**前会被拦下，显示并语音播放「今日学习时间已到，明天再来吧」；家长可以调整时长，复习已经学过的字和读古诗不受限制。
- **离线**：`vite-plugin-pwa` 预缓存页面与全部音频；首次打开并安装后可离线使用。
- **声音**：1249 条离线 mp3——300 字字音（单字音以晓晓 Xiaoxiao 为主，轻声字与乌/蛙保留晓伊 Xiaoyi；多音字用同音字/语境保证读音，如 乐 yuè、为 wèi、数 shù、长 cháng、只 zhī、子 zǐ、还 hái、校 xiào；+保留旧字羊/虎）、300 条提示语、300 条例词短句、词语 60、句子 32、古诗 200 句 + 50 条题目/朝代/作者、欢迎语、表扬语「小朋友真棒！」、时长提醒「今日学习时间已到，明天再来吧」；用微软 Edge TTS 神经语音（晓伊 / 晓晓）生成。详见 [docs/AUDIO.md](docs/AUDIO.md)。

> 内容真实口径：270 个轻量字只有拼音、笔顺、字音、例词短句、听音找字，没有字义 / 记忆故事 / 多个词语 / 例句；5 座小岛尚未填字。详见 [docs/CONTENT.md](docs/CONTENT.md)、[docs/POEMS.md](docs/POEMS.md)。

## 本地运行

环境：Node.js 20+（当前用 v24）、npm。

```bash
npm install
npm run dev          # 开发：http://localhost:5173
npm run build        # 类型检查 + 构建到 dist/
npm run preview      # 本地预览构建产物：http://127.0.0.1:4173
npm run test:e2e     # Playwright 端到端回归（需要先起 preview）
```

首次跑 E2E 需要本机有 Playwright 的 Chrome（`tests/e2e.mjs` 用 `channel: 'chrome'`）。

## 安装到设备（PWA）

线上站点为 HTTPS，支持添加到主屏幕 / 安装为应用：

- **iPhone / iPad（Safari）**：打开 <https://s-ziyoudao.github.io/> → 点分享按钮 → 「添加到主屏幕」→ 添加。之后从主屏幕图标进入，断网也能用。
- **Mac（Chrome / Edge）**：打开站点 → 地址栏右侧的安装图标（或菜单「安装字游岛」）。
- 也可在应用内「家长中心」查看同样的安装提示；首次打开请先点「翻开故事」并允许声音。

## 版本号

- 发布版本格式：`vYYYY.MM.DD.HHmmss`（北京时间），例如 `v2026.12.31.222421`。
- **每次 `npm run build` 自动按当前时间生成新版本号**，无需手动改文件；如需固定/复现某次构建，可用环境变量覆盖：`APP_VERSION=v2026.12.31.222421 npm run build`。
- 版本号显示在 **家长中心页脚**（`家长中心 → 页面底部`），同时构建产物根目录会生成 `/version.json`（`{ "version": "...", "builtAt": "..." }`），部署后可直接访问 `https://s-ziyoudao.github.io/version.json` 核对线上版本。
- 构建时版本号会进入前端产物与 Service Worker 缓存清单，因此每次发布都会产生新的资源哈希并触发 PWA 更新。

## 分享卡片与二维码

- 入口：字的学习页顶部「分享」图标（`data-testid="char-share"`）；古诗详情页工具条「分享卡片」（`data-testid="poem-share"`）。
- 卡片在浏览器端用 Canvas 实时绘制，不需服务器：字卡 1080×1440 PNG（大字 + 拼音 + 字义 + 例词短句/词语 + 二维码），诗卡 1080×1560 PNG（题目 + 朝代作者 + 4 句拼音与诗句 + 小诗意 + 想一想 + 二维码）。
- 二维码由 `qrcode-generator` 生成并直接画在卡片上，内容为该字/该诗在字游岛上的页面地址（如 `https://s-ziyoudao.github.io/#/learn/天`、`https://s-ziyoudao.github.io/#/poems/yonge`），扫码可直接打开对应内容，同时展示平台地址 `s-ziyoudao.github.io`。
- 保存：弹窗内点「保存到相册」——桌面端直接下载 PNG（文件名如 `字游岛-字卡-天.png` / `字游岛-诗卡-咏鹅.png`）；手机/平板等触屏设备优先调用系统分享面板，可「存储图像」到相册，若浏览器不支持则回退为下载；也可以长按/右键预览图保存。
- 分享消耗：生成图片时只读取本机内容与二维码库，不联网、不上传数据。

## 每日学习时长

- 家长中心 →「每日学习时长」：默认 **15 分钟**，可点选 10 / 15 / 20 / 30 分钟，也可自定义 1–180 分钟；设置实时保存到本机（`dailyLimitMinutes`）。
- 今日学习时长由应用自动累计（学习页、章节页、字果园、小游戏页；页面不可见时不累计），达到上限后的当天：
  - 进入**新汉字**（尚未学过的字）前显示提醒页「今日学习时间已到，明天再来吧」，并自动播放语音 `public/audio/ui/time-up.mp3`，可点「再听一遍」。
  - 提醒页可「回到小岛」或「去字果园复习」；已经学过的字仍可进入复习，不受时长限制。
  - 第二天 0 点后按新的一天重新累计；在家长中心修改时长后立即生效。
- 重置学习记录时，每日学习时长恢复为默认 15 分钟；导出/导入备份会一并保存与恢复该设置。
- 语音文件：`public/audio/ui/time-up.mp3`（`zh-CN-XiaoyiNeural`，rate -6%，4.21 秒），已加入离线预缓存。

## 部署（GitHub Pages）

线上由 GitHub 组织 `s-ziyoudao` 的用户站点仓库 `s-ziyoudao/s-ziyoudao.github.io` 提供。**`dist/` 本身是独立 git 仓库**，部署只推送 `dist/` 里的构建产物，不推送项目根目录：

```bash
npm run build
cd dist
touch .nojekyll          # vite build 会清空 dist，每次重建后要重新创建
git add -A
git commit -m "deploy 字游岛"
GIT_TERMINAL_PROMPT=0 git -c credential.helper=osxkeychain push origin main
```

> - 不要 push 项目根目录；根目录没有配置远端。
- `npm run build` 会自动把根目录的 `README.md` 与 `version.json` 生成进 `dist/`（由 `vite.config.ts` 插件完成），因此 dist 仓库里始终有最新的 README，无需手动复制。
> - 学习记录保存在浏览器 `localStorage`（`ziyoudao.progress.v1`），重新构建 / 部署不会覆盖用户已学记录；不同访问地址（如本机预览与线上）各存各的。
> - 服务端无法访问外部网络时无需配置；GitHub Pages 直接托管静态文件。

## 内容与资源

| 内容 | 位置 | 说明 / 命令 |
| --- | --- | --- |
| 六岛与 300 字 | [src/data/curriculum.json](src/data/curriculum.json) | 校验：`node scripts/validate-content.mjs` |
| 1-1 分组（8 单元 41 课） | [src/data/charGroups.json](src/data/charGroups.json) | 由导入脚本生成 |
| 旧 32 字完整内容快照 | [src/data/legacy-rich.json](src/data/legacy-rich.json) | 仅导入脚本使用 |
| CSV 导入脚本 | [scripts/import-grade1-csv.mjs](scripts/import-grade1-csv.mjs) | `node scripts/import-grade1-csv.mjs`（**重建式**，会覆盖手工补全，补全后勿重跑） |
| 例词短句（300 条） | [src/data/charExamples.json](src/data/charExamples.json) | 校验：`node scripts/validate-examples.mjs` |
| 古诗 50 首 | [src/data/poems.json](src/data/poems.json) | 校验：`node scripts/validate-poems.mjs` |
| 笔顺数据 | `src/data/strokes/`（300 字） | `node scripts/copy-strokes.mjs` |
| 音频（离线 mp3） | `public/audio/**` | 重新生成见 [docs/AUDIO.md](docs/AUDIO.md)：`generate-audio.mjs`、`generate-grade1-audio.mjs`、`generate-example-audio.mjs`、`generate-poem-audio.mjs`、`generate-poem-intro-audio.mjs`（需要联网与 Edge TTS / `edge-tts`） |

## 数据与隐私

- 全部学习进度、设置、日历、古诗打卡只存在本机浏览器 `localStorage`（key：`ziyoudao.progress.v1`），不上传服务器，无账号体系。
- 重新构建 / 部署**不会**清空记录；同一浏览器、同一配置下同一网址（`https://s-ziyoudao.github.io/`）会一直沿用。
- 但浏览器存储按「浏览器 + 用户配置/容器 + 网址来源」隔离：
  - iPhone / iPad 上「添加到主屏幕」的独立应用与 Safari 标签页各存一份；删除旧主屏幕图标会连同它的记录一起删除，重新添加是全新的空记录。
  - Mac 上 Safari「添加到程序坞」、Safari 标签页、Chrome / Edge 安装的应用/快捷方式、不同浏览器或访客模式之间互不共享记录；只有同一浏览器的同一配置下，普通标签页与桌面快捷方式才共享。
  - 旧快捷方式如果指向过别的地址（如早期隧道地址、localhost 或其它域名），也属于不同来源。
- 为此家长中心提供「**备份与恢复**」：可导出 `字游岛学习记录-YYYY-MM-DD.json`，在旧快捷方式/旧浏览器里导出，再到新的快捷方式/设备里导入即可迁移。导入会覆盖当前设备记录（有确认）。
- 家长中心「清空学习记录」会清空本机记录（有二次确认），建议清空前先导出备份。
- 应用会请求浏览器持久化存储（`navigator.storage.persist()`），降低被自动清理的概率；但清除站点数据、无痕模式、删除快捷方式/卸载应用仍会清除记录。

## 已知限制

- 270 个轻量字暂无字义、记忆故事、多个词语、例句及对应词语/句子音频；只提供拼音、字音与例词短句、描红、听音找字。
- 1-2、2-1、2-2、3-1、3-2 五座小岛尚未填字（锁态）。
- 语音为神经 TTS 合成，未逐条人工听审；单字音已按声调走向自动核查并修正误读（详见 docs/AUDIO.md 第 15 节）：291 条改用晓晓单字，8 个多音字用同音字 proxy、乌/蛙与 9 个轻声字保留晓伊；多音字仍建议发布前抽听。
- 古诗多音字/古音由 TTS 决定，读音约定见 [docs/POEMS.md](docs/POEMS.md)，未请外部语文专家审订。
- Safari / iPad 真机与完全离线安装流程尚未在真机逐项验证；自动化测试在 Chromium 下运行。
- 旧验收报告中的部分改进项（弹层焦点循环/Esc/背景 inert、极矮横屏布局、少量对比度与触控目标）仍可作为后续优化项。
- `scripts/generate-audio.mjs` 仍按旧 32 字口径编写；重跑前需先适配（当前 300 字语音由 `generate-grade1-audio.mjs` 等脚本生成）。

## 目录结构

```
src/
  pages/        首页、章节、学习、字果园、古诗、日历、游戏、家长中心
  components/   Momo、IslandArt、WritingStudio、RewardModal、Confetti 等
  data/         curriculum / charGroups / charExamples / poems / strokes / types
  state/        progress（localStorage 持久化）
  lib/          audio、quiz、pinyin、calendar、sfx 等
  styles/       tokens + 各页面样式
public/audio/   chars / prompts / examples / words / sentences / poems / ui
scripts/        导入、校验、笔顺、语音生成脚本
tests/e2e.mjs   端到端回归
docs/           内容、语音、古诗说明与验收截图
dist/           构建产物（独立的 GitHub Pages 部署仓库，勿手改）
```
