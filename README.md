# ITHERLA Development Evidence｜開發證據

Public development-evidence ledger for ITHERLA, a local-first AI companion for everyday life under active development.

This repository publishes high-level product and technical concepts, milestone summaries, and cryptographic identifiers. It does not contain source code, private datasets, credentials, executable packages, proprietary algorithms, or complete architecture details.

這裡是 ITHERLA 伊瑟拉的公開開發證據庫。ITHERLA 是一款開發中的、本地優先的生活數位夥伴。

本庫公開產品與技術概念、里程碑摘要及雜湊識別碼，不包含原始碼、私人資料集、憑證、可執行安裝包、專有演算法或完整架構細節。

## Product Concept and Progress｜產品概念與開發進度

- [English | Product Concept and Development Progress](docs/PRODUCT_PROGRESS.en.md)
- [English | Public Technical Concepts](docs/TECHNICAL_CONCEPTS.en.md)

The progress pages track product direction, maturity, and dated milestones. The companion concept pages explain design choices without disclosing implementation details.

- [繁體中文｜產品概念與開發進度](docs/PRODUCT_PROGRESS.zh-TW.md)
- [繁體中文｜公開技術概念](docs/TECHNICAL_CONCEPTS.zh-TW.md)

進度頁記錄產品方向、開發成熟度與各里程碑日期；技術概念頁解釋設計取捨，不公開實作細節。

- [Bidirectional Feedback and Continuous Improvement｜雙向回饋與持續改進](docs/BIDIRECTIONAL_FEEDBACK.md)

## Product Direction｜產品方向

ITHERLA is designed so you can keep talking and working with the same Agent in the same chat, even when you switch between local, cloud, and hybrid model configurations. You can still open, review, and continue the chats you already use; switching models does not change existing data access. Actions remain subject to the usual authorization checks. The Agent's identity and governed memory do not belong to any one model. Everyday conversation, learning, creative work, and play are possible use cases. Games remain a planned validation scenario; any game interaction depends on user authorization, applicable game and platform rules, and verified capabilities.

ITHERLA 的設計目標是讓你即使更換本地、雲端或混合模式的模型引擎，也能在原本的聊天室和同一位 Agent 延續對話與協作。原本可用的聊天室仍可開啟、回看和續聊；切換不改變既有的資料存取範圍，操作授權仍依原有規則核對。Agent 的身分與受治理記憶不綁定於單一模型。日常對話、學習、創作和遊戲都是可能的使用場景。遊戲仍照原計畫驗收，任何實際遊戲互動都取決於使用者授權、適用的遊戲與平台規則，以及已驗證的能力。

## Current Maturity｜目前開發狀態

ITHERLA has a local Windows desktop UI prototype and an in-development cognitive core. The desktop prototype supports keeping messages and local previews beside the chat or in another window. Local inference has been tested through the desktop backend with isolated data; automatic chat replies, game control, and public release are not enabled.

ITHERLA 目前有本機 Windows 桌面介面原型和開發中的認知核心。桌面原型可邊聊天、邊在側邊或獨立視窗查看訊息和本機預覽。桌面後端已使用隔離資料驗證本地推理；一般聊天室尚未啟用自動回覆，遊戲控制與公開發行也尚未開放。

Latest checkpoint (2026-12-12): Tested local inference and visible-reply delivery through the desktop backend with isolated data. End-to-end memory recall is still in development. [Checkpoint hashes](evidence/2026-12-12_330c65b94845.md).

最新節點（2026-12-12）：使用隔離資料驗證桌面後端的本地推理與正文交付；端到端記憶召回仍在接線中。[節點雜湊](evidence/2026-12-12_330c65b94845.md)。

## Evidence Method｜開發證據如何留存

Checkpoint records publish Git commit and tree identifiers. Where separately archived, Git bundles, tracked-source snapshots, validation output, and SHA-256 manifests remain private and are not uploaded to this ledger.

These records support development continuity and later comparison. They do not independently prove authorship, originality, legal compliance, product safety, commercial readiness, or an immutable trusted timestamp.

節點紀錄公開 Git 提交與檔案樹識別碼。另行封存的 Git 備份、原始碼快照、驗證輸出與 SHA-256 清單均為私人資料，不上傳到本證據庫。

這些紀錄便於延續開發與日後比對，不能單獨證明作者身分、原創性、法規遵循、產品安全、商用就緒程度，也不等於不可篡改的可信時間戳。

## Partnerships and Sponsorship｜合作與贊助聯繫

For development sponsorship, strategic partnerships, research collaboration, or early product discussions, contact [itherla.project@gmail.com](mailto:itherla.project@gmail.com).

Please include a brief overview in your first email and leave out confidential information. If we need to exchange confidential material, we can first agree on how to share and protect it.

開發贊助、策略合作、研究交流或早期產品合作洽詢，請聯絡 [itherla.project@gmail.com](mailto:itherla.project@gmail.com)。

初次來信簡單說明來意即可，請勿附上機密資料。如需交換機密資料，可先約定傳送方式與保密條件。

## Repository Boundaries｜公開範圍與使用限制

- [Copyright, brand, and use notice](COPYRIGHT_AND_USE.md)
- [Contribution policy](CONTRIBUTING.md)
- [Security reporting scope](SECURITY.md)
- [Public-release readiness record](PUBLICATION_READINESS.md)

This repository shares ITHERLA's product direction, technical concepts, and development records. It does not provide source code or unpublished implementation details. Unless a file states otherwise, the published material is not open source and all rights are reserved. For commercial use of the ITHERLA name, logo, or visual assets, please [contact us](mailto:itherla.project@gmail.com) first.

This repository is a limited public record, not the product distribution channel. It accepts no source-code, model, dataset, prompt, architecture, or executable contributions at this stage.

- [著作權、品牌與使用說明](COPYRIGHT_AND_USE.md)
- [貢獻政策](CONTRIBUTING.md)
- [資安通報範圍](SECURITY.md)
- [公開發行準備紀錄](PUBLICATION_READINESS.md)

本庫公開的是 ITHERLA 的產品方向、技術概念與開發紀錄，不提供原始碼或未公開實作。除非個別檔案另有說明，公開內容並未採用開源授權，並保留所有權利。若想將 ITHERLA 的名稱、標誌或視覺素材用於商業用途，請先[聯繫我們](mailto:itherla.project@gmail.com)。

這裡是有限範圍的公開紀錄，不是產品下載管道。現階段不接受原始碼、模型、資料集、提示詞、架構或可執行檔的投稿。
