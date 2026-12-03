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

`fonts/otf/` 데스크톱용 OpenType(CFF), `fonts/woff2/` 웹폰트.

### 설치

- **macOS**: `fonts/otf/`의 `.otf`를 두 번 눌러 「서체 설치」.
- **Windows**: `.otf`를 오른쪽 클릭 → 「설치」.
- 설치하면 「덱 브라우저체」(영문 이름 Dec Browser Sans)로 나옵니다.

### 웹폰트

`fonts/woff2/`를 사이트에 올리고:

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

### 라이선스

[SIL Open Font License 1.1](OFL.txt). Copyright 2026 승원 (lumpenop).

- 개인·상업 용도 모두 무료(인쇄물, 영상, 로고, 웹사이트, 앱, 게임 등).
- 문서·앱·PDF에 임베딩 가능.
- 수정·재배포 가능. 단, **수정본에는 「덱 브라우저체」「Dec Browser Sans」 이름을 쓸 수 없습니다**(예약 글꼴 이름).
- **글꼴 파일 자체만 따로 파는 것은 금지**(소프트웨어에 넣어 함께 배포하는 것은 가능).
- 재배포할 때는 `OFL.txt`를 함께 넣어 주세요.

## English

**Dec Browser Sans** is the Hangul and Latin typeface made for the Dec browser — a geometric sans built from circles, arcs and straight strokes. It covers all 11,172 modern Hangul syllables, the compatibility jamo, Latin, figures and basic punctuation. Free for everyone.

### Weights

Light 300 · Regular 400 · Medium 500 · Bold 700 · Black 900 — `fonts/otf/` (OpenType CFF, desktop) and `fonts/woff2/` (web).

### Install

- **macOS**: double-click an `.otf` in `fonts/otf/` → Install Font.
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

### License

[SIL Open Font License 1.1](OFL.txt). Copyright 2026 Seungwon (lumpenop), with Reserved Font Names "Dec Browser Sans" and "덱 브라우저체".

- Free for personal and commercial use; embedding in documents, apps and PDFs is allowed.
- You may modify and redistribute it, but modified versions may not use the Reserved Font Names.
- The fonts may not be sold by themselves.
- Include `OFL.txt` when you redistribute.
