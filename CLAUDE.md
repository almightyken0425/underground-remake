# CLAUDE.md

本 repo 為 UndergroundRemake 產品的頂層 **Product git**。本產品為概念階段遊戲，尚無實作。

## 多層 git 結構

- **頂層 Product git：**
    - 即本 repo
    - 承載 `no1_product_initiation/`、`no2_product_planning/`
- **Module Design git：**
    - `no4_product_designs/` 容器目錄已預留，目前無 Design git
    - 本產品屬概念階段，尚未進入設計工件
- **Module Spec git：**
    - `no3_product_specs/no1_concept/`
    - 記錄 vehicle physics engine 等 module 的行為規格
- **Module Impl git：**
    - 尚無，本產品屬概念階段
    - auditor 盤點得 `CONCEPT_ONLY`

## 當前 module 註冊

- `no1_concept`
    - Design git：尚無
    - Spec git：`no3_product_specs/no1_concept/`
    - Impl git：尚無

---

## 目錄說明

- `no1_product_initiation/` — 提案層，placeholder，未來補產品心智模型與不可取代性論證
- `no2_product_planning/` — 需求與整合
    - `no1_requirements/no1_high_level_user_stories.md` — 高層 user stories
    - `no2_product_map/no1_module_analysis.md` — module 分析
    - `no3_dev_roadmap/no1_development_roadmap.md` — 開發 roadmap
- `no3_product_specs/` — Module Spec git 容器
- `no4_product_designs/` — Module Design git 容器（目前無 Design git）
- 專案管理已移出本 repo，位於 ai-company 的 `project/UndergroundRemake/`

---

## 歷史

本 repo 由原 UndergroundRemakeSpec 的平面 md 結構重組而來。原四份 flat md 已歸入對應決策框架層。

2026-05-15 配合四層 git 重構，將原 `no3_product_specs/` 重編為 `no4_product_specs/`、`no4_project_management/` 重編為 `no5_project_management/`，新增 `no3_product_designs/` 容器目錄。

2026-07-21 層重編號：spec 改回 `no3_product_specs/`、design 改為 `no4_product_designs/`、impl 改為 `no5_product_development/`；`no5_project_management/` 搬出產品，內容移至 ai-company 根 git 的 `project/UndergroundRemake/`。

---

## 撰寫規範

所有 .md 文件依循 `universal_writing_linter` skill 的通用政策。
