# EE PDF — Mobile-First PDF Manual Library

**A PDF shelf that lives in a Git repository.** Upload a file, and a GitHub Actions workflow rebuilds the catalogue and publishes it — no server, no database, and nothing to install locally.

[**Live demo**](https://junguk2163007-ops.github.io/eepdf/) · MIT licensed · Built with Python, PDF.js, and GitHub Actions

## What it is

Technical reference material usually arrives as a pile of PDFs spread across chat apps and email. This project turns the `pdfs/` folder of a repository into a browsable library: categories and subcategories are plain folders, the index is generated on every push, and the whole thing opens in one tap on a phone.

Anyone with a link can read it. Adding a document takes three clicks in GitHub's web interface — no Git client, no Python, no deployment step on your machine.

## Features

- **Folders are the taxonomy** — `pdfs/03_측정·점검/` becomes a category, a nested folder becomes a subcategory. Anything placed directly in `pdfs/` or in `pdfs/미분류/` goes to **Unclassified**, which always sorts last — so you never have to decide where a file belongs before uploading it.
- **Generated index** — `build.py` walks the tree and writes `manifest.json`:
  - natural ordering (numeric prefixes such as `01_` sort the files but are stripped from displayed titles)
  - Unicode NFC normalization, so Hangul filenames saved by macOS match the ones loaded in the browser
  - page counts via `pypdf` (optional)
  - cover thumbnails at two sizes via `PyMuPDF` (optional, cached and skipped when unchanged)
  - stable "added" dates — reuses the previous manifest date when a file's size is unchanged, otherwise the file's last Git commit date, so the **NEW** badge does not flicker when a file is simply re-downloaded
- **Graceful degradation** — without `PyMuPDF` the reader draws covers in the browser; without `pypdf` page counts are omitted. Neither is required to publish.
- **Phone-first reader** — `viewer.html` renders PDFs with PDF.js, with page jump, zoom, download, and a reading progress bar.
- **Browse and search** — recently added shelf, category cards with cover art, a "pending sort" queue for unclassified files, and search by document name.
- **One-commit deployment** — on every push to `main`, the workflow installs the build dependencies, regenerates `manifest.json`, copies only the published assets into `_site`, cache-busts the stylesheet with the commit SHA, and deploys to GitHub Pages.
- **Installable** — web app manifest, theme color, and icons, so the library can be added to the home screen.

## Adding a document

1. Open `pdfs/` and pick a category folder — or `pdfs/미분류/` if you are unsure.
2. **Add file → Upload files**, drop the PDF, and commit.
3. The site updates in a minute or two; progress is visible in the **Actions** tab.

Moving a file between folders on GitHub moves it in the library too. A new folder becomes a new category; a folder inside a category becomes a subcategory.

## Project layout

| Path | Role |
| --- | --- |
| `index.html` | Catalogue: recent shelf, categories, search |
| `viewer.html` | PDF reader |
| `style.css` | Shared design system |
| `build.py` | Scans `pdfs/` and generates `manifest.json` (and thumbnails) |
| `manifest.json` | Generated index — committed so the site works without a build |
| `pdfs/` | The library itself, organised by folder |
| `thumbs/` | Generated cover images |
| `.github/workflows/deploy.yml` | Build and deploy pipeline |
| `lib/` | PDF.js (Apache-2.0) |

## Run it locally

```bash
pip install pypdf pymupdf   # optional: page counts and pre-built covers
python3 build.py
python3 -m http.server 8000
```

## License

The project is [MIT](LICENSE) © 2026 junguk2163007-ops.
Bundled PDF.js under `lib/` is licensed under **Apache-2.0**; see `lib/PDFJS-LICENSE.txt`.

## 한국어 안내

전기기사 ⚡ 매뉴얼 PDF 자료실 — 링크만 있으면 누구나 휴대폰으로 PDF 목록을 보고 바로 열람하는 사이트입니다.

### PDF 추가하는 법 (컴퓨터 설치 없이 웹에서만)

**분류를 고민하지 마세요. 모르면 `pdfs/미분류` 폴더에 올리면 됩니다.**

1. 이 저장소의 `pdfs` 폴더에서 PDF를 넣을 폴더를 엽니다.
   - 분류가 확실하면 그 분류 폴더 (예: `pdfs/03_측정·점검`)
   - 잘 모르겠으면 **`pdfs/미분류`**
2. 오른쪽 위 **Add file → Upload files**를 누르고 PDF를 끌어다 놓습니다.
3. 아래쪽 **Commit changes**를 누릅니다.
4. 1~2분 뒤 사이트에 자동 반영됩니다. (진행 상황은 위쪽 **Actions** 탭에서 볼 수 있어요.)

미분류에 쌓인 PDF는 나중에 알맞은 분류 폴더로 옮기면 사이트에서도 옮겨집니다.

- 새 분류가 필요하면 `pdfs` 폴더 안에 새 폴더를 만드세요. **Add file → Create new file**에서 이름칸에 `새분류/파일명.txt`처럼 입력하면 폴더가 생깁니다. PDF는 그 뒤에 올리면 됩니다.
- 폴더 이름 앞의 `01_` 같은 번호는 순서를 정하는 용도이고 화면에는 보이지 않습니다.
- 분류 폴더 안에 폴더를 한 단계 더 만들면 소분류가 됩니다.
- `pdfs` 바로 아래에 PDF를 두어도 "미분류"로 들어갑니다. ("미분류"는 사이트에서 항상 맨 뒤에 "정리 대기"로 표시됩니다.)
- PDF를 지우거나 옮기려면 파일을 열고 오른쪽 위 `...` 메뉴를 사용하세요.

### 구성

- `index.html` 목록 / `viewer.html` PDF 열람 / `style.css` 디자인
- `build.py` pdfs 폴더를 읽어 `manifest.json`(목록)을 만드는 스크립트. 자동 배포가 매번 실행하므로 직접 돌릴 필요가 없습니다.
- `.github/workflows/deploy.yml` 자동 배포 설정
- `lib/` PDF.js (Apache-2.0)

주의: 이 저장소는 공개라서 올린 PDF는 누구나 볼 수 있습니다. 저작권이 있는 자료나 개인정보가 든 파일은 올리지 마세요.
