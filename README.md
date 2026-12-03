# .github

GPUAU 조직의 공통 저장소입니다. [GitHub 조직 페이지](https://github.com/GPUAU)에 보이는 소개 글과 팀 공통 규칙을 관리합니다.

> 서비스 소개는 [조직 페이지](https://github.com/GPUAU)에서, 서비스별 구조와 실행 방법은 각 저장소 README에서 볼 수 있습니다.

## 저장소 구조

```text
.github/
├── README.md            # 이 문서: 저장소 안내, 공통 규칙
└── profile/
    └── README.md        # 조직 페이지에 보이는 서비스 소개
```

GitHub는 조직의 `.github` 저장소에 있는 `profile/README.md`를 조직 페이지 첫 화면에 보여 줍니다. 이 파일을 고치면 `main`에 머지되는 즉시 조직 페이지가 바뀝니다.

## GPUAU 저장소

| 저장소 | 내용 | 기술 | 배포 |
| --- | --- | --- | --- |
| [GPUAU/FE](https://github.com/GPUAU/FE) | 가격 대시보드, 계약 할인·가격 추이, Pricing Copilot, 원가 검토 화면 | Vue 3 + Vite, nginx | EKS `u1-3` |
| [GPUAU/BE](https://github.com/GPUAU/BE) | 시장가격 조회, 환율, 원가·IRR 계산 API | Java 17, Spring Boot 3.3, PostgreSQL | EKS `u1-3` |
| [GPUAU/AI](https://github.com/GPUAU/AI) | 7개 사업자 가격 수집(collector·airflow), 원가 검토 에이전트(cost-agent), 가격 질의 에이전트(query-agent) | Python, FastAPI, LangGraph | EKS `u1-3` |
| [GPUAU/.github](https://github.com/GPUAU/.github) | 조직 소개, 공통 규칙 | Markdown | — |

## 조직 소개 글 고치기

`profile/README.md`의 섹션은 아래 순서로 되어 있습니다.

| 순서 | 섹션 | 언제 고치나 |
| --- | --- | --- |
| 1 | 머리말 (제목·소개·저장소 링크) | 서비스 이름이나 링크가 바뀔 때 |
| 2 | ✍ 프로젝트 개요 · 💡 서비스 개요 | 사용자·고충·해결 방법이나 AI 평가 수치가 바뀔 때 |
| 3 | 📌 주요 기능 | 기능을 추가하거나 뺄 때 |
| 4 | 🧑‍💻 팀원 소개 · ⚙ 기술 스택 | 팀원·역할·기술이 바뀔 때 |
| 5 | 🏗 시스템 아키텍처 ~ ▶ 실행 | 서비스 구성이나 포트·실행 명령이 바뀔 때 |
| 6 | 📊 평가 · ⚠ 알려진 문제 | 평가를 새로 돌렸을 때 |

작성 규칙:

- **수치는 근거가 있는 것만 넣습니다.** 평가 수치는 [AI 평가 기록](https://github.com/GPUAU/AI/blob/main/docs/query-agent-evaluation.md)처럼 저장소에 남은 결과에서 가져오고, 날짜를 같이 적습니다.
- **팀원 카드**는 `<td>` 하나가 한 사람입니다. 사진은 `https://github.com/<아이디>.png`를 쓰므로 GitHub 프로필 사진을 바꾸면 자동으로 따라 바뀝니다.

  ```html
  <td align="center" width="20%">
  <a href="https://github.com/<아이디>"><img src="https://github.com/<아이디>.png" width="120" alt="<이름>"/></a><br/>
  <b><이름></b><br/>
  <a href="https://github.com/<아이디>">@<아이디></a><br/>
  <b><역할></b><br/>
  <sub><주요 업무></sub>
  </td>
  ```

- **이미지**(화면 캡처·GIF)는 `profile/assets/`에 넣고 `./assets/파일명`으로 겁니다.
- **문서 안 링크**: 제목 앞 이모지는 링크 주소에서 `-`가 됩니다. 예: `## 📊 평가셋과 자동 채점` → `#-평가셋과-자동-채점`. 제목을 바꾸면 이 주소를 쓰는 링크도 함께 고칩니다.
- **mermaid 다이어그램**은 GitHub에서 그대로 그려집니다. 고친 뒤에는 PR의 Files changed에서 rich diff로 렌더링을 확인합니다.
- **비밀값과 내부 주소**(API 키, DB 주소, 계정)는 넣지 않습니다. 조직 페이지는 공개될 수 있습니다.

## 팀 공통 규칙

### 브랜치

| 브랜치 | 용도 |
| --- | --- |
| `main` | 배포 브랜치. 머지하면 GitHub Actions가 이미지를 빌드해 EKS에 배포합니다 |
| `develop` | 개발 통합 브랜치. 기능 브랜치는 여기서 만들고 여기로 PR을 보냅니다 |
| `feature/<기능>#<이슈번호>` | 기능 개발 |
| `feat/` · `fix/` · `docs/` · `chore/` | 작은 기능·버그 수정·문서·설정 |

이 저장소(`.github`)는 배포할 코드가 없어 `develop` 없이 `main`으로 PR을 보냅니다.

### 이슈

제목은 `<이모지> [유형] 제목` 형식입니다. 이모지는 [gitmoji](https://gitmoji.dev/)를 씁니다(예: `✨ [FEAT]`, `🐛 [FIX]`).

- 유형: `FEAT` · `FIX` · `BUG` · `REFACTOR` · `SETTING` · `DEPLOY` · `DOCS`
- 이슈가 있는 기능은 이슈 화면의 **Development → Create a branch**로 `feature/<기능-케밥>#<이슈번호>` 브랜치를 만듭니다.
- 기본 브랜치가 `main`이라 `develop`으로 가는 PR의 `Closes #번호`로는 이슈가 닫히지 않습니다. 머지 후 완료 코멘트를 남기고 직접 닫습니다.

### 커밋

두 형식 중 하나를 씁니다. 이슈가 있으면 끝에 번호를 붙입니다.

```text
feat: 장기 계약 시장 단가 시나리오 경로 API 추가
✨ [FEAT] 에이전트 검토 기록을 단계별로 정리 (#180)
```

### PR

- 본문에 **무엇을 왜 바꿨는지**와 **어떻게 확인했는지**(테스트·실행 결과)를 적습니다.
- FE·BE·AI는 PR마다 CI(테스트·빌드)가 돕니다. 통과한 뒤 머지합니다.
- 다른 저장소에 영향을 주는 변경(API 응답, DB 뷰, 포트)은 PR 본문에 영향받는 저장소를 적습니다.

### 비밀값

- 저장소에는 변수 이름만 적은 `.env.example`을 커밋합니다.
- 실제 값은 로컬 `.env`와 Kubernetes Secret으로만 다룹니다.

## 문의

규칙이나 조직 소개 글을 바꾸고 싶으면 이 저장소에 이슈를 열거나 PM에게 알려 주세요.
