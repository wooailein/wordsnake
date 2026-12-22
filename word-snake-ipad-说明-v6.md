# 单词贪吃蛇 · iPad 触控版 · v6 开发文档

`word-snake-v6.html` —— 单文件、零依赖、可离线。v5 的全部玩法与存档原样保留，在此基础上按六个方向升级。

**基线**：v5（1506 行，93,980 字节）→ v6（2048 行，125,954 字节）；`diff` 767 行（删除 59 行、新增 601 行，另有 107 行改动行按 diff 计入两侧）。

---

## ① 美术：按关卡主题换棋盘与字母配色

| 改动 | 口径 |
|---|---|
| 棋盘底色 | 每关一个底色，见 `LEVEL_THEMES[i].bg`（如 Lv.1 蓝 `#eaf3fb`、Lv.3 食物 `#fdf0ec`、Lv.12 金 `#faf3dd`）。 |
| 棋盘点缀 | 每关一种 canvas 手绘小图形（`deco` 字段），画在棋盘四角、透明度 0.10，纯装饰：Lv.1 铅笔、Lv.2 爪印、Lv.3 蛋糕、Lv.4 爱心、Lv.5 骰子、Lv.6 太阳、Lv.7 书、Lv.8 球、Lv.9 时钟、Lv.10 巴士、Lv.11 星星、Lv.12 皇冠。未用 emoji。 |
| 字母方块配色 | 目标 / 下一个 / 干扰三色全部从 `LEVEL_THEMES` 派生（`tcol` / `ncol` / `dcol`），`draw()` 不再写死蓝绿。 |
| 保留 v5 | 蛇头表情（吃对眯眼笑+轻跳 500ms、吃错皱眉+抖动）、吃字母弹跳+粒子（560ms）、过关标题弹入+光效。 |

## ② 音效：扩充音效库 + 独立开关 + 背景音乐

| 项目 | 口径 / 默认值 |
|---|---|
| 音效库 | WebAudio 合成（无 `setTimeout` 排音，用 AudioContext 时间偏移）：`good` 答对、`bad` 答错、`click` 点击、`hint` 提示（784+988Hz）、`arp` 拼对琶音（523/659/784/1047）、`levelup` 升级 fanfare（5 音）、`win` 通关 fanfare（7 音）。微信下沿用原 base64 路径（good/bad/up 三档映射）。 |
| 开关拆分 | 设置 sheet 内独立项：**音效**（默认开）、**朗读**（默认开）、**朗读语速**（三档：慢 0.65 / 标准 0.78 / 快 0.95，默认标准 0.78）。原工具栏“音效 开”按钮已隐藏，改为“⚙ 设置”入口，不挤爆工具栏。 |
| 背景音乐 | WebAudio 合成五声音阶循环（262/294/330/392/440…），每 480ms 一音，音量 0.015；**默认关**，设置里可开/关。暂停、切后台、隐藏时停；恢复时只在开启且正在玩时续。 |
| 持久化 | 新 key `word-snake-settings-v1`（JSON：`{sfx,speak,rateIdx,bgm,buzz}`）；旧 key `word-snake-sound` 仍兼容读取（`off` → 音效关），新 key 优先于旧 key。 |

## ③ 互动：点击转向 + 按压反馈 + 吃错指向提示

| 项目 | 口径 |
|---|---|
| 点击棋盘转向 | 点相对蛇头的格子取主轴方向（横纵取绝对值大者）；忽略点蛇头/同格、忽略反向。滑动与方向键保留。触屏轻点与鼠标点按都走 `click` 处理；`pointerup`/`touchend` 后 250ms 内的 click 忽略，避免一次轻点被处理两次。 |
| 按钮按压反馈 | 点击方向键/提示/速度/设置/成就时调 `buzz(12)` + 短暂 `.pressed` 亮边。`navigator.vibrate` 有才生效，**iOS Safari 无 Vibration API，静默降级，不能承诺 iPad 上有震动**（设置里有震动开关，默认开，仅控制“有 API 时是否震”）。 |
| 吃错指向提示 | 吃到干扰字母或顺序不对的字母时，除底部文字外，棋盘上从蛇头向目标字母画脉冲箭头 + 目标光晕，约 **1.2 秒**（`setGuide()`，`guide.until=now+1200`），由独立 fx 循环驱动重绘。 |

## ④ 成就系统（全新，独立存档）

- 存档 key：`word-snake-ach-v1`，结构 `{words:{en:{mean,ts}}, badges:{id:ts}, stars:{lv:n}, days:{date:n}, streak, lastDay, totalWords}`。**不动原存档** `word-snake-save-v2` / `word-snake-best-v1`。
- 入口：顶栏“🏅 成就”按钮（工具栏另有一个同功能按钮），sheet 内三个签：**单词图鉴 / 徽章 / 家长统计**，首页不拥挤。
- 单词图鉴：拼对的词解锁卡片（英文 + 中文），点卡片重听发音（走朗读开关与语速）。
- 徽章（9 枚）：`first-word` 首次拼对；`perfect-level` 零失误通关（一关内不掉命、不吃干扰字母）；`streak-3` 连续学习 3 天；`streak-7` 连续 7 天；`day-5` 单日 5 词；`day-10` 单日 10 词；`vocab-20` 累计 20 个不同词；`vocab-50` 累计 50 个不同词；`all-clear` 走完 12 关全通关。
- 关卡星级：通关一关时结算，**公式：3 星起步；本关有失误 −1；用过提示 −1；本关平均每词 >30 秒 −1；最低 1 星**。存每关最高星，不被更低分覆盖。
- 家长统计面板：累计词汇量（不同词数）、最高分（读 `word-snake-best-v1`）、学习天数（有记录的天数）与连续天数、总拼对词数、徽章数（x/9）、关卡星级合计、复习池待复习词数。

## ⑤ 可玩性：复习池 + 自适应难度 + 双模式

| 项目 | 口径 / 默认值 |
|---|---|
| 复习池 | 新 key `word-snake-review-v1`，结构 `{items:{en:{mean,reason,count,last}}}`。进池条件：**吃到干扰字母**（reason `wrong`）或**本词用时 >20 秒**（reason `slow`）。复现规则：**每关首词**（`levelDone===0`）或**约每 3 词**（自上次复习词后已出 2 词）时，若池中有本关可出的词，优先复现 1 个；复习词不计入 `usedWords` 去重。复习通过后：`count>1` 降权 −1，`count===1` 移出池。注意：池键按传入原样存，游戏内传入的词一律大写，`pickReviewWord` 按大写比对。 |
| 难度自适应（会话内，退出即重置） | 连续 **3 词零失误** → 提速 10%（`adaptFactor×0.9`，下限因子 0.7；`stepMs` 另有硬下限 140ms）。一词内错 **≥3 次** → 下一词干扰字母 −1（`distractDelta`，下限 −3）且减速 10%（`adaptFactor×1.1`，上限 1.3）。错次计：吃干扰字母、顺序不对、撞墙/撞自己、限时超时都算。 |
| 模式选择 | 独立 key `word-snake-mode-v1`，设置 sheet 内切换，**默认普通**。普通：原规则。**零压力**：无生命限制，掉命只重置蛇身、不进失败结算，生命显示为 ∞。**限时挑战**：每词 **45 秒**倒计时（顶部显示剩余秒数），超时算掉 1 命并换词；暂停/恢复后本词重新计 45 秒。模式切换下一词生效，不破坏原存档。 |

## ⑥ 健壮性：定时器集中清理 + 布局边界

- `clearTimers()` 一处清理全部定时器/动画帧：`hintTimer`（提示 120ms interval）、`autosaveTimer`（5 秒自动保存）、`bgmTimer`（480ms）、`orientTimer`（横竖屏 220ms 延时）、主循环 `raf`、`fxRAF`、`confettiRAF`。调用点：暂停、重开、确认重开、新局、通关、失败、切后台（`visibilitychange` 隐藏时先停 BGM 再暂停）。`startAutosave()` / `startBgm()` 带“已存在则不再建”守卫，杜绝双重 interval。唯一未登记的 `setTimeout` 是按钮 `.pressed` 亮边的 140ms 一次性视觉定时器，不影响逻辑。
- 布局：`layout()` 在 `vh<520` 时加 `body.short` 收紧控件高度（方向键 44px、工具 40px 等）。实测边界（见 _t16）：任务所列 9 组（宽 320/375/548/694/834/1024/1180 × 高 320~820）棋盘均 ≥200px 且不超限；**仍超限：竖屏短高 375×400 与 320×360**——棋盘钳在 200px，但页面仍需 200+436=636px 高，会竖向滚动，属 iPad 分屏极端尺寸的已知局限（横屏 wide 分支不受此限）。

## 硬约束（均保留）

单文件、零外部依赖、零网络请求（除微信下原有有道 TTS 外）、可 AirDrop 在 iPad Safari 离线运行；`SAVE_KEY='word-snake-save-v2'` 与 `BEST_KEY` 结构不破坏，v5 存档可直接在 v6 继续（`load()`/`restore()` 未动）；ES2017 语法（无 `?.` / `??`）；无原生 `prompt`/`confirm`/`alert`；图标不用 emoji 做关键信息（棋盘装饰用 canvas 简单图形；按钮上已有的 emoji 不动）。

## 测试结果

| 测试 | 内容 | 结果 |
|---|---|---|
| `tests/_t14.js` | 成就+图鉴+星级+家长统计 | 51/51 通过，exit 0 |
| `tests/_t15.js` | 复习池+自适应+双模式+timer清理 | 8/8 通过，exit 0 |
| `tests/_t16.js` | 点击转向+指向提示+设置持久化+分屏 layout 边界 | 108/108 通过，exit 0 |
| smoke（puppeteer-core + headless Chrome，`?debug`） | v5 基线：BFS 走棋拼对一词 | 通过，零 JS 报错 |
| smoke（同上） | v6：BFS 走棋拼对一词 + 成就/设置层能打开 | 通过，零 JS 报错 |
| 运行日志 | `tests/run-log-v6.md` | 见该文件 |

测试方法：Node 抽取 v6 唯一 `<script>` 块，用桩 DOM/Canvas/localStorage/speechSynthesis/AudioContext 跑（`_t14`/`_t15`/`_t16` 各自带桩）；smoke 用真 headless Chrome 跑 `WordSnake` debug API。

**其余 4 套测试未重跑项**：本项目 v4/v5 时期的旧测试（_t2/_t3/_t4/_t6/_t8/_t9/_t10/_t11/_t12/_t13）在本工作区不存在，未重跑——v6 未改核心判定逻辑（吃字母/结算/存档路径与 v5 相同），但旧套件未在本机复核，如实记录。另外 `_t15` §4 指出 `distractDelta=-3` 档在常规流程中不可达（干扰字母减到 0 后场上已无干扰字母可吃），属防御性钳制。

## 已知局限

- iOS Safari 无 Vibration API，按钮震动在 iPad 上不生效，只能视觉反馈；不要承诺 iPad 有震动。
- 背景音乐默认关，需用户在设置里手动开；微信下 BGM 走 WebAudio 合成，未经真机微信验证。
- 竖屏短高 375×400 / 320×360 仍需竖向滚动（见上）。
- 复习池键按传入原样存，游戏内一律大写；直接调 debug API 传入小写词时匹配不上。
- 限时模式暂停再恢复，本词倒计时重新计 45 秒（不是接着扣）。
- 图鉴/徽章/星级只在本地存档，换设备不迁移；成就面板未做导出。

## 在 iPad 上怎么打开

与 v5 相同：把 `word-snake-v6.html` 用 AirDrop 发到 iPad → 选择“用 Safari 打开”；或电脑 `python -m http.server 8080` 后 iPad Safari 打开局域网地址；加到主屏幕后全屏运行。v5 存档可直接继续；想清空点“重新开始”，或在 Safari 设置里清除网站数据。

## 文件

- `src/word-snake-v6.html` —— 当前版本（v6），单文件
- `src/word-snake-ipad-说明-v6.md` —— 本文档
- `src/word-snake-v5.html` —— v5 基线（未动）
- `tests/_t14.js`、`tests/_t15.js`、`tests/_t16.js` —— v6 自动化验证
- `tests/run-log-v6.md` —— 测试运行日志
- `smoke.js` —— puppeteer 真机 smoke 脚本（v5 基线与 v6 共用）
