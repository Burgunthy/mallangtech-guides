---
layout: default
title: "AI한테 말하면 영상·3D·게임이 나오는 Render Anything(raea) 실행 가이드"
---

# AI한테 말하면 영상·3D·게임이 나오는 Render Anything(raea) 실행 가이드

영상 편집은 버전이 늘수록 지옥이 돼요. 오프닝만 바꾼 버전, 비율만 바꾼 버전, 가격만 바꾼 버전을 매번 다시 렌더링해야 하죠.
Render Anything(명령 이름 `raea`)은 장면을 코드 한 파일로 만들어, 각 파트를 한 번만 그리고 모든 버전에 재사용합니다.
편집은 Claude Code·Codex 같은 AI 에이전트가 하고, 여러분은 고칠 것만 말하면 돼요. 렌더링은 내 컴퓨터 GPU에서 돌아갑니다.

| | |
|---|---|
| **36.5초** | 4K 광고 12개 제작 시간 (제작사 측정, M5 Pro). 가격만 바꾸면 7.9초. 공유 파트를 재사용해 12,084프레임 중 2,062프레임만 그림 |
| **24개 버전 한 화면** | 오프닝 4 × 길이 2 × 비율 3 같은 조합을 그리드로 비교하고 화면에 댓글로 수정 지시 |
| **무료 · 계정 없음** | Mac(Apple silicon) / Linux(x86_64) / Windows 10·11. 장면은 TypeScript(Solid + Three.js) 코드 |
| **라이선스** | FSL-1.1-ALv2 — 경쟁 제품 제작을 제외하고 사용 가능, 각 버전은 2년 뒤 Apache 2.0으로 전환 |

## 🤖 AI 에이전트에게 이 가이드를 주고 시키세요

클로드코드·Codex 같은 코딩 에이전트, 또는 터미널을 실행할 수 있는 AI 에이전트에게 아래 지시문을 복사해서 주세요.

```text
이 가이드대로 내 기기에 raea(Render Anything)를 설치하고, 샘플 장면 하나를 렌더링해서 실행 확인까지 해줘.
가이드: https://burgunthy.github.io/mallangtech-guides/raea

규칙:
1. 가이드의 "에이전트 실행 절차" 순서를 그대로 따라줘. 사전 조건 체크부터 시작해.
2. 설치 스크립트는 실행 전에 공식 레포 README(https://github.com/shinyobjectz/raea)에서 현재 안내와 같은지 먼저 확인해줘.
3. 각 단계를 실행한 뒤 결과(명령어와 핵심 출력)를 짧게 보고해줘.
4. 성공 판정 기준을 충족하지 못하면 다음 단계로 넘어가지 말고, 가이드의 실패 분기를 먼저 적용해줘.
5. 가이드에 없는 오류면 원인과 대안을 제시하고, 내 확인 없이 시스템 설정을 바꾸거나 파일을 삭제하지 마.
6. 마지막에 렌더링한 mp4 파일 경로와 길이로 실행 성공을 증명해줘.
7. 라이선스/비용 조건을 마지막에 한 줄로 알려줘.
```

## 🧭 에이전트 실행 절차 (Runbook)

### Step 0. 사전 조건 체크

```bash
uname -s -m        # macOS arm64 / Linux x86_64 확인 (Windows는 PowerShell에서 진행)
ffmpeg -version    # Linux는 시스템 FFmpeg 필요
```

- **성공 판정**: Mac(Apple silicon), Linux(x86_64), Windows 10/11 중 하나. Linux면 FFmpeg 존재
- **실패 분기**: Linux에 FFmpeg 없음 → 공식 안내대로 `sudo apt install ffmpeg libasound2t64 libpipewire-0.3-0` 후 재확인. Intel Mac 등 미지원 환경 → 중단하고 보고

### Step 1. 설치

공식 레포 README의 현재 설치 안내를 먼저 확인한 뒤 실행하세요. (2027-01-01 기준 공식 안내)

Mac / Linux:

```bash
curl -fsSL https://raea.io/install | sh
```

Windows (PowerShell):

```powershell
irm https://raea.io/install.ps1 | iex
```

- **성공 판정**: 설치 오류 없이 종료, 새 터미널에서 `raea` 명령 인식
- **실패 분기**: 명령을 못 찾음 → 터미널 재시작 후 재확인. 그래도 안 되면 공식 레포 이슈/릴리스 페이지에서 수동 설치 방법 확인. 구버전(0.2) 프로젝트는 0.3과 호환되지 않으니, 기존 프로젝트가 있으면 먼저 백업

### Step 2. 실행 확인 (샘플 장면 렌더링)

공식 레포의 샘플 `flight.tsx`(고양이 Pip 비행기 장면)를 받아 렌더링합니다.

```bash
curl -fsSL -o flight.tsx https://raw.githubusercontent.com/shinyobjectz/raea/main/.github/readme/flight.tsx
raea render flight.tsx flight.mp4 --in rays=on
raea render flight.tsx cruise.mp4 --in rays=on,roll=off
```

- **성공 판정**: `flight.mp4`와 `cruise.mp4` 생성, 재생하면 비행기가 구름 사이를 도는 3D 장면이 나옴. 두 번째 파일은 회전이 빠진 다른 버전
- **실패 분기**: 렌더 오류 → `raea` 버전을 확인하고 공식 가이드(https://renderanything.ai/docs)의 최신 명령 형식을 우선. 레이 트레이싱(`rays=on`)이 느리면 빼고 먼저 한 프레임만 테스트 (공식 권장)

### Step 3. 에이전트에게 말로 시키기

raea에는 에이전트용 스킬이 동봉돼 있어, Claude Code·Codex 같은 에이전트가 사용법을 스스로 익힙니다. MCP 연결도 공식 지원합니다.

```bash
claude mcp add raea -- raea mcp     # Claude Code
codex mcp add raea -- raea mcp      # Codex
```

그다음 에이전트에게 이렇게 말해 보세요.

```text
이 클립들을 자막 있는 15초 광고로 잘라줘. 오프닝 3가지, 9:16이랑 1:1로 만들어줘.
```

- **성공 판정**: 에이전트가 raea 명령으로 버전들을 만들고, `raea serve`로 브라우저에서 그리드 비교가 열림
- **실패 분기**: 에이전트가 raea를 모름 → 스킬 동봉 여부와 MCP 등록을 확인하고, 공식 가이드 링크를 에이전트에게 함께 전달

### 기계가 읽는 요약 (복사 블록)

```yaml
name: raea (Render Anything)
requirements: Mac Apple silicon / Linux x86_64 (+FFmpeg) / Windows 10-11, GPU 렌더링
install: 공식 README 확인 후 설치 스크립트 실행 (https://github.com/shinyobjectz/raea)
verify: raea render flight.tsx flight.mp4 --in rays=on
run: 에이전트에게 말로 지시, raea serve 로 버전 그리드 확인
license: FSL-1.1-ALv2 (경쟁 제품 제외, 2년 뒤 Apache 2.0)
official_page: https://renderanything.ai
```

## ✅ 내 기기에서 되는지 체크

- ✅ **됨** — Apple silicon Mac, x86_64 Linux(FFmpeg 설치), Windows 10/11. 무료, 계정 불필요
- ❌ **안 됨** — Intel Mac 등 공식 미지원 환경. 구버전 0.2(React) 프로젝트는 0.3에서 열리지 않음
- ⚠️ **주의** — 클라우드 협업(팀 승인 등)은 별도 접근 신청이 필요한 유료 영역으로 보입니다. 로컬 실행은 무료예요

## 🚀 단계별 설치 (초보자 기준)

**1. 내 컴퓨터 확인**
Mac이면 Apple silicon(M1 이상)인지, Windows면 10/11인지 확인하세요.

**2. 설치**
위 Step 1의 명령을 터미널(Mac/Linux) 또는 PowerShell(Windows)에 붙여넣으세요. 실행 전에 공식 레포에서 같은 안내인지 한 번 확인하는 습관이 좋아요.

**3. 샘플 렌더링**
Step 2대로 고양이 비행기 장면을 렌더링해 보세요. 파일이 나오면 설치 성공입니다.

**4. 말로 시키기**
Claude Code나 Codex를 열고 "15초 광고 만들어줘"처럼 말하면 됩니다. 버전 비교는 `raea serve`로 브라우저에서 해요.

## 🤖 복사해서 쓰는 프롬프트

### 1) 첫 영상 만들기 프롬프트

```text
raea가 설치돼 있어. 내 폴더의 클립들로 자막 있는 15초 세로 광고를 만들어줘.
오프닝은 3가지 버전으로, 9:16과 1:1 두 비율로 렌더링하고,
raea serve로 비교 화면을 열어줘. 끝나면 파일 경로들을 알려줘.
```

### 2) 오류 해결 프롬프트

```text
raea 실행 중 아래 오류가 났어. 공식 가이드(https://renderanything.ai/docs) 기준으로
원인과 해결 순서를 알려줘. 시스템 설정 변경이나 파일 삭제는 내 확인 없이 하지 마.

[오류 메시지 붙여넣기]
내 환경: [Mac M1 / Windows 11 / Linux 등]
```

## ❓ 자주 막히는 지점

**편집 프로그램이랑 뭐가 달라요?**
타임라인을 직접 만지는 게 아니라, 장면이 코드 파일이라 에이전트가 고치고 GPU가 다시 그립니다. 버전이 많을수록(비율·길이·문구 조합) 이득이 커요.

**36.5초라는 속도는 믿을 수 있나요?**
제작사가 M5 Pro에서 각 도구의 자체 렌더 명령으로 측정한 값입니다. 공유 파트를 재사용하는 구조라 빠른 것이고, 제작사도 "스크립트로 최적화하면 다른 도구도 공유할 수 있다"고 명시해요. 내 기기 속도는 샘플 렌더링으로 직접 확인하세요.

**상업용으로 써도 되나요?**
FSL-1.1-ALv2라 경쟁 제품(같은 종류의 렌더링 엔진)을 만드는 용도만 제한되고, 광고·영상 제작 같은 사용은 가능합니다. 각 버전은 2년 뒤 Apache 2.0으로 풀려요. 최종 판단은 공식 라이선스 원문을 확인하세요.

**게임도 만들 수 있나요?**
공식 샘플 게임 파일을 받아 `raea play game.tsx`로 실행할 수 있고, `raea page`로 장면을 웹페이지로도 만들 수 있어요.

## ⚠️ 라이선스/비용 주의

- 로컬 실행은 무료, 계정 불필요 (공식 안내)
- 라이선스는 FSL-1.1-ALv2 — 순수 오픈소스가 아니에요. 경쟁 제품 제작 제한이 있고 2년 뒤 Apache 2.0 전환
- 클라우드 팀 협업은 별도 접근 신청 필요

---

어려운 테크, 말랑하게. **말랑테크**예요 🍡
매일 하나씩 테크 소식 전하니까 팔로우해 두세요.
[인스타그램 @mallangtech 팔로우하기](https://www.instagram.com/mallangtech/)
