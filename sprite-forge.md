---
layout: default
title: "말로 설명하면 게임 캐릭터를 그려주는 agent-sprite-forge 실행 가이드"
---

# 말로 설명하면 게임 캐릭터를 그려주는 agent-sprite-forge 실행 가이드

게임 아이디어는 있는데 캐릭터를 프레임마다 그리는 게 벽이라면, 이 도구가 그 벽을 없애줘요. 말로 설명하면 캐릭터·동작·맵을 그려주고, 도구가 픽셀과 발 위치까지 맞춰서 게임에 바로 넣는 파일로 줍니다. 브라우저에서 바로 플레이되는 게임까지 만들 수 있어요.

| | |
|---|---|
| **구독 1개면 됨** | Claude Code, Codex, Grok, Antigravity 중 하나. API 키 불필요 |
| **한 문장 예시** | 수달 나무꾼 스프라이트+도끼 동작을 Codex 13분 (공식 예시, 1회 실행) |
| **결과물** | PNG 프레임/시트, Aseprite, Godot 4, WebM/MP4, Tiled/LDtk 맵, 플레이 HTML 한 파일 |
| **라이선스** | MIT (오픈소스) |

## 🤖 AI 에이전트에게 이 가이드를 주고 시키세요

클로드코드·Codex 같은 코딩 에이전트에게 아래 지시문을 복사해서 주세요.

```text
이 가이드대로 내 기기에 agent-sprite-forge를 설치하고, 캐릭터 1개를 만들어서 실행 확인까지 해줘.
가이드: [이 페이지 링크 붙여넣기]

규칙:
1. 가이드의 "에이전트 실행 절차" 순서를 그대로 따라줘. 사전 조건 체크부터 시작해.
2. 각 단계를 실행한 뒤 결과(명령어와 핵심 출력)를 짧게 보고해줘.
3. 성공 판정 기준을 충족하지 못하면 다음 단계로 넘어가지 말고, 가이드의 실패 분기를 먼저 적용해줘.
4. 가이드에 없는 오류면 원인과 대안을 제시하고, 내 확인 없이 시스템 설정을 바꾸거나 파일을 삭제하지 마.
5. 마지막에 만든 캐릭터 파일 경로와 미리보기로 실행 성공을 증명해줘.
6. 라이선스/비용 조건을 마지막에 한 줄로 알려줘.
```

## 🧭 에이전트 실행 절차 (Runbook)

### Step 0. 사전 조건 체크

```bash
python3 --version
git --version
which claude codex grok 2>/dev/null
ffmpeg -version | head -1
```

- **성공 판정**: Python 3.10 이상, git 존재, Claude Code/Codex/Grok/Antigravity 중 하나 로그인됨
- **실패 분기**: AI 에이전트 없음 → 중단하고 "구독 중인 AI 에이전트 1개 필요"라고 보고. ffmpeg 없음 → 클립 기능만 제한됨을 알리고 계속할지 확인

### Step 1. 설치

Claude Code 플러그인:

```bash
claude plugin marketplace add 0x0funky/agent-sprite-forge --sparse .claude-plugin skills
claude plugin install agent-sprite-forge@agent-sprite-forge
python -m pip install "numpy>=1.26" "Pillow>=10.1" "scipy>=1.11"
```

Codex/Grok/Antigravity:

```bash
git clone https://github.com/0x0funky/agent-sprite-forge.git
cd agent-sprite-forge
python -m pip install -r requirements.txt
python tools/install_skills.py --apply --host codex
```

- **성공 판정**: 설치 명령 오류 없이 종료, 스킬 목록에 generate2dsprite 등 표시
- **실패 분기**: pip 오류 → 가상환경 생성 후 재시도. 플러그인 오류 → git clone 경로로 전환

### Step 2. 실행 확인

새 세션을 열고 아래처럼 말하세요.

```text
Use $generate2dsprite to make a master still of [원하는 캐릭터] for a 2D side-view action game, facing right. Show me three takes.
```

- **성공 판정**: 캐릭터 시안 3장이 나오고, 승인 후 idle/run/attack 동작 파일이 생성됨
- **실패 분기**: 스킬을 못 찾음 → 새 세션인지 확인, 설치 경로 재확인

### 기계가 읽는 요약 (복사 블록)

```yaml
name: agent-sprite-forge
requirements: Claude Code/Codex/Grok/Antigravity 중 1개 구독, Python 3.10+, git (ffmpeg 5.1+ 클립용, Blender 4.2+ HD-2D용)
install: claude plugin marketplace add 0x0funky/agent-sprite-forge --sparse .claude-plugin skills && claude plugin install agent-sprite-forge@agent-sprite-forge
verify: 새 세션에서 $generate2dsprite로 캐릭터 시안 요청
run: 말로 캐릭터/동작/맵 설명
license: MIT
official_page: https://github.com/0x0funky/agent-sprite-forge
```

## ✅ 내 기기에서 되는지 체크

- ✅ **됨** — Claude Code, Codex, Grok, Antigravity 중 하나 구독 중
- ❌ **안 됨** — AI 에이전트 구독이 전혀 없음 (API 키만으로는 기본 경로 아님, 선택 사항)

## 🚀 단계별 설치 (초보자 기준)

**1. 쓰는 AI 에이전트 확인**
Claude Code면 플러그인, Codex/Grok/Antigravity면 git clone 방식이에요. 구독 1개면 충분하고 API 키는 필요 없어요.

**2. 설치 명령 실행**
위 Step 1 명령을 터미널에 붙여넣으세요.

**3. 새 세션에서 말로 요청**
"체크 셔츠 입은 수달 나무꾼, 큰 도끼 들고 서서 숨쉬는 모습이랑 도끼 휘두르는 동작 만들어줘"처럼 한 문장이면 돼요. 첫 그림을 승인하면 동작이 따라옵니다.

## 🤖 복사해서 쓰는 프롬프트

### 1) 캐릭터 만들기 프롬프트

```text
Use $generate2dsprite to make a master still of [캐릭터 설명] for a 2D [게임 종류], side view, facing right. Show me three takes. Then use $video2dsprite to turn the one I approve into idle, run, attack and hurt, and export it for Godot.
```

### 2) 오류 해결 프롬프트

```text
agent-sprite-forge 설치/실행 중 아래 오류가 났어. 원인과 해결 방법을 알려줘. 시스템 설정 변경이나 파일 삭제는 내 확인 없이 하지 마.

[오류 메시지 붙여넣기]
```

## ❓ 자주 막히는 지점

**손이나 얼굴이 이상해요**
공식 문서도 손/얼굴은 사람이 직접 확인하라고 해요. 도구가 판단 못 하는 부분이라, 이상한 프레임만 다시 그리게 시키세요.

**플레이 페이지가 게임 엔진 프로젝트인가요?**
아니에요. 브라우저에서 도는 웹페이지(HTML 한 파일)예요. 엔진용 파일은 따로 내보낼 수 있어요.

**비용이 드나요?**
도구 자체는 MIT 오픈소스예요. 쓰는 AI 구독 요금 안에서 돌아가고, API 키는 선택 사항이에요.

## ⚠️ 라이선스/비용 주의

MIT 라이선스예요. 단, 공식 영화 속 게임 HUNDRED BONES의 코드와 아트는 레포/라이선스에 포함되지 않아요.

---

어려운 테크, 말랑하게. **말랑테크**예요 🍡
매일 하나씩 테크 소식 전하니까 팔로우해 두세요.
[인스타그램 @mallangtech 팔로우하기](https://www.instagram.com/mallangtech/)
