# AutoBike bachelor thesis – LaTeX only

Thesis text of "Stereo VIO instead of LiDAR" (Marko Bezmalinovic, Daniel Lagnaux, ETH D-MAVT, Autonomous Systems Lab).
This repository holds **only** what Overleaf needs: `main.tex`, `references.bib`, `chapters/`, `appendix/`, `figures/`.

Lab journal, open points, knowledge base, results and scripts stay in `mbezmalinovi/Autobike-VIO-`.
That repository has more than 2000 files, which is above Overleaf's limit per project, so Overleaf could no longer sync it (its OP-248, 29 Dec 2026).
This repository was created from its commit `7c76991` (thesis files unchanged up to `4d6ee83`).

## Rules
- Overleaf ⇄ GitHub is manual: in Overleaf Menu → GitHub → **Pull** before editing, **Push** after editing.
- Keep this repository small: no result folders, no slides, no raw data. Only files that `main.tex` needs.
- One sentence per line in the `.tex` files; English (US spelling); numbers with `siunitx`; open values as `\tbd{...}`.
- No Overleaf comments or track changes (they are lost in the GitHub sync); use `% TODO` in the source.
- The list of yellow placeholders and the open decisions are in `Autobike-VIO-`: `docs/thesis_open_placeholders.md`, `docs/open_points.md` (OP-245 to OP-248).
