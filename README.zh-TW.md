<p align="center"><img src="assets/logo.svg" width="176" alt="Multi-Agent Collaboration Upgrade 專案標誌"></p>

# Multi-Agent Collaboration Upgrade

[English](README.md) · [Agent 快速入門](docs/agent-quickstart.md) · [通用 Agent 指引](AGENTS.md) · [巢狀科研技能](docs/nested-research-skills.md) · [驗證狀態](docs/validation-status-20261116.md)

這是一套供終端 Agent 使用的協作規則、離線相依任務規劃器與實驗性 TASK 執行碼。目標是結合 **cmux 的跨終端、跨工作區協調**與 **Herdr 的單一終端內部協作**，保留既有會話、可追溯交接和清楚的寫入責任。

**先從離線規劃器開始。** 本程式樹整合歷史規劃器與實驗性的 Codex／Claude 啟動、有限範圍 TASK 詢問及接續路徑。下方巢狀架構是目標工作流程，不代表此分支已實現全部能力。正式實驗驗收仍為 **業務 0/33、配對比較 0/15**；尚未證明原生多 Agent 協作的實際提速。

## 示範

<a href="https://youtu.be/wdnxgLSzQDc"><img src="https://i.ytimg.com/vi/wdnxgLSzQDc/maxresdefault.jpg" alt="交接要有證據" width="400"></a>
<br><sub>English / 繁體中文字幕 · 合成夾具</sub>

- [交接要有證據（0:30）](https://youtu.be/wdnxgLSzQDc)
- [六項離線傳輸測試（3:03）](https://youtu.be/TQ26dOofnvs)

兩支影片錄自穩定版倉庫 [lzhs1995/multi-agent-collaboration](https://github.com/lzhs1995/multi-agent-collaboration)，本沙盒已驗證的部分已併入該倉庫。影片未展示僅存在於本封存程式樹的程式碼。

## 執行離線範例

需要 Python 3.10 以上及 shell。這個範例不需要帳號、API Key、執行中的 Agent、cmux 或 Herdr。

```sh
git clone https://github.com/lzhs1995/multi-agent-collaboration-upgrade.git
cd multi-agent-collaboration-upgrade
python3 -B scripts/orchestration_planner.py validate --plan tests/fixtures/orchestration-plan.json
python3 -B scripts/orchestration_planner.py schedule --plan tests/fixtures/orchestration-plan.json
python3 -B scripts/orchestration_planner.py benchmark --plan tests/fixtures/orchestration-plan.json
```

2026-11-10 已在歷史規劃器實際執行這三條命令，全部正常結束；整合候選保留此範例：

| 命令 | 實際輸出 | 能證明的範圍 |
|---|---|---|
| `validate` | `PASS`，7 個節點 | 範例符合任務圖契約。 |
| `schedule` | `PASS`，5 個執行批次，其中 2 批可並行 | 相依關係、執行者及寫入範圍限制共同決定排程。 |
| `benchmark` | `offline_schedule_estimate`；790 → 600 秒、減少 24.051%、1.317 倍 | 由測試資料預設時長計算的排程估計，**不是 Agent 實際執行時間**。 |

規劃器不會因此派發任務、呼叫模型、安裝 hook 或啟動會話。範例中的會話標籤與輸入路徑只是測試資料，不得拿來證明真實身分。閱讀本倉庫也不需要執行繼承的 MAC 安裝器。

## 目標架構：向外協調，向內協作

![目標架構：cmux 工作區容納 Herdr 章節團隊，各章 supervisor 與 senior supervisor 協調。](assets/architecture.svg)

以包含四個核心章節的博士論文為例：每章使用一個 cmux 工作區，內含一個 Herdr 會話。章節主管（supervisor）將有明確範圍的工作交給執行者（executor），收取並整合成果。四個章節主管再跨工作區，與總主管（senior supervisor）共同處理全稿的定義、方法、證據及章節銜接。

| 層次 | 責任 | 本倉庫現況 |
|---|---|---|
| 終端內的 Herdr | 章內角色、局部交接、進度、審查與恢復 | 目標流程；此處未認證 Herdr 原生轉接器。 |
| 終端／工作區之間的 cmux | 找到正確主管、保留會話身分、傳遞跨團隊交接 | 目標外層；實際派發仍受所選固定控制器及原工作區契約限制。 |
| 共用協作規則 | 任務範圍、每個範圍單一寫者、收件、成果消費與有界審查 | 可閱讀並手動採用；自動強制執行取決於實際轉接器。 |
| 科研工作流程 | 來源忠實度、科學限制、章節驗收與全稿整合 | 由既有論文精煉助手掌管，不由終端執行環境取代。 |

cmux 與 Herdr 提供執行環境與操作能力，協作規則決定團隊如何使用它們。應保留**純 cmux 協作**、既有 [`multi-agent-collaboration`](https://github.com/lzhs1995/multi-agent-collaboration) 及**论文精炼助手／thesis-refiner** 兩套 skill。面向 Herdr 的內部規則模組可共用協作契約，遇到跨工作區交接時使用外層模組；不需要刪除或偷偷替換原 skill。

## 巢狀科研技能原始碼

本候選納入面向章內團隊的 [herdr-inner-collaboration](skills/herdr-inner-collaboration/SKILL.md)，以及面向章主管與總主管的 [cmux-outer-coordination](skills/cmux-outer-coordination/SKILL.md)。兩者共用一份[工作流程契約](references/nested-research/common-contract.md)與中性的[四章接口模板](templates/nested-research/four-chapters.json)。

[層次導航](docs/nested-research-skills.md)區分官方 Herdr 命令、可選的 Ravi 第三方介面橋接、既有 MAC 通訊 profiles、本次科研協作流程，以及 thesis-refiner 的科學／論文規則。保留 checkout 的相對目錄即可閱讀；這是原始碼交付，不代表安裝、角色登記、任務遷移或真實驗收。純 cmux 與原有兩套 skill 繼續保留。

## 四種合作模式

| 模式 | 工作方式 |
|---|---|
| 自由對等 | 全員對等提案、比較及交叉互評；寫入共用成果前先指定整合者。 |
| 主持派發 | 主控分派有界任務，統一收斂答案。 |
| 分工管理 | 頂層拆解規格，專精團隊各自負責明確成果。 |
| 閉環迭代 | 依序執行實作、審查、修訂，預先指定停止條件。 |

這些是可複用的工作流程選擇，不是目前規劃器已實作的四種執行模式。

## 五條協作規則

1. **交接可溯源。** 帶上任務／會話身分、目標、輸入與結果的雜湊、寫入範圍、下一步及驗收條件。收到通知、讀完正文與接受成果是三個不同事件。
2. **進度看得見。** 在進行中的已授權協作階段，至少每分鐘更新一次；工作停止時通知主管。計時器或狀態檔本身不能證明 Agent 已被喚醒。
3. **雙向能喚醒。** 只使用轉接器支援的插話或排隊方式；核對原會話新增的使用者訊息含通知的唯一標記。若通知指向正文檔案，另行驗真並完整讀取正文；排隊或通知收到不等於正文已讀取消費。
4. **審核有上限。** 先做一次範圍明確的審查，之後只複核已報問題，合計最多三輪。重試與恢復不重置原審輪預算。
5. **中斷能恢復。** 執行有副作用的動作前記錄意圖；結果不明時只讀回原次，不為了取得更清楚的結果而重發、重設會話或重做動作。

## Agent 與平台能力

任何能讀取檔案的 Agent 都可使用這些規則；具備 shell 與 Python 時，可執行確定性的離線規劃器。這不代表它的原生 CLI 已是受支援的任務執行目標。

| 客戶端 | 文件入口 | 離線規劃 | 原生傳輸與完整閉環狀態 |
|---|---|---|---|
| Codex CLI | [AGENTS.md](AGENTS.md) | 有 Python／shell 即可 | 繼承的 schema 含 `codex_cli`；仍須核實當前會話、投遞與 callback。 |
| Claude Code | [CLAUDE.md](CLAUDE.md) → AGENTS | 有 Python／shell 即可 | 繼承的 schema 含 `claude_code_cli`；仍須核實當前會話、投遞與 callback。 |
| Gemini CLI | [GEMINI.md](GEMINI.md) → AGENTS；無法匯入時手動讀取 | 有 Python／shell 即可 | 本分支無 Gemini 原生傳輸，**未驗證**。 |
| OpenCode 及其他 Agent | 明確讀取 [AGENTS.md](AGENTS.md) 和[快速入門](docs/agent-quickstart.md) | 有 Python／shell 即可 | 本分支無 OpenCode 原生傳輸，**未驗證**。 |

指令檔自動載入取決於客戶端及版本，尚未跨所有客戶端實測。schema 只接受 Claude／Codex 原生傳輸標籤，不得把不支援的客戶端改名來通過驗證。歷史原生流程需要 macOS 與 cmux；Linux 是離線測試目標，此版本未認證 Windows、tmux 或 ACP 互通。[ACP 清單](policies/acp-capability-matrix.json) 是帶日期的能力觀察，不是已實作的轉接器。

## 已交付與尚待驗證

狀態快照：**2026-11-15 UTC（UTC+08:00 當地為 2026-11-16）**。[驗證摘要](docs/validation-status-20261116.md)分別記錄原始碼／CI、一次實際嘗試、一次普通聯絡及科研證據；不因此授權安裝或更換控制器。

| 範圍 | 證據與界線 |
|---|---|
| 離線規劃器 | 歷史規劃器 [`4bedae2`](https://github.com/lzhs1995/multi-agent-collaboration-upgrade/tree/4bedae241ddf72a0194690e8cfbfcc8a9e75d77a)；上述三條離線命令已通過。 |
| 已納入的實驗性執行碼 | `a264ce0` 的啟動及原 TASK owner，加上 [`baa2641`](https://github.com/lzhs1995/multi-agent-collaboration-upgrade/tree/baa26418931cb488a99c0dad84ca8aa8261c7298) 的[詢問與接續能力](docs/task-capability-extension.md)。[該執行碼四組 CI 已通過](https://github.com/lzhs1995/multi-agent-collaboration-upgrade/actions/runs/42973333600)；本整合仍有獨立驗證界線。 |
| 章增量檢查器 | [PR #16](https://github.com/lzhs1995/multi-agent-collaboration-upgrade/pull/16)加入既有章決定、必要欄位及可選檔案位元組的離線檢查；格式通過不代表角色接受或科學驗收。 |
| 既有 tab 檢查 | [PR #17](https://github.com/lzhs1995/multi-agent-collaboration-upgrade/pull/17)修正原始 tab 目標共用 pane 時的檢查。[合併版本 `484c17d` 的四組 main CI 全數通過](https://github.com/lzhs1995/multi-agent-collaboration-upgrade/actions/runs/43723845611)；已結束的實驗仍保留原不可變程式碼與原次。 |
| 正式實驗驗收 | **已嘗試／觀察 1 次 pilot；通過仍為業務 0/33、pilot 0/3、配對 0/15。** 供應商配額 HTTP 403 導致 `HALTED`／`UNKNOWN_NO_REPLAY`；失敗保留在原分母，原始碼修正不重開原次。 |
| 原生聯絡與效率 | 一次普通聯絡在 host 完成後約 **0.122／145.052／1118.162 秒**分別收到通知、取得完整正文及產出回件。正文與回件超過 60 秒；此聯絡不屬正式實驗，沒有可比基線或實際提速證據。 |
| 科研連續性與採用 | 一次有界比較確認 **21/21 來源段落及 8/8 引文**保留。三段候選仍僅作支持材料，母稿採用 **0**；runtime 雜湊時序遺漏及結果閱讀缺十行仍明列於[摘要](docs/validation-status-20261116.md)。 |
| 巢狀章節團隊與恢復 | 四章角色仍未綁定；跨工作區團隊整合、正式 callback、三種可用性狀態及效率仍須端到端證據。 |

歷史規劃器細節見[排程文件](docs/ORCHESTRATION.md)、[離線驗證](verification/ORCHESTRATION-VALIDATION.md)及[繼承的原生 SKILL 契約](SKILL.md)。其中 `multi-agent-collaboration` 名稱與舊平台描述保留作歷史材料，不是覆蓋已安裝 skill 的指令。實際科研任務應使用當前已授權的領域 skill。

公開範例應採用可攜路徑與合成資料；憑證、私有逐字稿及帳號設定不應進入公開提交，詳見 [SECURITY.md](SECURITY.md)。[隱私清理範圍](docs/publication-privacy.md)記錄目前程式樹中已識別的個人路徑與端點移除、另外四份合成終端測試資料及測試專用的外部相依入口。較早的提交仍可取得；整個 Git 歷史的脫敏尚待處理。這些有限範圍變更不代表全面隱私稽核。

MIT。cmux、Herdr、Codex、Claude Code、Gemini CLI 與 OpenCode 均為獨立專案；本倉庫不代表其背書，也不保證所有版本均相容。
