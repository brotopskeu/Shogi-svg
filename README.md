# ☗ Shogi-svg

Custom vector (`.svg`) piece sets for **Shogi** and **Shogi variants** (including **Mansindam**), designed for platforms like [pychess.org](https://pychess.org).

---

## ✨ Design Notes (CTK Variant Style)

* **Custom Pentagon Body:** Modified the traditional CTK Shogi tile proportions for a cleaner, more balanced silhouette.
* **Linear Gradient Border:** Added a custom SVG `linearGradient` stroke outline around the piece body for sharper contrast on any board theme.
* **Typography:** Set in **Klee One** for crisp, handwritten-style brush kanji readability.

---

## 📁 Repository Structure

* **Root (`/`):** Standard Shogi pieces (`0FU.svg` – `1UM.svg`)
* **`Ctk variant piece/`:** Custom CTK-styled kanji pieces for Shogi variants (such as Mansindam)
* **`Variant/`:** Additional variant piece SVGs

---

## 👀 Piece Preview (Standard Shogi Set)

| Piece | Sente (`0`) | Gote (`1`) | Promoted (`0`) | Promoted (`1`) |
| :--- | :---: | :---: | :---: | :---: |
| **King (`GY` / `OU`)** | <img src="0GY.svg" width="48"> | <img src="1OU.svg" width="48"> | <img src="blank.svg" width="48"> | <img src="blank.svg" width="48"> |
| **Rook (`HI` / `RY`)** | <img src="0HI.svg" width="48"> | <img src="1HI.svg" width="48"> | <img src="0RY.svg" width="48"> | <img src="1RY.svg" width="48"> |
| **Bishop (`KA` / `UM`)** | <img src="0KA.svg" width="48"> | <img src="1KA.svg" width="48"> | <img src="0UM.svg" width="48"> | <img src="1UM.svg" width="48"> |
| **Gold (`KIN`)** | <img src="0KIN.svg" width="48"> | <img src="1KIN.svg" width="48"> | <img src="blank.svg" width="48"> | <img src="blank.svg" width="48"> |
| **Silver (`GIN` / `NG`)** | <img src="0GIN.svg" width="48"> | <img src="1GIN.svg" width="48"> | <img src="0NG.svg" width="48"> | <img src="1NG.svg" width="48"> |
| **Knight (`KE` / `NK`)** | <img src="0KE.svg" width="48"> | <img src="1KE.svg" width="48"> | <img src="0NK.svg" width="48"> | <img src="1NK.svg" width="48"> |
| **Lance (`KY` / `NY`)** | <img src="0KY.svg" width="48"> | <img src="1KY.svg" width="48"> | <img src="0NY.svg" width="48"> | <img src="1NY.svg" width="48"> |
| **Pawn (`FU` / `TO`)** | <img src="0FU.svg" width="48"> | <img src="1FU.svg" width="48"> | <img src="0TO.svg" width="48"> | <img src="1TO.svg" width="48"> |

---

## 🎨 Naming Convention

* **`0` prefix:** First player (Sente / Black)
* **`1` prefix:** Second player (Gote / White)
* **Piece codes:** Standard CSA / Shogi abbreviations (`FU`, `KY`, `KE`, `GIN`, `KIN`, `KA`, `HI`, `OU`, `GY`, and promoted forms `TO`, `NY`, `NK`, `NG`, `UM`, `RY`).

---

## board preview

| 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| <img src="1KY.svg" width="48"> | <img src="1KE.svg" width="48"> | <img src="1GIN.svg" width="48"> | <img src="1KIN.svg" width="48"> | <img src="1OU.svg" width="48"> | <img src="1KIN.svg" width="48"> | <img src="1GIN.svg" width="48"> | <img src="1KE.svg" width="48"> | <img src="1KY.svg" width="48"> | **a** |
| <img src="blank.svg" width="48"> | <img src="1HI.svg" width="48"> | <img src="blank.svg" width="48"> | <img src="blank.svg" width="48"> | <img src="blank.svg" width="48"> | <img src="blank.svg" width="48"> | <img src="blank.svg" width="48"> | <img src="1KA.svg" width="48"> | <img src="blank.svg" width="48"> | **b** |
| <img src="1FU.svg" width="48"> | <img src="1FU.svg" width="48"> | <img src="1FU.svg" width="48"> | <img src="1FU.svg" width="48"> | <img src="1FU.svg" width="48"> | <img src="1FU.svg" width="48"> | <img src="1FU.svg" width="48"> | <img src="1FU.svg" width="48"> | <img src="1FU.svg" width="48"> | **c** |
| <img src="blank.svg" width="48"> | <img src="blank.svg" width="48"> | <img src="blank.svg" width="48"> | <img src="blank.svg" width="48"> | <img src="blank.svg" width="48"> | <img src="blank.svg" width="48"> | <img src="blank.svg" width="48"> | <img src="blank.svg" width="48"> | <img src="blank.svg" width="48"> | **d** |
| <img src="blank.svg" width="48"> | <img src="blank.svg" width="48"> | <img src="blank.svg" width="48"> | <img src="blank.svg" width="48"> | <img src="blank.svg" width="48"> | <img src="blank.svg" width="48"> | <img src="blank.svg" width="48"> | <img src="blank.svg" width="48"> | <img src="blank.svg" width="48"> | **e** |
| <img src="blank.svg" width="48"> | <img src="blank.svg" width="48"> | <img src="blank.svg" width="48"> | <img src="blank.svg" width="48"> | <img src="blank.svg" width="48"> | <img src="blank.svg" width="48"> | <img src="blank.svg" width="48"> | <img src="blank.svg" width="48"> | <img src="blank.svg" width="48"> | **f** |
| <img src="0FU.svg" width="48"> | <img src="0FU.svg" width="48"> | <img src="0FU.svg" width="48"> | <img src="0FU.svg" width="48"> | <img src="0FU.svg" width="48"> | <img src="0FU.svg" width="48"> | <img src="0FU.svg" width="48"> | <img src="0FU.svg" width="48"> | <img src="0FU.svg" width="48"> | **g** |
| <img src="blank.svg" width="48"> | <img src="0KA.svg" width="48"> | <img src="blank.svg" width="48"> | <img src="blank.svg" width="48"> | <img src="blank.svg" width="48"> | <img src="blank.svg" width="48"> | <img src="blank.svg" width="48"> | <img src="0HI.svg" width="48"> | <img src="blank.svg" width="48"> | **h** |
| <img src="0KY.svg" width="48"> | <img src="0KE.svg" width="48"> | <img src="0GIN.svg" width="48"> | <img src="0KIN.svg" width="48"> | <img src="0GY.svg" width="48"> | <img src="0KIN.svg" width="48"> | <img src="0GIN.svg" width="48"> | <img src="0KE.svg" width="48"> | <img src="0KY.svg" width="48"> | **i** |


---

## 👤 Author

Created by **[@brotopskeu](https://github.com)**
