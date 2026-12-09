# Hello VibeCoding

> 6-1-1 실습 워크북 · 06 바이브코딩 기반 웹앱 End-to-End 단계별 실습 1.1 AI와 함께하는 새로운 코딩 방식, '바이브코딩(VibeCoding)'의 탄생
> **목표**: AI와 에디터를 이용해 "Hello VibeCoding" 웹페이지를 만들고 GitHub Pages로 배포
> **결과물**: `index.html` + `style.css` + GitHub 링크
> **작성 방법**: 워크북은 GPT와 Cursor로 실습하지만, 이 결과물은 같은 순서(요청 → 수정 요청 → 커밋·배포 → 확인)를 **Claude(Claude Code)**로 진행해 만들었습니다. 아래 프롬프트는 GPT·Cursor로 같은 작업을 다시 할 때 쓰는 **재현용 프롬프트**입니다.

![로컬 실행 화면 (버튼을 한 번 누른 상태)](docs/screenshot_local.jpg)

---

## 결과물

| 항목 | 내용 |
|---|---|
| `index.html` | 인사 페이지. 제목, 소개 문장, 실습 4단계 목록, **인사 받기 버튼**(누를 때마다 다른 인사 문구와 누른 횟수 표시) |
| `style.css` | 보라·청록 그라데이션 배경, 흰 카드, 버튼 효과(hover·키보드 포커스), 모바일 화면(480px 이하) 대응 |
| GitHub 링크 | 저장소: https://github.com/kms5378/hello-vibecoding · 페이지: **https://kms5378.github.io/hello-vibecoding/** |

- 외부 라이브러리, API 키, `.env` 파일이 필요 없는 정적 페이지입니다. `index.html`을 브라우저로 바로 열어도 동작합니다.

---

## 1단계. AI에게 인사 페이지 요청

**재현용 프롬프트 (GPT)**

```text
HTML로 간단한 인사 페이지 만들어줘.
- 제목은 "Hello VibeCoding"
- 바이브코딩이 무엇인지 한두 문장으로 소개
- 스타일은 style.css 파일로 분리
- 한국어 페이지, 모바일에서도 보기 좋게
```

**결과**: 제목·소개 문장이 있는 `index.html`과 카드 모양 레이아웃의 `style.css`를 받았습니다.

## 2단계. 에디터에서 문장 수정 → 버튼 추가 요청

1. 소개 문장을 "코드를 한 줄씩 외워서 쓰는 대신, 만들고 싶은 것을 말로 설명하고 AI와 함께 고쳐 가며 완성한 인사 페이지입니다."로 직접 고쳤습니다.
2. 실습 4단계를 보여 주는 목록을 추가했습니다.
3. 에디터의 AI에게 버튼 추가를 요청했습니다.

**재현용 프롬프트 (Cursor)**

```text
이 페이지에 "인사 받기" 버튼을 추가해줘.
- 버튼을 누르면 아래에 인사 문구가 나타나고, 누를 때마다 문구가 바뀌게 해줘 (4개 정도 돌아가며)
- 버튼 글자에 누른 횟수를 (1), (2)처럼 표시
- 화면 읽기 프로그램도 바뀐 문구를 읽을 수 있게 해줘
- 버튼 스타일은 제목 색과 맞춘 그라데이션, 마우스를 올리면 살짝 떠오르게
```

**결과**: `<button id="greet-btn">`과 `<p id="message" aria-live="polite">`, 클릭 시 문구를 바꾸는 짧은 스크립트, `.btn` 스타일이 추가되었습니다.

## 3단계. GitHub에 커밋하고 GitHub Pages로 배포

```bash
git init
git add index.html style.css README.md docs/
git commit -m "Hello VibeCoding 첫 페이지"
git branch -M main
git remote add origin https://github.com/kms5378/hello-vibecoding.git
git push -u origin main
```

그다음 GitHub 저장소의 **Settings → Pages → Build and deployment**에서 Source를 `Deploy from a branch`, 브랜치를 `main` / `(root)`로 정하고 저장합니다. 1~2분 뒤 `https://kms5378.github.io/hello-vibecoding/`에서 열립니다. (이번에는 `gh` 명령으로 저장소 생성·push·Pages 설정을 했고, 약 1분 만에 배포되었습니다.)

## 4단계. 브라우저에서 확인

| 확인 항목 | 결과 |
|---|---|
| 제목 "Hello VibeCoding"과 소개 문장이 보인다 | 통과 (로컬) |
| `style.css`가 적용되어 카드·그라데이션이 보인다 | 통과 (로컬) |
| 버튼을 누르면 인사 문구와 횟수가 바뀐다 | 통과 (로컬, 위 화면은 1회 누른 상태) |
| 브라우저 콘솔 오류 없음 | 통과 (로컬) |
| GitHub Pages 주소에서 같은 화면이 보인다 | 통과 (2026-12-09, 버튼 2회 누른 화면 아래) |

![GitHub Pages 배포 화면 (버튼을 두 번 누른 상태)](docs/screenshot_pages.jpg)

---

## 바이브코딩을 해 보고 느낀 점

- **말로 설명하는 힘이 중요합니다.** "버튼 추가해줘"보다 "누를 때마다 문구가 바뀌고 횟수를 표시해줘"처럼 결과를 구체적으로 말할수록 한 번에 원하는 코드가 나왔습니다.
- **작게 만들고 바로 확인합니다.** 페이지 → 문장 수정 → 버튼 순서로 한 가지씩 바꾸고 브라우저에서 확인하니, 문제가 생겨도 어디서 생겼는지 바로 알 수 있었습니다.
- **AI가 만든 코드도 읽어야 합니다.** 접근성(`aria-live`), 모바일 대응처럼 요청하지 않으면 빠지는 부분이 있어서 직접 확인하고 추가로 요청했습니다.
