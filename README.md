# 덱 브라우저체 · Dec Browser Sans

![덱 브라우저체 견본](specimen/specimen.png)

[한국어](#한국어) · [English](#english)

## 한국어

**덱 브라우저체**는 Dec 브라우저를 위해 만든 한글·라틴 글꼴입니다. 원과 호, 곧은 획으로 짠 기하학 고딕으로, 현대 한글 11,172자 전부와 라틴 문자·숫자·기본 기호를 담았습니다. 누구나 무료로 쓸 수 있습니다.

### 굵기

| 이름 | 굵기 | 파일 |
|---|---|---|
| Light | 300 | `DecBrowserSans-Light` |
| Regular | 400 | `DecBrowserSans-Regular` |
| Medium | 500 | `DecBrowserSans-Medium` |
| Bold | 700 | `DecBrowserSans-Bold` |
| Black | 900 | `DecBrowserSans-Black` |

`fonts/DecBrowserSans/otf/` 데스크톱용 OpenType(CFF), `fonts/DecBrowserSans/woff2/` 웹폰트.

### 설치

- **macOS**: `fonts/DecBrowserSans/otf/`의 `.otf`를 두 번 눌러 「서체 설치」.
- **Windows**: `.otf`를 오른쪽 클릭 → 「설치」.
- 설치하면 「덱 브라우저체」(영문 이름 Dec Browser Sans)로 나옵니다.

### 웹폰트

`fonts/DecBrowserSans/woff2/`를 사이트에 올리고:

```css
@font-face {
  font-family: "Dec Browser Sans";
  src: url("/fonts/DecBrowserSans-Regular.woff2") format("woff2");
  font-weight: 400;
  font-display: swap;
}
@font-face {
  font-family: "Dec Browser Sans";
  src: url("/fonts/DecBrowserSans-Bold.woff2") format("woff2");
  font-weight: 700;
  font-display: swap;
}
body { font-family: "Dec Browser Sans", sans-serif; }
```

필요한 굵기만 같은 방식으로 더하세요(300·500·900).

### 덱 브라우저체 가족 (공식)

| 가족 | 굵기 | 폴더 |
|---|---|---|
| 덱 브라우저체 / Dec Browser Sans | Light · Regular · Medium · Bold · Black | `fonts/DecBrowserSans/` |

공식 하위 가족(예: 「덱 브라우저체 모노」)은 이 저장소, 곧 저작권자만 내며 이름이 「덱 브라우저체 ○○ / Dec Browser Sans ○○」 꼴입니다. 나오면 `fonts/` 아래 폴더로 더합니다.

### 라이선스

[SIL Open Font License 1.1](OFL.txt). Copyright 2026 승원 (lumpenop), 예약 글꼴 이름 「Dec Browser Sans」「덱 브라우저체」.

- 개인·상업 용도 모두 무료(인쇄물, 영상, 로고, 웹사이트, 앱, 게임 등).
- 문서·앱·PDF에 임베딩 가능.
- 고쳐서 다시 배포 가능(고친 글꼴도 OFL로).
- **글꼴 파일만 따로 파는 것은 금지**(소프트웨어에 넣어 함께 배포·판매하는 것은 가능).
- 재배포할 때는 `OFL.txt`를 함께 넣어 주세요.

**고친 글꼴의 이름** — 자세히는 [NAMING.md](NAMING.md)
- 「덱 브라우저체」「Dec Browser Sans」만 쓰는 이름은 공식 원본 전용, 「덱 브라우저체 ○○」처럼 뒤에 붙인 이름은 공식 하위 가족 전용입니다.
- 「둥근 덱 브라우저체」처럼 **앞에 말을 붙인 이름은 누구나** 쓸 수 있습니다. 이때 공식 글꼴이 아니라는 표시와 원본 저작권 고지를 함께 넣어 주세요.

## English

**Dec Browser Sans** is the Hangul and Latin typeface made for the Dec browser — a geometric sans built from circles, arcs and straight strokes. It covers all 11,172 modern Hangul syllables, the compatibility jamo, Latin, figures and basic punctuation. Free for everyone.

### Weights

Light 300 · Regular 400 · Medium 500 · Bold 700 · Black 900 — `fonts/DecBrowserSans/otf/` (OpenType CFF, desktop) and `fonts/DecBrowserSans/woff2/` (web).

### Install

- **macOS**: double-click an `.otf` in `fonts/DecBrowserSans/otf/` → Install Font.
- **Windows**: right-click an `.otf` → Install.

### Web font

```css
@font-face {
  font-family: "Dec Browser Sans";
  src: url("/fonts/DecBrowserSans-Regular.woff2") format("woff2");
  font-weight: 400;
  font-display: swap;
}
body { font-family: "Dec Browser Sans", sans-serif; }
```

### The Dec Browser Sans family (official)

| Family | Weights | Folder |
|---|---|---|
| Dec Browser Sans / 덱 브라우저체 | Light · Regular · Medium · Bold · Black | `fonts/DecBrowserSans/` |

Official sub-families (e.g. "Dec Browser Sans Mono") come only from this repository, i.e. the Copyright Holder, and are named "Dec Browser Sans ○○ / 덱 브라우저체 ○○". They will be added as folders under `fonts/`.

### License

[SIL Open Font License 1.1](OFL.txt). Copyright 2026 Seungwon (lumpenop), with Reserved Font Names "Dec Browser Sans" and "덱 브라우저체".

- Free for personal and commercial use; embedding in documents, apps and PDFs is allowed.
- You may modify and redistribute it (Modified Versions stay under the OFL).
- The fonts may not be sold by themselves.
- Include `OFL.txt` when you redistribute.

**Naming Modified Versions** — see [NAMING.md](NAMING.md)
- "Dec Browser Sans" on its own is for the official original; suffixed names ("Dec Browser Sans ○○") are for the official family.
- **Prefixed names** such as "Rounded Dec Browser Sans" are open to everyone, together with a statement that the font is not the official Dec Browser Sans and the original copyright notice.
