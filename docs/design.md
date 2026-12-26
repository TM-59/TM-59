# Profile design

<sub>プロフィールの README の見た目の決まり。配色・部品・動き・読みやすさと、案の比べ方と採った理由。</sub>

## 1. Theme

The header shows the four kinds of work in this account as four signal lanes, each drawn in its own shape:

| Lane | Shape | Why this shape |
|---|---|---|
| Local retrieval | a straight line through three nodes | documents pass through embedding and a local index to the source lines |
| Infrastructure | a square wave | plan and apply steps that bring declared and real resources back into line |
| Physics in C | a damped oscillation | the simulators are checked against theory, for example a phugoid period |
| Games | a run of jumps | a stand-in for a character moving through a level |

<sub>見出しは、この account の 4 つの仕事(文書検索・基盤・C の物理・ゲーム)を、それぞれの形の信号の線で描く。</sub>

## 2. Palette

One palette is shared by the header, the dividers, the link badges, the work icons and the language and activity images.
Neutrals follow GitHub's own page colours, so the images sit on the page without a visible box.

| Role | Light | Dark |
|---|---|---|
| Background | `#ffffff` | `#0d1117` |
| Line | `#d0d7de` | `#30363d` |
| Text | `#1f2328` | `#e6edf3` |
| Muted text | `#59636e` | `#9198a1` |
| Retrieval | `#0f766e` | `#2dd4bf` |
| Infrastructure | `#1d4ed8` | `#60a5fa` |
| Physics | `#b45309` | `#fbbf24` |
| Games | `#be123c` | `#fb7185` |

The header has a light and a dark file switched by `<picture>` and `prefers-color-scheme`.
Badges, icons and the divider are a single file each: they use the deeper accents with white marks, which read on both page colours.

<sub>中立色は GitHub の画面の色に合わせ、4 つの差し色を全部の絵で共通にする。見出しは明暗の 2 枚、札・区切りは両方で読める 1 枚。</sub>

## 3. Parts

| File | Use |
|---|---|
| `profile-assets/brand/hero-light.svg`, `hero-dark.svg` | header |
| `profile-assets/brand/divider.svg` | divider between groups of sections |
| `profile-assets/brand/badge-*.svg` | link badges under the header |
| `profile-assets/brand/icon-*.svg` | icons on the selected work cards |
| `profile-assets/brand/scene-index-*.svg`, `scene-orbit-*.svg`, `scene-island-*.svg` | three pseudo-3D scenes under the header, light and dark |

All of them are hand-written, fixed SVG files: system fonts only, no external references, no scripts.
They are served from this repository by relative path, and the README adds `?v=` with the first 10 hex digits of the file's SHA-256 so that a changed image gets a new URL and the image cache cannot show the old one.

<sub>手書きの固定の SVG を repo の相対パスで出す。外部の参照・スクリプト・外部フォントは使わない。README の URL に中身の版(?v=)を付ける。</sub>

## 4. Motion and accessibility

- Motion is CSS only (a pulse travelling along each lane, a marker on the divider) and stops under `prefers-reduced-motion: reduce`. The still frame keeps each pulse at a visible point.
- Every SVG has `role="img"` with a `<title>` and `<desc>`. The header and badges have a text `alt`; the divider and the card icons are decorative and have an empty `alt`, with the meaning carried by the text next to them.
- At narrow widths (a phone) the header hides its small Japanese lane labels by a media query inside the SVG, so the remaining text stays large enough to read.
- Numbers shown on the cards come from the simulators' own checks against theory. No count is shown on its own.

<sub>動きは CSS だけで、動きを減らす設定で止まる。全部の SVG に title/desc。スマホ幅では見出しの小さい日本語を隠す。数字は理論との照合の実測だけ。</sub>

## 5. Pseudo-3D scenes

Three scenes add depth under the flat header. Each one belongs to one lane and uses that lane's accent:

| Scene | Lane | How depth is drawn |
|---|---|---|
| Index | Local retrieval | isometric towers with a light top, a mid left face and a dark right face, soft blurred shadows on a grid floor, and one lit tower whose beam rises to a floating document card |
| Orbit | Physics in C | a sphere shaded by an off-centre radial gradient with a rim light and a highlight, a perspective grid that converges toward a horizon, and a moon whose orbit is split by clip paths so it passes behind the planet and then in front of it |
| Island | Games | isometric voxels painted back to front, grass on the top layer and earth below, water with shimmering ripples, a tree, a flag and a small hopping character |

The light and dark files are switched by `<picture>` like the header. Motion is CSS only (the beam, the moon, the ripples, the flag and the hop) and stops under `prefers-reduced-motion: reduce`; the still frame keeps the moon and the beam in view.
The scenes were captured in light and dark, with and without reduced motion, before they were added.

<sub>見出しの下に、3 つの仕事の色で奥行きのある絵を 3 枚置く。面の明暗・ぼかした影・遠近の格子・切り抜きで奥と手前を分けた軌道で立体に見せる。動きは CSS だけで、動きを減らす設定で止まる。</sub>

## 6. How the theme was chosen

Three headers were drawn and captured in light and dark at a desktop width (790 px content) and a phone width (358 px content):

| Option | Idea | Result |
|---|---|---|
| A. Orbits | four bodies on orbits around a centre | Attractive, but the meaning of each orbit lives only in a legend, and the legend labels collided at the chosen size. |
| B. Wave packet | a wave packet crossing a barrier above four stations | The station labels overlapped the wave and each other; the link from the picture to the work was weak. |
| C. Signal lanes | one lane per kind of work, each with its own signal shape | Chosen. Each shape says something true about the work, the labels sit next to their lane, and it stays readable at phone width. |

<sub>3 案(軌道・波束・信号の線)を明暗 × PC・スマホ幅で撮って比べ、絵と仕事の結び付きと読みやすさで C を採った。</sub>
