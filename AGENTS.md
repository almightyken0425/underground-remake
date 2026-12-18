# UndergroundRemake 產品規則

- 本 repo 是產品的 Product git
- 產品目前是概念階段遊戲
- 目前沒有 Design git
- 目前沒有 Impl git
- 路線圖中的引擎屬規劃。已登記的 `no1_concept` 僅有概念規格，不能據此宣稱程式或效能已驗證。

## 多層 git 結構

- Product git 承載提案與規劃層
- Spec git 位於 `no3_product_specs/no1_concept/`
- Design 容器目前預留
- Impl 尚未建立
- 依公司 `company-impact` 核對模組配對，來源為 `~/Doc/ai-company/company_control/data/products/products_registry.md`。

---

## 目錄責任

- `no1_product_initiation/`
  - 目前是 placeholder
  - 未來承載產品心智模型
  - 未來承載不可取代性
- `no2_product_planning/`
  - 承載高層 user stories
  - 承載 module 分析
  - 承載開發 roadmap
- `no3_product_specs/`
  - 承載獨立 Module Spec git
- `no4_product_designs/`
  - 預留 Module Design git
- 專案管理位於工作區根層

---

## 原生工作規則

- 任何改動先使用 `product-scope`
- Markdown 改動使用 `doc-markdown`
- Spec 文件改動先使用 `code-spec`
- 不得假設 Design 或 Impl 已存在
- 新增下游前先補上游對應
- 跨層 branch 名稱必須一致
- 配對 commit 內容必須一致

---

## 歷史脈絡

- 本 repo 由平面 Markdown 結構重組
- 舊文件已歸入決策框架
- 專案管理已移至工作區根層
- 現行層編號自 2026-07-21 生效

---

## 相容與漂移控制

- `AGENTS.md` 是本目錄的規則真相
- `CLAUDE.md` 只保留 Claude Code 入口
- 產品規則不得複製回相容入口
- 漂移檢查確認相容入口只含導向規則

## ai-company 共用入口

從獨立 Git 或 worktree 工作時，先核對 `~/Doc/ai-company/AGENTS.md`，再按需要讀取公司方法。

- 產品規劃用 `~/Doc/ai-company/.agents/skills/company-product/SKILL.md`。
- 修改前依 `~/Doc/ai-company/.agents/skills/company-impact/SKILL.md` 核對實際影響。
- 規格工作用 `~/Doc/ai-company/.agents/skills/company-spec/SKILL.md`。
- 跨層唯讀審查用 `~/Doc/ai-company/.agents/skills/company-alignment/SKILL.md`。

公司來源缺失時，繼續本 Git 可獨立完成的通用工作。列明缺口，只暫停依賴公司規則的操作。
