# MOCA AnyView

**설치도 서버 변환도 없이, 브라우저에서 바로 여는 문서 뷰어.**
PDF · Word · Excel · PowerPoint · **한글(HWPX · HWP)** · 이미지 · ZIP · 텍스트/소스를 클라이언트에서 그대로 펼칩니다. **MIT 라이선스.**

- ▶ **데모:** <https://javakorea.github.io/moca-anyview/demo/>
- 🌐 소개: <https://teammoca.co.kr/system/homepage/anyview.html>
- 🧩 엔진 소스: [moca-engine](https://github.com/javakorea/moca-engine) (AnyView 는 MOCA 프레임워크의 문서 뷰어를 떼어 낸 단품입니다)

## 쓰는 법

이 저장소를 받아 `anyview.js` 와 `moca/` · `vendor/` 폴더를 같은 자리에 두고 불러옵니다.

```html
<script src="anyview/anyview.js"></script>

<div id="viewer" style="height:600px"></div>
<script>
  // 화면 속 영역에
  MocaAnyView.open(document.getElementById('viewer'), { url: '/files/보고서.hwpx', name: '보고서.hwpx' });
  // 레이어 모달로
  MocaAnyView.openModal({ url: '/files/계약서.pdf', name: '계약서.pdf' });
</script>
```

| 형식 | 확장자 |
|---|---|
| 한글 | `.hwpx` `.hwp` |
| PDF | `.pdf` |
| 오피스 | `.docx` `.xlsx` `.xls` `.csv` `.pptx` |
| 이미지 | `.png` `.jpg` `.gif` `.webp` `.svg` 등 |
| 압축 | `.zip` (안의 파일을 골라 열기) |
| 텍스트·소스 | `.txt` `.log` `.json` `.xml` `.html` `.js` 등 (EUC-KR 자동 판별) |

**주의**
- 파일 URL 은 같은 도메인(same-origin)이어야 합니다. 다른 도메인 파일은 서버 프록시를 두세요.
- 뷰어 영역의 높이는 쓰는 쪽이 정합니다.
- `demo/` 는 웹서버로 열어야 합니다(`file://` 로는 브라우저가 fetch 를 막습니다). 예: `npx serve .` 뒤 `/demo/`

## 구성

| 경로 | 내용 |
|---|---|
| `anyview.js` | 진입점(`MocaAnyView.open` · `openModal`) |
| `moca/` | MOCA 엔진에서 뷰어에 필요한 부분(배포본) |
| `vendor/` | 형식별 써드파티 라이브러리 |
| `demo/` | 견본 파일과 데모 페이지 |

## 후원

MOCA는 개인이 만들고 있습니다. 도움이 되셨다면 후원으로 개발을 이어 갈 수 있게 해 주세요.

[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-ea4aaa?logo=githubsponsors)](https://github.com/sponsors/javakorea)

→ <https://github.com/sponsors/javakorea>

## 라이선스

[MIT](LICENSE) © teammoca. `vendor/` 의 써드파티는 각자의 라이선스를 따릅니다 —
PDF.js (Apache-2.0) · SheetJS CE (Apache-2.0) · docx-preview (Apache-2.0) · pptx-preview (ISC) · hwp.js (Apache-2.0) · JSZip (MIT) · Viewer.js (MIT). 원문은 각 폴더의 LICENSE.
