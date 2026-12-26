# wmp-artex —— 微信小程序自动化渗透 · ARTEX 插件（Linux）

把 WMP（微信小程序渗透工具）装进 ARTEX（AI 自主渗透平台）。装好后，**换一个要测的小程序只需要一条命令**，ARTEX 会自动完成两阶段测试：先对小程序本体做完整渗透，再对人工放行的域名做全量 Web 测试——两个阶段联动，把小程序里拿到的接口和凭据带到 Web 侧去打。

> 仅用于你已获授权的测试目标。

- **这份 README**：怎么装、手敲哪些命令。
- **`AI-DEPLOY.md`**：交给 AI 替你部署时，把这个文件给它（含微信 Linux 版安装、VNC、ARTEX 版本适配）。
- **`CHECKLIST.md`**：部署完的验收单。

---

## 一、装（只做一次）

### 让 AI 帮你装（推荐）

把整个 zip 连同这句话发给你的 AI：

> 读 `AI-DEPLOY.md`，按它把这套东西部署到这台服务器上，做完按 `CHECKLIST.md` 验收。

装的过程中 AI 会停两次等你：**给你微信 Linux 版的安装包**（本项目不分发微信，去微信官网 linux.weixin.qq.com 下载页拿 x86_64 的 .deb）、**扫码登录微信**。

### 自己装

```bash
# 前提：Ubuntu / Debian 服务器，root，ARTEX 已装好能登录；微信 Linux 版 .deb 已下载到服务器
sudo -i
mkdir -p /opt/wmp && cd /opt/wmp
unzip wmp-artex-*.zip && cd wmp-artex-*          # 之后都在这个目录（包根）下执行

apt install -y ./wechat_*_amd64.deb            # 1 微信（路径按实际改）

bash deploy/install-all.sh --check            # 2 先体检：看缺什么，不动手
bash deploy/install-all.sh                   # 3 全装：WMP 本体 + 微信桌面 + ARTEX 插件

export ARTEX_USER='<面板账号>' ARTEX_PASSWORD='<面板密码>'   # 4 插件那一段需要（第 3 步若已提示输入则跳过）
```

装完连桌面、登录微信：

```bash
# 在你自己的电脑上开一条 SSH 隧道（窗口保持不关），然后浏览器打开 http://127.0.0.1:6080/vnc.html
ssh -N -L 6080:127.0.0.1:6080 root@<服务器地址>
```

连上后桌面里有微信登录窗，**扫码登录**。之后服务器重启、桌面重启都不用再扫码。首次安装打印过一个随机 VNC 口令，建议改掉：

```bash
bash deploy/setup-desktop.sh --vnc-pass
```

最后确认一切就绪：

```bash
wmp-artex doctor
```

期望最后一行：`结论：一切就绪，可以 new-target`。（「appservice 会话：当前没有打开的小程序」是正常的——还没打开小程序。）

**硬件**：4 核、**内存 8GB 以上**、磁盘 20GB。实测 4 核 / 7.5GB 内存：两个任务合计 10 个 worker 跑了一下午，没有失败；并发 14 的任务跑了约 9 小时，ARTEX 内存峰值约 5GB、触到了给它的上限。所以 8GB 以下的机器同一时间只跑一个任务，默认 10 够用；要再往上调，先看 `free -m` 和 ARTEX 的内存占用；内存 16GB 以上再考虑 20。

---

## 二、日常：你只需要这几条命令

全部在服务器上执行。带 `<任务号>` 的，任务号是 `new-target` 最后打印的那个（`[5/5] 任务 6 已创建` 里的 6）。

| 我想…                                    | 敲这个                                                                                                                            |
| ---------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| **换一个要测的小程序**                   | `wmp-artex new-target`                                                                                                            |
| **看进度**                               | `wmp-artex task <任务号>`                                                                                                         |
| 看所有任务                               | `wmp-artex task`                                                                                                                  |
| **小程序窗口关了，重新打开后让任务继续** | `wmp-artex resume <任务号>`                                                                                                       |
| **体检说有故障，修它**                   | `wmp-artex repair`                                                                                                                |
| **调并发（加速）**                       | 建任务时定并发：`wmp-artex new-target --workers 16`；跑起来后改：`wmp-artex workers <任务号> 16`（在跑的任务要重启 ARTEX 才生效） |
| 不确定哪里不对                           | `wmp-artex doctor`                                                                                                                |
| **阶段一跑完后，放行阶段二的根域**       | `wmp-artex approve-web <任务号>`                                                                                                  |
| 阶段一卡住，想按已有资产提前放行         | `wmp-artex approve-web <任务号>`（open-web 只看清单不放行）                                                                       |

下面逐条说清楚。

### 1. 换目标：`wmp-artex new-target`

```bash
wmp-artex new-target
```

它会自己做五步，**只在第三步停下来等你**：

```
[1/5] 清理上一个目标的上下文：完成（daemon 已重启：pid …，端口 47900）
      ✔ 引擎服务 / ✔ 注入器服务 / ✔ 微信进程 / ✔ hook 注入 … 
[2/5] 注入体检：通过
[3/5] 等你打开新目标…
  现在没有运行中的小程序——请在 VNC 桌面打开目标小程序（最多等 30 分钟）…
```

**看到这一行，你就去 noVNC 桌面的微信里打开要测的小程序**，停在首页。之后命令自己继续：

```
[3/5] 新目标：wx0123456789abcdef（版本 29）
[4/5] 名称：某某小程序
      wmp 工作区已建好（登记 appid wx0123456789abcdef）：/opt/artex/data/tasks/7/wmp
[5/5] 任务 7 已创建，等 ARTEX 自己生成目标…
      目标：阶段一 6 条、阶段二 3 条（补了 3 个，清掉重复 1 条）
完成。任务按 10 个 worker 并发跑（要改：wmp-artex workers 7 <数值>）。小程序保持打开；阶段一跑完后守护会备好候选根域清单、停下来等你放行业务方根域（wmp-artex approve-web 7；看进度：wmp-artex task 7）——放行之前任务不会对任何域名做 Web 测试。
```

名称是从页面标题认出来的；认得不对，加 `--name`：

```bash
wmp-artex new-target --name "某某小程序"           # 指定名称
wmp-artex new-target --workers 6                   # 这个任务用 6 个 worker（默认 10；旧写法 --worker-count 是同一参数的别名，仍可用）
wmp-artex new-target --rules-file /path/厂商SRC规则.md   # 用目标厂商自己的漏洞收录标准
wmp-artex new-target --wait-minutes 120            # 等你打开小程序的时间放宽到 2 小时
```

几个要点：

- **上一个任务要先跑完**。它发现还有小程序任务在跑会拦住，避免两个任务的采集互相干扰。确实要带着跑，加 `--force`。
- **到 `[3/5]` 之前别关终端**。想放后台跑（关掉终端也继续等）：
  ```bash
  nohup wmp-artex new-target --wait-minutes 120 > ~/new-target.log 2>&1 &
  tail -f ~/new-target.log        # 看它的进度；看到「等你打开新目标」就去开小程序
  ```
- 建完任务后它会拉起一个后台守护（阶段一跑完后备好候选根域清单、挂「待放行」约束，然后停下等你 `approve-web`）。服务器重启后守护不会自己回来，重新拉起：`wmp-artex watch <任务号>`。
- **采集缓冲不用你管**。wmp daemon 会把采到的请求落在一个文件里（`~/.wmp/capture/requests.jsonl`），跑得越久越大；daemon 启动时要把它读回内存，太大了会被系统直接杀掉。所以第 1 步发现它超过 256MB，会先归档成 `requests.jsonl.archived-<时间>` 再重启 daemon，并打印「已归档到 …」。那是上一个目标留下的请求记录，确认不要了可以删。

### 2. 看进度：`wmp-artex task <任务号>`

```
$ wmp-artex task 6
任务 6「示例小程序 小程序+域名Web 联动渗透」 状态=running worker=10 目标 4/7 在跑=2
  发现：高 2 / 中 6 / 低 1 / 严重 0，共 9 条，待复核 8 条
  平台口径：意图 29 / 事实 46 / 发现 9 / 目标 7
  在跑意图 2 条：
    #7706 running 12-19 22:17  阶段一③-2f 续·Google 登录的 JWT 验签算法混淆决定性对照（承接已证 apple/login_v2 按 …
    #7723 running 12-19 22:35  阶段一③ 残余登记功能点收口：对 GET /wx… 等三个接口做鉴权三态对照并登记资产
  最近活动 12 秒
  [met    ] 认证与授权测试完成：…
  [met    ] 路由与流量采集完成…
  [open   ] 小程序 wmp 安全评估报告通过质量门禁…
  …
  闸门：waiting（档位 宽松，上限 20）
  小程序进程：在（pid 3003414、3003415）（只读进程表检查，不碰调试链路）
  采集恢复：未通知过
  （另有 1 条待审批记录是已登记范围的重复记账，可忽略：keyword wx0123456789abcdef）
```

看哪里：

- **`目标 x/y`**：阶段一 6 条 + 阶段二若干。阶段一的全 met 后，守护**不自动开闸**（1.3.0 起）：`闸门` 变成 `awaiting（待放行）`，后面列出候选根域清单并提示 `wmp-artex approve-web <任务号>`；你逐个确认放行后才变 `opened`，列出已放行的根域，阶段二开测。
- **`在跑意图`**：现在每条 worker 在做什么（最多列 8 条）。显示「无」不一定是出事——planner 两轮规划之间常有几分钟空档。
- **`最近活动`**：超过 10 分钟会标「⚠ 可能卡住」。先再等一轮，十几分钟还不动就 `wmp-artex doctor`。
- **`小程序进程：不在`**：窗口关了。动态采集类意图做不下去，需要你重开小程序（见第 3 条）。
- **「另有 N 条…重复记账，可忽略」**：正常现象，不用处理。阶段一期间守护自动批小程序后端域名；放行后收紧为只批放行根域之下的域名与范围内域名的解析 IP——planner 新发现的根域只进待审批、不自动批，要放就重跑 `approve-web --allow 新根域`（增量放行）。
- 发现都在 ARTEX 面板里看，带请求响应原文和复现步骤。

### 3. 小程序窗口关了：`wmp-artex resume <任务号>`

动态采集依赖小程序窗口开着。被你关了、被系统杀了、或者链路恢复时重建了运行时，窗口没了——**先去 noVNC 里重新打开那个小程序**，然后：

```bash
wmp-artex resume 6
```

```
已通知任务 6。planner 最迟在下一次规划唤醒（兜底约 10 分钟）后才会看到这条约束并派续采意图。
```

它会只读地检查进程表确认小程序真的开着，没开就停下：

```
没看到带该 appid 的小程序进程，先在 VNC 打开小程序再执行（只读进程表检查，不碰调试链路）。
```

开着的话往任务里写一条「采集恢复」约束。planner 看到后会给没做完的采集目标派续采意图，**接着之前的进度补**，不会从头来。

- 守护在跑的话通常不用你敲：它每 30 秒看一眼进程表，小程序重新出现时自动通知。`resume` 是给守护没在跑、或你不想等的时候用的。
- `--dry-run` 只看它会写什么。

### 4. 链路坏了：`wmp-artex repair`

```bash
wmp-artex check          # 只体检，看哪里不对
wmp-artex repair         # 一条命令修
```

`check` 遇到这类情况会直接告诉你：

```
 ✘    运行时根进程   pid 2647445 已成僵尸（<defunct>）——调试链路实际已断，注入器还在对它重试  → 一条命令修复：wmp-artex repair
结论：有故障项
```

`repair` 做的事：停注入器 → 重启 VNC 桌面会话（微信随之重启，登录态保留）→ 等微信和运行时回来 → 重启引擎与注入器 → 等 hook 装好 → 再体检一遍：

```
$ wmp-artex repair
修复运行时根进程（会重启 tigervncserver@:1 与 wmp-engine / wmp-injector）
  1. 停 wmp-injector：完成
  2. 重启桌面会话 tigervncserver@:1：完成
  3. 等微信与新的 WeChatAppEx 运行时根进程出现（最多 90 秒）…
     微信已带起，新的运行时根进程 pid 3068794
  4. 重启 wmp-engine 与 wmp-injector：完成
  5. hook 已装上（状态 hooked），运行时根进程 pid 3068794
修复动作完成，再跑一次体检：
 ✔    引擎服务           wmp-engine.service=active
 ✔    注入器服务          wmp-injector.service=active
 ✔    微信进程           wechat pid 3068889，WeChatAppEx 12 个
 ✔    运行时根进程         pid 3068794（状态 S）
 ✔    hook 注入        hook 已装好（pid=3068794），可以打开小程序了
 ✔    小程序包缓存         16 个包缓存
 ✔    CDP 连接         ok=true  connected=true  wsUrl=ws://127.0.0.1:62000  reused=true  transient=false
 !    appservice 会话  当前没有打开的小程序
结论：链路健康
```

全程约半分钟。

- 你已经自己把微信重启过了：`wmp-artex repair --skip-desktop`（只重启引擎与注入器）。
- 用的不是默认的 `tigervncserver@:1`：`--vnc-unit <单元名>`。
- 桌面会重启，**noVNC 页面会断开，刷新重连即可**；小程序窗口会关掉，之后要重新打开目标小程序并 `resume`。
- `check` 碰到「daemon 不在 + 采集缓冲文件过大」会直接判负并提示 `wmp-artex reset`，不去拉起 daemon（拉一次要吃几 GB 内存）。

### 5. 加速：`wmp-artex workers <任务号> [数值]`

**换目标时就可以定并发（推荐，不用重启）**：

```bash
wmp-artex new-target --workers 16            # 这个任务用 16 个 worker（默认 10）
```

任务已经建好，想改并发：

```
$ wmp-artex workers 8                        # 只看当前并发
任务 8 并发数 10；平台默认 10（每个任务的工作 agent 数，不是上限）
调整：wmp-artex workers 8 <数值>。并发越高内存涨得越快，调之前确认机器内存够。任务已经在跑时，改完要重启 ARTEX 才生效。

$ wmp-artex workers 8 12                     # 调成 12
```

改完看输出的「接口回读」是新值还是旧值：

- **回读就是新值**：`已把任务 8 的并发数设为 12。` —— 新值已经在生效。

- **回读还是旧值**——这个任务正在 ARTEX 内存里（运行中或暂停中），新值没生效，按三步重启。实测（ARTEX 0.4.8）：已经加载在内存里的任务一直用启动时读到的旧值，暂停再恢复也不刷新，只有 ARTEX 重启后才按新值派工：

  ```
  已提交（HTTP 200）：并发数 12 已写入 ARTEX，但接口回读仍是旧值 10——这个任务已经加载在 ARTEX 内存里，ARTEX 只在启动时读并发，新值现在不生效。
  让它生效（三步）：暂停任务 → 重启 ARTEX（systemctl restart artex.service）→ 恢复任务；之后用 wmp-artex task 8 看「worker=12」。
  ```

  暂停 / 恢复没有插件命令：在 ARTEX 面板里点暂停 / 恢复，或调接口 `POST /api/tasks/<任务号>/control`，body 分别是 `{"action":"pause"}` / `{"action":"resume"}`。重启约 10 秒；暂停时在跑的意图会退回队列，恢复后从头执行。

- **实用结论**：任务一经开始跑，改并发基本都是第二种情况，直接按三步做；想省事就在换目标时用 `new-target --workers N` 一次定好。

- 并发数只有「至少 1」这一条硬校验，没有上限校验。给 0 或负数会在动任何东西之前就报错（不清上下文、不建任务）：`并发数（--workers）至少 1，给的是 0。`

- ARTEX 面板设置里的两个值各管各的：`workers` 是「每个任务并发运行的工作 agent 数量」的**默认值，不是上限**（单个任务可以设得比它大）；`task_concurrency_limit` 是「最多同时运行几个任务」，与每个任务几个 worker 无关。

- **内存**（实测 4 核 / 7.5GB）：两个任务合计 10 个 worker 跑了一下午，没有失败；并发 14 的任务跑了约 9 小时，ARTEX 自身内存峰值约 5GB、触到了 systemd 给它设的上限（触发过一次内核的内存回收，被杀的是混在它进程组里的零散进程）。默认 10 就是按这个留了余量的值：8GB 以下的机器同一时间只跑一个任务；要再往上调，先看 `free -m` 和 ARTEX 的内存占用，内存 16GB 以上再考虑 20。ARTEX 的内存随并发和运行时间增长，重启后会降回来；长时间大并发跑，给 `artex.service` 设内存上限（如 `systemctl set-property artex.service MemoryMax=5G`）比让整机 OOM 好。整机内存耗尽时系统会先杀小程序进程，任务反而中断。

- **并发调太高会撞模型限流**：实测 23 个 worker 同时请求时触发了模型中转的账号级限流（HTTP 429，之后约半小时所有模型调用失败）。worker 开始成批报模型错误 / 429，那是模型侧限流，把并发降回来等冷却——不是插件或网络的问题。

### 6. 放行阶段二：`wmp-artex approve-web <任务号>`

1.3.0 起「开闸」改成人点名。阶段一 6 条目标全部 met 后，守护**不再自动授权**，只做两件事：调 `prepare_web` 备好候选根域清单（按档位分「建议放行 / 待确认 / 第三方 / 内网」，每个根域带子域数 / 接口数 / 来源意图 / 接口样本 URL），往任务挂一条「阶段二待放行」约束，然后停下等人——`wmp-artex task <任务号>` 显示 `awaiting`，守护日志有醒目提醒。为什么收这么紧：2026-12 一次实测里，反编译代码里抽出来的第三方 SDK 接口也被当成了「有接口证据」，把一家无授权供应商的根域自动放行进了阶段二——「接口证据」分不清流量真实抓到还是代码硬编码，「是不是业务方」机器判不了，只能人来。放行之前任务不会对任何域名做 Web 测试。

**开闸 = 你在服务器上跑 `approve-web`，逐个确认**：

```bash
wmp-artex approve-web 6                        # 交互逐个确认：y=放行，n=否决，a=其余全部按建议，回车=按建议
wmp-artex approve-web 6 --dry-run              # 只打印将放行 / 否决的清单，不动手
wmp-artex approve-web 6 --allow 某业务.com,某业务.net     # 非交互放行；可点候选之外的根域，没点到的候选视为否决
wmp-artex approve-web 6 --allow 某业务.com --deny 某供应商.top   # --deny 写进约束留审计
wmp-artex approve-web 6 --yes                  # 全部按建议（不做交互）
```

确认时看接口样本——第三方 SDK 的路径一眼能认出来。放行动作：把放行根域与其解析到的公网 IP 登记进任务范围（解析到内网段的跳过、单独列出来）+ 写一条「阶段二放行」白名单约束（含否决清单、第三方清单、「不得以代码里出现自行认定业务方」）+ 旧的开闸 / 放行约束改成「已作废」前缀留审计 + 撤掉「待放行」约束；`闸门` 变 `opened`，守护看到人放行过就自动退出，阶段二开测。一个都没放行则保持待放行，改主意随时重跑。

放行后 planner 在阶段二里再发现的新根域（从代码 / 响应里挖出来的）只进待审批、**不自动批**。增量放行 = 重跑 `approve-web <任务号> --allow 新根域`。

```bash
wmp-artex open-web 6                     # 只看候选清单并提示用 approve-web——1.2.1 及以前它是开闸命令，现在不授权任何东西
wmp-artex open-web 6 --include 某静态资源域.com    # 点名记进候选口径，approve-web 会用上
wmp-artex revoke-web 6                   # 撤回：自动登记的与人工放行的范围一并清掉、放行约束全删，恢复「阶段二尚未开闸」的禁令
```

档位（`--grant broad|strict|manual`，默认宽松）只是候选清单里的**建议默认项**，不再是授权本身：宽松 / 严格档=有接口证据的根域建议放行（只在代码 / 配置里出现过、没有接口落上去的归「待确认」）；全手动档=全部待确认。候选清单受 `--max-root-domains`（默认 20）约束，超出的部分归待确认。第三方基础设施（内置清单：微信 / 腾讯、主流云厂商、CDN、统计 SDK、应用商店、支付渠道等）与内网地址只标注、不进交互候选；建议不等于放行，最终测哪些全看你在 approve-web 里点头的那份清单。

### 7. 兜底：`wmp-artex doctor`

不确定哪里不对就先跑它。它检查三块：`wmp` 命令、ARTEX 接口与插件各部件（技能、提示词、模板、规则）、调试链路（引擎、注入器、微信进程、hook、CDP、小程序会话），每项给 ✔ / ! / ✘ 和处理提示。

---

## 三、一次任务的时间线

```
你：wmp-artex new-target ──► 等你开小程序 ──► 你在 noVNC 打开 ──► 建好任务
                                                             │
ARTEX 阶段一：静态打底 → 路由与流量采集 → 七类测试 → 报告     │  小程序窗口保持打开
            （中途窗口关了：重开 + wmp-artex resume N）        │
                                                             ▼
守护：阶段一 6 条目标全部 met → 备好候选根域清单、停下等放行（闸门 waiting → awaiting）
你：wmp-artex approve-web N → 逐个确认放行业务方根域（闸门 awaiting → opened，守护随后自动退出）
                                                             │
ARTEX 阶段二：放行根域的全量 Web 测试 + 把小程序阶段的凭据拿到 Web 侧验证
                                                             （纯 Web 测试，不依赖小程序窗口）
                                                             ▼
                                                       任务状态 done，发现进 ARTEX
```

实测参考：一个 1MB 出头的小程序，两阶段合计十几小时、约 300~650 条意图。

---

## 四、出问题时

| 现象                                                               | 怎么办                                                                                                                                                                                                     |
| ------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `new-target` 停在 `[3/5]`，提示「当前运行的还是旧目标 …」          | 桌面里还开着上一个小程序。关掉它，打开新的                                                                                                                                                                 |
| `new-target` 报「这些小程序任务还没跑完」                          | 上一个任务还在跑。等它完，或确认要并行时加 `--force`                                                                                                                                                       |
| `new-target` 停在 `[1/5]`，`daemon 未能启动（退出码 -9）`          | daemon 被系统强杀，多半是内存不够：上一个目标留下的采集缓冲文件太大，daemon 启动时读不进内存。`new-target` 现在会先把它归档；仍然失败就按输出里的下一步处理，`dmesg \| grep -i oom` 能看到内核的杀进程记录 |
| `check` 报 `采集缓冲 ✘`                                            | 同上一条的原因，daemon 还没起来：`wmp-artex reset`（归档过大的缓冲文件并重启 daemon），再 `wmp-artex check`                                                                                                |
| `task` 显示 `小程序进程：不在`                                     | 重开目标小程序，然后 `wmp-artex resume <任务号>`                                                                                                                                                           |
| `task` 闸门显示 `awaiting`、备注「阶段二待放行」                   | 正常：阶段一跑完了，等你 `wmp-artex approve-web <任务号>`；放行后阶段二才开测                                                                                                                              |
| `task` 里「最近活动」超过十几分钟                                  | 先 `wmp-artex doctor`；再不行看 ARTEX 面板该任务的活动流                                                                                                                                                   |
| 体检报 `hook 注入 ✘` / `运行时根进程 ✘`                            | `wmp-artex repair`                                                                                                                                                                                         |
| noVNC 页面打不开                                                   | SSH 隧道窗口还开着吗；服务器上 `systemctl is-active tigervncserver@:1 novnc-wechat` 是否都 active                                                                                                          |
| 桌面里微信没启动                                                   | `wmp-artex repair`（会重启桌面会话）；仍不行看 `~wechat/.config/openbox/autostart` 里是否有 `wechat &`                                                                                                     |
| 微信升级后体检报偏移问题                                           | `wmp-artex check`：缺偏移会自动推导（几分钟）；失败按它的提示，或见 `WMP-pentest-automation/偏移提取工具/SKILL.md`                                                                                         |
| 整机很卡 / 小程序进程被杀（`dmesg` 里有 `Out of memory`）          | 内存不够：降并发（比如 `wmp-artex workers <任务号> 6`）                                                                                                                                                    |
| `workers` 改了并发，但 `task` 里 `worker=` 没变 / 在跑的意图数没涨 | 任务已经在跑，ARTEX 只在启动时读并发：按第 5 节三步，暂停 → 重启 ARTEX → 恢复                                                                                                                              |
| worker 成批报模型错误 / HTTP 429，意图大量失败                     | 模型中转限流（并发太高触发）：把并发降回 10 以内，等冷却（约 30 分钟）后在面板任务详情页对「被拦 / 出错意图」点「全部重跑」                                                                                |
| 想换下一个目标                                                     | 等当前任务 `done`，再 `wmp-artex new-target`                                                                                                                                                               |
| ARTEX 是二开版本，某一步报 HTTP 错误                               | 见 `AI-DEPLOY.md` 第 9 节的接口对照与适配流程                                                                                                                                                              |

---

## 五、命令速查

```
wmp-artex new-target [--name 名称] [--workers N] [--rules-file 路径] [--wait-minutes 分钟]
                      [--appid wx…] [--grant broad|strict|manual] [--max-root-domains N] [--force] [--dry-run]
                      # 档位只是候选清单的建议口径（broad=有接口证据的建议放行，manual=全部待确认），不等于授权
wmp-artex task [任务号] [--probe]          # 看进度；--probe 实际探一下调试链路（采集进行中别频繁用）
wmp-artex resume <任务号> [--when "月-日 时:分"] [--dry-run]
wmp-artex workers <任务号> [数值] [--dry-run]    # 任务在跑时改完要重启 ARTEX 才生效
wmp-artex repair [--vnc-unit 单元名] [--skip-desktop] [--dry-run]
wmp-artex check                            # 只做链路体检
wmp-artex reset                            # 只清上一个目标的上下文（new-target 的第 1 步）；daemon 的采集缓冲过大时先归档
wmp-artex doctor                           # 全量体检
wmp-artex approve-web <任务号> [--allow 根域,…] [--deny 根域] [--yes] [--dry-run]
                                          # 人工放行阶段二（1.3.0 起的开闸方式）；增量放行=重跑加 --allow 新根域
wmp-artex open-web <任务号> [--grant …] [--max-root-domains N] [--include 根域] [--exclude 根域] [--dry-run]
                                          # 只看候选根域清单并引导去 approve-web，不授权任何东西
wmp-artex revoke-web <任务号>               # 撤回放行：范围与放行约束全清，恢复「尚未开闸」
wmp-artex scope <任务号> [--dry-run]        # 批准待审批里的第一方后端域名（阶段一期间守护自动批；放行后收紧为只批放行根域之下的）
wmp-artex watch <任务号>                    # 重新拉起守护（服务器重启后）
wmp-artex install [--dry-run] [--skip skill,prompts,template,rules,link] [--artex-dir 目录]
wmp-artex uninstall                         # 还原 ARTEX；skill 文件默认保留
```

所有命令都支持 `--json`（给程序读）与 `--api` / `--user`（ARTEX 不在默认位置时）。面板密码走环境变量 `ARTEX_PASSWORD`，交互终端里则提示输入；不写文件。

---

## 六、它装了什么、怎么卸

插件只用 ARTEX 自己的机制、走它的公开接口，不改 ARTEX 的代码和数据库：

| 部件               | 是什么                                                                                                                                              |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| 技能 `wmp-pentest` | ARTEX 的 worker 按它写的流程调 `wmp` 命令（装进 ARTEX 的技能库）                                                                                    |
| 提示词片段 ×4      | planner / worker 提示词里带标记的增量段落：两阶段派意图规则、授权闸门怎么配合、上游线索承接、小程序任务怎么跑。别人的提示词改动一律不动，可卸载还原 |
| 任务模板           | ARTEX 界面里多一条「小程序 + 域名 Web 两阶段联动（WMP）」，手工建任务时参考                                                                         |
| 漏洞收录规则       | 一份通用的收录标准；`new-target --rules-file` 可换成目标厂商自己的                                                                                  |
| 命令 `wmp-artex`   | 软链到 `/usr/local/bin/wmp-artex`                                                                                                                   |

卸载：`wmp-artex uninstall`（摘掉提示词片段、解绑可见性、删模板与软链；技能文件默认保留，要删加 `--remove-skill`）。WMP 本体与桌面卸载：`bash WMP-pentest-automation/linux/install-services.sh --uninstall`、`systemctl disable --now tigervncserver@:1 novnc-wechat`，再删 `/opt/wmp`。

---

## 七、装进自己二开的 ARTEX

插件在 ARTEX 0.4.8 上完整实测。二开版本改了接口、改了 agent 名字时怎么适配，流程和接口对照表在 `AI-DEPLOY.md` 第 9 节。最短路径：`bash artex/install.sh --dry-run` 看环境探测的输出 → 按对照表改 `wmp_artex/artex_api.py`（接口）或 `prompts/manifest.json`（agent 名与锚点）→ `python3 tests/test_prompts.py && python3 tests/test_gate.py` 全过 → `wmp-artex doctor` 全绿。

默认值（并发、闸门模式、放行档位与上限、技能对哪些 agent 可见）在 `plugin.json`。并发默认值同时写在三处（`wmp_artex/cli.py` 的 `DEFAULT_WORKERS`、`plugin.json` 的 `defaults.worker_count`、`templates/linked-task.json` 的 `worker_count`），必须一致，`python3 tests/test_gate.py` 有一项核对（`test_new_target_default_workers`）。

---

## 八、已知边界

- **小程序只能由人打开**，每次换目标都要你在桌面里点一下；采集途中窗口关了也要你重开。
- **调试链路偶发冻结**。长时间路由采集后可能卡住，ARTEX 的 worker 会自行恢复，但恢复会关掉小程序窗口，之后要重开并 `resume`。
- **名称是猜的**（取自页面标题），不对就用 `--name`。
- **第三方识别靠一张清单**，认不出所有第三方，尤其合作方域名——所以 1.3.0 起没有任何根域会被自动授权，机器只出候选清单，放不放全由人在 `approve-web` 里确认（第三方 / 内网只标注、不进交互候选）。看清单：`wmp-artex task <任务号>` 或 `wmp-artex open-web <任务号>`；要加：`approve-web --allow`；要收回：`revoke-web`。
- **有目标被放弃时闸门停着等你**。阶段一某条目标被 planner 标为「放弃」时（放弃不等于测完），守护不自动放行——`task` 里会标出来，看过之后要不要带着这个缺口放行，由你在 `wmp-artex approve-web <任务号>` 里决定。
- **很贵**。全量跑一个目标是数小时到十几小时的 LLM 调用。并发（`workers`）和根域上限（`--max-root-domains`）是最直接的两个旋钮。并发默认 10，是在 7.5GB 内存的机器上留了余量的值。
