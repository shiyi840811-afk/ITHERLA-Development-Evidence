# ITHERLA | Bidirectional Feedback and Continuous Improvement

**雙向回饋與持續改進**

Published / 發布日期: 2026-12-07

What matters in long-term collaboration is not just whether an Agent remembers what you said. It is whether the Agent can apply today's correction next time, so you do not have to explain it again. ITHERLA is designed so that users and Agents can correct misunderstandings together, and actual results can change earlier judgments.

長期和 Agent 協作，重要的不只是它記得你說過什麼，而是它能不能把你今天的修正用在下次，讓你不用一直重講。ITHERLA 的設計是讓使用者與 Agent 可以互相補充或修正理解，也讓外部世界的實際結果有機會改變原先的判斷。

## How Feedback Works｜回饋怎麼運作

**Feedback goes both ways.** The Agent can share an observation or suggest another approach. Users can correct a misunderstanding, change direction, or decline a suggestion. Not every conversation needs to become a task.

**使用者與 Agent 互相回饋。** Agent 可以提出觀察或替代做法；使用者可以糾正理解、改變方向，也可以不用採納建議。不是每段對話都要變成任務。

**Actual results can change a judgment.** The Agent distinguishes what happened from what it expected. New observations can revise earlier conclusions; conflicting or incomplete evidence can stay unresolved.

**實際結果也能修正判斷。** Agent 不以自己原先的預期當成結果。新觀察可以修正舊經驗，但有矛盾或看不清楚時，不必急著下定論。

**Experience carries forward. Permissions do not expand.** Useful experience can be retained as memory or a skill, together with the conditions where it applies. It can inform what the Agent does differently next time, but any action still requires valid authorization for that action.

**經驗可以延續，權限不會隨之增加。** 有用的經驗可以保留適用條件，整理成下次能參考的記憶或技能。下次碰到相似情況，可以調整做法；是否能執行，仍取決於當下有效的授權。

## Concept Architecture｜概念架構圖

```text
User <------ goals, corrections, and discussion -----> Agent
                                                         |
                                           proposal and current scope
                                                         |
                                                         v
                                              Permission / Stop Boundary
                                                         |
                                               authorized action only
                                                         v
External World <-------------------------------------- Action
     |
     +-- observations and results --> Context and Evidence
                                            |
                                  governed experience
                                            |
                                            v
                                  Memory / Skills --> Future Collaboration
```

## Example｜使用情境

Say you ask an Agent to organize clips from your game streams. You first ask it to sort by capture date, then switch to grouping by stream session. A tool report shows that some file dates no longer match the original sessions after the clips were imported from another computer. Next time, the Agent can group clips by session and list any it cannot match, instead of forcing them into groups by date. Remembering that correction does not give it permission to move or delete the original files.

例如，你請 Agent 整理遊戲直播剪輯的素材，一開始說按擷取日期排序，後來改成按實況場次。工具回報顯示，有些檔案從其他電腦匯入後，日期已經對不上。下次整理時，Agent 可以先按場次辨認，並把無法配對的檔案列出來，不再沿用擷取日期硬分。它可以記住這次怎麼修正，但不因此取得移動或刪除原檔的權限。

## Scope｜設計邊界

**Knowing more and doing better do not grant permission to do more.** This document describes an architecture direction. The example illustrates the intended experience, not a verified product result. Continuous improvement means revising and reusing what the Agent learns through collaboration. It does not mean that the model trains itself, rewrites its own governance rules, or necessarily improves every time.

**知道得更多、做得更好，不代表有權做得更多。** 本文描述的是架構方向；上面的例子用於說明預期體驗，不是正式產品的實測結果。這裡的「持續改進」指協作經驗可被修正和再利用，不指模型自行訓練、改寫自己的治理規則，或保證每一輪都會進步。
