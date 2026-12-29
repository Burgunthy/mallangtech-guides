---
layout: default
title: 맥북에서 무료로 돌리는 추론 AI, Neutrino-2 실행 가이드
---

# 맥북에서 무료로 돌리는 추론 AI, Neutrino-2 실행 가이드

52GB짜리 추론 모델을 4.8GB로 압축한 모델이에요. 인터넷 없이, 내 맥북에서 바로 돌아갑니다. 이 가이드는 **AI 에이전트에게 그대로 던지면 설치까지 대신 해주는 구조**로 만들었어요. 직접 하기 싫으면 아래 지시문만 복사하세요.

| | |
|---|---|
| **52GB → 4.8GB** | 10.9배 압축 |
| **98.8%** | 원본 대비 정확도 유지율 (제작사 벤치마크 9개 기준) |
| **100 tok/s** | 팬리스 맥북에어 M5 16GB 기준 (제작사 측정) |
| **오프라인** | 다운로드 후 인터넷 없이 실행 |

## 🤖 AI 에이전트에게 이 가이드를 주고 시키세요

클로드코드·Codex 같은 코딩 에이전트, 또는 터미널을 실행할 수 있는 AI 에이전트에게 아래 지시문을 복사해서 주세요. 이 가이드 링크를 같이 주면 에이전트가 아래 실행 절차(Runbook)를 읽고 그대로 수행해요.

```text
이 가이드대로 내 맥에 Neutrino-2를 설치하고 실행 확인까지 해줘.
가이드: [이 페이지 링크 붙여넣기]

규칙:
1. 가이드의 "에이전트 실행 절차" 순서를 그대로 따라줘. 사전 조건 체크부터 시작해.
2. 각 단계를 실행한 뒤 결과(명령어와 핵심 출력)를 짧게 보고해줘.
3. 성공 판정 기준을 충족하지 못하면 다음 단계로 넘어가지 말고, 가이드의 실패 분기를 먼저 적용해줘.
4. 가이드에 없는 오류면 원인과 대안을 제시하고, 내 확인 없이 시스템 설정을 바꾸거나 파일을 삭제하지 마.
5. 마지막에 fermion doctor 결과와 테스트 질문 1개의 응답으로 실행 성공을 증명해줘.
6. 라이선스 조건(개인·연구·교육 무료, 회사 규모 제한)을 마지막에 한 줄로 알려줘.
```

터미널 실행이 안 되는 일반 챗봇(ChatGPT·클로드 웹 등)에게는 아래 "복사해서 쓰는 프롬프트" 섹션을 쓰세요.

## 🧭 에이전트 실행 절차 (Runbook)

AI 에이전트용 절차예요. 각 단계마다 실행 명령어, 성공 판정 기준, 실패 시 분기가 있어요. 사람은 아래 단계별 설치 섹션을 보세요.

### Step 0. 사전 조건 체크

```bash
uname -m
sysctl -n machdep.cpu.brand_string
sysctl -n hw.memsize
sw_vers -productVersion
df -h ~ | tail -1
ls /opt/homebrew/bin/python3.* /usr/local/bin/python3.* 2>/dev/null; python3 --version
```

- **성공 판정**: `uname -m` = `arm64` (Apple Silicon), macOS 버전 26 이상, 메모리 16GB(17179869184) 이상 권장, 여유 공간 6GB 이상, Python 3.10 이상 존재
- **실패 분기**: `x86_64`(인텔 맥) → 중단하고 사용자에게 "Neutrino-2는 Apple Silicon 전용"이라고 보고. macOS 25 이하 → 중단하고 업데이트 필요성 보고. Python이 3.9뿐 → python.org 설치 안내 후 사용자 확인 받고 진행 (임의 설치 금지). 메모리 8GB → 공식 보장 없음을 알리고 사용자 동의 후에만 진행

### Step 1. 가상환경 생성

```bash
python3.12 -m venv ~/.venvs/fermion
source ~/.venvs/fermion/bin/activate
python --version
```

- **성공 판정**: `python --version`이 3.10 이상, 프롬프트에 `(fermion)` 표시
- **실패 분기**: `python3.12: command not found` → Step 0에서 확인된 실제 Python 경로/버전으로 교체해 재시도. venv 생성 실패 → 디스크 공간과 권한 확인 후 보고

### Step 2. 패키지 설치

```bash
pip install -U fermion-research
```

- **성공 판정**: 종료 코드 0, `Successfully installed fermion-research-…` 출력
- **실패 분기**: 네트워크 오류 → 1회 재시도 후 보고. `externally-managed-environment` → 가상환경이 활성화 안 된 것, Step 1부터 다시. Python 버전 오류 → Step 0 재확인

### Step 3. 환경 점검

```bash
fermion doctor
```

- **성공 판정**: 기기/런타임 항목이 사용 가능으로 표시됨 (출력 원문을 사용자에게 보고)
- **실패 분기**: `command not found` → 가상환경 활성화 여부 확인. 기기 미지원 표시 → Step 0 조건과 대조해 원인 보고 후 중단

### Step 4. 모델 다운로드 + 실행 확인

```bash
fermion chat neutrino-2
```

- **성공 판정**: 첫 실행 시 약 4.84GB + 131MB 다운로드와 검증이 끝나고 채팅 프롬프트가 뜸. 테스트 질문(예: "1부터 100까지 합은? 단계별로 계산해줘")에 응답이 오면 성공. 종료는 `/exit`
- **실패 분기**: 다운로드 중단 → 같은 명령어 재실행(이어받기/검증). 메모리 부족 → 다른 앱 종료 안내 후 `fermion chat neutrino-2 --ctx 32k`로 재시도. 그 외 오류 → 출력 원문과 함께 원인과 대안 보고

### 기계가 읽는 요약 (복사 블록)

```yaml
model: FermionResearch/Neutrino-2
type: local reasoning model, 26.4B params compressed to 4.8GB
accuracy_retention: 98.8% (vendor benchmark, 9 tasks)
speed: 100+ tok/s on fanless MacBook Air M5 16GB (vendor measured)
requirements:
  mac: Apple Silicon (M1+), macOS 26+, 16GB RAM recommended (8GB not officially guaranteed)
  windows_linux: NVIDIA GPU Turing+ (RTX 20+), VRAM 6GB+
  python: 3.10+
  disk: 6GB+ free (first download ~4.84GB + 131MB)
install:
  - python3.12 -m venv ~/.venvs/fermion
  - source ~/.venvs/fermion/bin/activate
  - pip install -U fermion-research
verify: fermion doctor
run: fermion chat neutrino-2
exit: /exit
license: Fermion Community License 1.1 - free for personal/research/education; organizations under USD 1M revenue AND under USD 1M funding free after registration; otherwise commercial license required
model_page: https://huggingface.co/FermionResearch/Neutrino-2
```

## ✅ 내 맥에서 되는지 체크

- ✅ **됨** — Apple Silicon 맥 (M1 이상) + **macOS 26 이상**
- ✅ **됨** — 메모리 16GB 맥북에어에서 전체 컨텍스트까지 약 6.3GB 사용 (제작사 기준)
- ❌ **안 됨** — 인텔 맥, macOS 25 이하
- 8GB 맥은 제작사가 공식 수치를 안 냈어요. 될 수도 있지만 보장 없음
- 윈도우/리눅스는 NVIDIA GPU (RTX 20 시리즈 이상, VRAM 6GB+)에서도 실행 가능
- Python 3.10 이상 필요 (맥 기본 내장 python3는 3.9라 너무 오래됐어요)

내 맥 사양 확인: 화면 왼쪽 위  → "이 Mac에 관하여"에서 칩(M1/M2…), 메모리, macOS 버전을 볼 수 있어요.

## 🚀 단계별 설치 (초보자 기준)

**1. 터미널 열기**
Spotlight(⌘+스페이스)를 눌러 "터미널"을 검색하고 실행하세요. 검은 창이 뜨면 준비 완료예요.

**2. Python 버전 확인**

```bash
python3 --version
```

3.10 이상이면 통과. 3.9가 나오면 [python.org](https://www.python.org/downloads/macos/)에서 최신 버전을 설치한 뒤 다시 확인하세요. 아래 명령어의 python3.12 자리에 설치한 버전을 넣으면 돼요.

**3. 전용 폴더(가상환경) 만들기**

```bash
python3.12 -m venv ~/.venvs/fermion
source ~/.venvs/fermion/bin/activate
```

시스템 Python을 건드리지 않게 따로 공간을 만드는 거예요. 프롬프트 앞에 (fermion)이 붙으면 성공.

**4. 설치**

```bash
pip install -U fermion-research
```

맥 기준 패키지 용량은 약 242MB예요. 몇 분 걸릴 수 있어요.

**5. 환경 점검**

```bash
fermion doctor
```

내 기기에서 돌아가는지, 뭐가 부족한지 알려줘요. 여기서 문제가 나오면 아래 오류 해결 프롬프트를 쓰세요.

**6. 첫 실행 (모델 다운로드)**

```bash
fermion chat neutrino-2
```

처음 한 번만 모델 파일 약 4.84GB + 보조 파일 131MB를 내려받아요. 와이파이 속도에 따라 수 분~수십 분 걸려요. 다운로드가 끝나면 바로 채팅이 시작돼요. 두 번째부터는 다운로드 없이 바로 켜져요.

**7. 대화하고 종료하기**
질문을 입력하고 엔터를 누르면 돼요. 추론 모델이라 답하기 전에 잠깐 생각하는 시간이 있어요. 종료는 **/exit** 입력, 또는 Ctrl+C예요. 다시 켤 때는 터미널에서 3번(activate)과 6번 명령어만 다시 입력하면 돼요.

👉 [허깅페이스 모델 페이지 보기](https://huggingface.co/FermionResearch/Neutrino-2)

## 🤖 복사해서 쓰는 프롬프트

막힐 때 ChatGPT·클로드 같은 AI에 그대로 붙여넣으세요. `[대괄호 부분]`만 내 상황으로 바꾸면 돼요.

### 1) 설치 도우미 프롬프트

```text
내 맥에서 Neutrino-2라는 로컬 AI 모델을 실행하려고 해. 단계별로 안내해줘.

내 환경:
- 칩: [예: M2 / M4 / M5]
- 메모리: [예: 16GB]
- macOS 버전: [예: 26.1]
- Python 버전: [python3 --version 결과]

설치 방법은 이래:
1. python3.12 -m venv ~/.venvs/fermion
2. source ~/.venvs/fermion/bin/activate
3. pip install -U fermion-research
4. fermion doctor
5. fermion chat neutrino-2

요구사항: Apple Silicon + macOS 26 이상, Python 3.10 이상. 맥 기본 python3는 3.9라 안 돼.

한 번에 한 단계씩, 내가 결과를 붙여넣으면 다음 단계로 넘어가줘. 명령어는 복사하기 쉽게 코드 블록으로 줘.
```

### 2) 오류 해결 프롬프트

```text
Neutrino-2 설치/실행 중에 오류가 났어. 원인하고 해결 방법 알려줘.

내 환경:
- 칩/메모리: [예: M3, 16GB]
- macOS 버전: [예: 26.0]
- Python 버전: [예: 3.12.4]

실행한 명령어:
[예: pip install -U fermion-research]

에러 메시지 전체:
[여기에 터미널 출력 그대로 붙여넣기]

fermion doctor 결과 (있으면):
[여기에 붙여넣기]

가능한 원인을 확률 순으로 정리하고, 가장 먼저 시도할 해결 명령어부터 단계별로 알려줘. 위험한 명령어(시스템 파일 삭제 등)는 빼줘.
```

### 3) 로컬 AI 활용 프롬프트 예시

인터넷 없이 내 맥에서 도는 추론 모델이라, 민감한 문서나 오프라인 작업에 좋아요. 채팅창에 그대로 넣어보세요.

```text
아래 글을 읽고, 핵심 주장 3개와 각 주장의 근거를 표로 정리해줘. 글에 없는 내용은 지어내지 말고 "근거 없음"이라고 표시해줘.

[글 붙여넣기]
```

```text
아래 코드에서 버그가 될 만한 부분을 찾아줘. 각 항목마다 왜 문제인지, 어떻게 고치는지 수정 코드와 함께 보여줘. 확실하지 않은 건 "추측"이라고 표시해줘.

[코드 붙여넣기]
```

```text
아래 한국어 문장을 자연스러운 영어로 번역해줘. 직역투는 피하고, 비즈니스 이메일 톤으로. 번역문만 먼저 주고, 애매했던 표현이 있으면 아래에 짧게 설명해줘.

[문장 붙여넣기]
```

```text
나는 [주제]를 공부 중이야. 내 이해가 맞는지 확인하게, 한 번에 질문 하나씩 내줘. 내가 답하면 맞았는지 채점하고 틀린 부분만 짧게 설명한 뒤 다음 질문으로 넘어가줘. 총 10문제.
```

## ❓ 자주 막히는 지점

**인텔 맥인데 안 돼요**
Neutrino-2는 Apple Silicon(M1 이상) 전용이에요. 인텔 맥은 지원 목록에 없어요. 윈도우/리눅스 + NVIDIA GPU(RTX 20 이상, VRAM 6GB+)면 그쪽에서는 실행할 수 있어요.

**macOS 버전이 낮아요**
macOS 26 이상이 필요해요. 시스템 설정 → 일반 → 소프트웨어 업데이트에서 올릴 수 있는지 확인하세요. 기기가 macOS 26을 지원하지 않으면 이 모델은 실행할 수 없어요.

**python3 버전이 3.9라고 나와요**
맥 기본 내장 Python이라 그래요. python.org에서 3.12 이상을 설치한 뒤, 가상환경 만들 때 python3.12처럼 버전 붙은 명령어를 쓰세요. 위 설치 도우미 프롬프트를 AI에 붙여넣으면 단계별로 안내받을 수 있어요.

**메모리가 부족하다고 나와요 / 8GB 맥이에요**
제작사 기준은 16GB 맥북에어에서 전체 컨텍스트까지 약 6.3GB 사용이에요. 8GB는 공식 수치가 없어 보장할 수 없어요. 다른 앱을 닫고, 컨텍스트를 줄여서(예: `fermion chat neutrino-2 --ctx 32k`) 시도해 볼 수는 있어요.

**다운로드가 너무 느려요 / 중간에 끊겼어요**
첫 실행 때 약 5GB를 받아요. 유선이나 빠른 와이파이에서 다시 실행하면 이어받거나 검증 후 계속 진행돼요. 저장 공간이 6GB 이상 비어 있는지도 확인하세요.

**답이 느려요**
추론 모델이라 답 전에 생각하는 시간이 있어요. 제작사 측정으로는 팬리스 맥북에어 M5 16GB에서 100 tok/s 이상이지만, 칩 세대와 메모리, 질문 길이에 따라 달라져요. 긴 문서를 넣을수록 느려져요.

**회사에서 써도 돼요?**
아래 라이선스 주의 참고. 개인·연구·교육은 무료, 회사는 규모 조건이 있어요.

## ⚠️ 라이선스 주의

개인·연구·교육용은 무료예요. 회사에서 쓰려면 연 매출과 누적 펀딩이 모두 100만 달러(약 14억 원) 미만인 조직만 1회 등록 후 무료로 쓸 수 있고, 그 이상은 상업 라이선스가 필요해요. (Fermion Community License 1.1)

---

어려운 테크, 말랑하게. **말랑테크**예요 🍡
매일 하나씩 테크 소식 전하니까 팔로우해 두세요.
[인스타그램 @mallangtech 팔로우하기](https://www.instagram.com/mallangtech/)
