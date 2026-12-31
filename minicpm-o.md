---
layout: default
title: "보고 듣고 말하는 AI, MiniCPM-o 5.5 실행 가이드"
---

# 보고 듣고 말하는 AI, MiniCPM-o 5.5 실행 가이드

지금 음성 AI는 대부분 턴제예요. 내 말이 끝나야 듣고, 듣고 나서야 답하죠.
그런데 실제 대화는 끼어들고, 화면이 바뀌고, 일이 동시에 벌어집니다.
MiniCPM-o 5.5는 라이브 영상과 소리를 계속 보면서 동시에 말하고, 생각하고, 도구까지 호출하는 모델이에요.
폰 만지는 것까지 보고 "집중하자"고 잔소리하는 데모가 그 증거예요.
가중치까지 Apache 2.0으로 공개됐습니다.

| | |
|---|---|
| **86.4점** | 실시간 대화 벤치마크 FDB v1.5 (제작사 평가, GPT-Live-1 80.1). Omni-StreamingEval 76.6, FDB v3 60.0 |
| **35B-A3B MoE** | 양자화(GGUF Q4_K_M 약 20GB)하면 RAM 32GB 이상 Apple Silicon 맥에서 로컬 실행 가능 (공식 가이드 기준) |
| **Apache 2.0** | 코드와 가중치 모두 공개. 상업 사용 조건은 라이선스 원문 확인 |
| **⚠️ 공식 언어** | **영어·중국어만 공식 지원**입니다. 한국어 대화는 공식 지원이 아니에요 |

> 이 가이드의 명령은 공식 문서(2027-01-01 확인) 기준입니다. 말랑테크가 20GB 가중치를 직접 내려받아 끝까지 실행 검증한 것은 아니에요. 각 단계의 성공 판정으로 직접 확인하면서 진행하세요.

## 🤖 AI 에이전트에게 이 가이드를 주고 시키세요

클로드코드·Codex 같은 코딩 에이전트, 또는 터미널을 실행할 수 있는 AI 에이전트에게 아래 지시문을 복사해서 주세요.

```text
이 가이드대로 내 기기에 MiniCPM-o 5.5를 설치하고 실행 확인까지 해줘.
가이드: https://burgunthy.github.io/mallangtech-guides/minicpm-o

규칙:
1. 가이드의 "에이전트 실행 절차" 순서를 그대로 따라줘. 사전 조건 체크부터 시작해.
2. 공식 문서(https://github.com/OpenBMB/MiniCPM-o)의 현재 안내와 가이드가 다르면 공식 문서를 우선하고, 차이를 보고해줘.
3. 각 단계를 실행한 뒤 결과(명령어와 핵심 출력)를 짧게 보고해줘.
4. 성공 판정 기준을 충족하지 못하면 다음 단계로 넘어가지 말고, 가이드의 실패 분기를 먼저 적용해줘.
5. 가이드에 없는 오류면 원인과 대안을 제시하고, 내 확인 없이 시스템 설정을 바꾸거나 파일을 삭제하지 마.
6. 마지막에 헬스체크 결과와 실제 대화 1회로 실행 성공을 증명해줘.
7. 라이선스/비용/공식 언어(영어·중국어) 조건을 마지막에 한 줄로 알려줘.
```

## 🧭 에이전트 실행 절차 (Runbook)

먼저 경로를 고르세요. **A. 공식 플랫폼에서 바로 체험** (설치 없음, 가장 쉬움) / **B. 맥 로컬 실행** (RAM 32GB 이상) / **C. NVIDIA GPU 서버** (Transformers).

### Step 0. 사전 조건 체크

```bash
uname -s -m                 # macOS arm64 / Linux 확인
sysctl -n hw.memsize        # 맥 RAM (바이트). 32GB = 34359738368 이상 권장
df -h .                     # 디스크 여유 35GB 이상 (맥 로컬 경로)
nvidia-smi                  # NVIDIA GPU 경로면 GPU/VRAM 확인
python3 --version           # 3.12 권장 (공식 테스트 기준)
```

- **성공 판정**: A 경로는 브라우저만 있으면 됨. B 경로는 Apple Silicon + RAM 32GB 이상 + 디스크 35GB 이상. C 경로는 NVIDIA GPU + Python 3.12
- **실패 분기**: RAM 32GB 미만 맥 → 로컬 실행 포기하고 A 경로(공식 플랫폼)나 C 경로로 전환. 공식 언어는 영어·중국어이므로 한국어 대화를 기대하면 중단하고 보고

### Step 1-A. 공식 플랫폼에서 바로 체험 (설치 없음)

공식 플랫폼 https://platform.modelbest.ai 에서 MiniCPM-o 5.5를 바로 써볼 수 있고, API 가이드도 같은 곳에 있습니다. (요금/무료 범위는 플랫폼에서 직접 확인하세요. 이 가이드는 요금을 보장하지 않습니다.)

- **성공 판정**: 플랫폼에서 카메라/마이크를 켜고 영어 또는 중국어로 대화가 이어짐. 말하는 도중 끼어들어도 반응함
- **실패 분기**: 접속/가입 문제 → 공식 레포 README의 플랫폼 링크(Global/CN)가 바뀌었는지 확인

### Step 1-B. 맥 로컬 실행 (llama.cpp-omni)

공식 배포 스킬 문서가 정본입니다: https://github.com/OpenBMB/llama.cpp-omni/blob/main/docs/SKILL.md
요약하면 3층 구조(엔진 llama-omni-server :19095 → 게이트웨이/워커 :8066 → 프론트엔드 :9529)를 순서대로 띄웁니다.

```bash
# 1) GGUF 가중치 다운로드 (HF: openbmb/MiniCPM-o-5_5-gguf)
#    Q4_K_M 약 20GB + audio/vision/tts/token2wav-gguf 폴더 구조를 공식 SKILL 2장대로 배치
# 2) 엔진 빌드
git clone https://github.com/OpenBMB/llama.cpp-omni.git
cd llama.cpp-omni
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
# 3) 엔진 실행 후 omni_init POST 1회 (공식 SKILL 4장 명령 그대로)
./build/bin/llama-omni-server -m <work>/models/MiniCPM-o-5_5-Q4_K_M.gguf \
  -ngl 99 -c 16384 -b 2048 -ub 512 -t 4 --seed 123 --host 127.0.0.1 --port 19095
```

- **성공 판정**: `curl -s http://127.0.0.1:19095/health` 가 `{"engine":"comni","status":"ok"}` 반환, 게이트웨이/프론트까지 띄운 뒤 브라우저(9529)에서 대화 시작 시 음성 응답이 옴
- **실패 분기**: 맥에서는 도구 호출(FC) 모드가 실시간 예산을 초과해 말이 끊깁니다. 공식 안내대로 프론트엔드를 `--disable-fc`로 띄우세요. `incompatible prompt cache` 오류 → 5-step `prompt_cache.gguf`인지 확인. 세션이 계속 대기 → 워커가 이전 탭에 점유된 상태이니 탭을 닫고 재시도

### Step 1-C. NVIDIA GPU 서버 (Transformers / Realtime Server)

```bash
pip install "transformers>=5.27.0" accelerate torch torchaudio "minicpmo-utils[all]>=2.0.5"
# 영상 프레임 추출용 FFmpeg 필요: sudo apt install ffmpeg (Ubuntu) / brew install ffmpeg (macOS)

minicpmo-serve --model-path openbmb/MiniCPM-o-5_5 --host 0.0.0.0 --port 8000 \
  --device cuda --dtype bfloat16 --api-key <직접 정한 키>
```

- **성공 판정**: `curl -s http://127.0.0.1:8000/health` 에서 `status: ok`, `loaded: true`. WebSocket `/v1/realtime` 세션에서 음성 응답이 옴
- **실패 분기**: VRAM 부족 → 양자화 체크포인트(GGUF/AWQ/GPTQ/INT4)나 vLLM-Omni/SGLang-Omni 경로를 공식 문서에서 확인. `--api-key`를 정했으면 클라이언트 인증 헤더를 맞출 것

### Step 2. 실행 확인 (공통)

영어 또는 중국어로 카메라를 켠 채 대화해 보세요. 핵심은 세 가지입니다.

1. 말하는 도중에 끼어들어도 바로 반응하는가
2. 화면이 바뀌면(폰 들기, 자리 비우기) 알아채는가
3. (FC 모드) 대화하면서 도구를 호출하는가

- **성공 판정**: 위 중 최소 1~2번이 실제로 동작
- **실패 분기**: 응답이 턴제로만 오면 풀듀플렉스 모드(omni/audio duplex)로 세션이 열렸는지, 프론트엔드 FC 설정이 맞는지 확인

### 기계가 읽는 요약 (복사 블록)

```yaml
name: MiniCPM-o 5.5
requirements: 체험=브라우저 / 맥 로컬=Apple Silicon RAM>=32GB 디스크>=35GB / 서버=NVIDIA GPU Python3.12
install: 공식 플랫폼 체험, 또는 llama.cpp-omni SKILL, 또는 pip install transformers>=5.27.0 minicpmo-utils[all]
verify: curl localhost:19095/health (맥) 또는 localhost:8000/health (서버)
run: 브라우저 프론트엔드에서 카메라+마이크 대화 (영어/중국어)
license: Apache-2.0 (코드+가중치)
languages: en, zh (한국어 공식 미지원)
official_page: https://github.com/OpenBMB/MiniCPM-o
```

## ✅ 내 기기에서 되는지 체크

- ✅ **됨** — 브라우저로 공식 플랫폼 체험. RAM 32GB 이상 Apple Silicon 맥(양자화 로컬). NVIDIA GPU 서버
- ❌ **안 됨** — RAM 16GB 이하 맥 로컬 실행(가중치만 약 20GB). 한국어 공식 대화
- ⚠️ **주의** — 단독 컴퓨터 조작(CUA)은 아직 미지원이라 배경 에이전트와 페어링해야 해요. 맥 로컬은 도구 호출 모드에서 말이 끊길 수 있어 공식이 `--disable-fc`를 권장합니다

## 🚀 단계별 설치 (초보자 기준)

**1. 일단 체험부터**
설치 전에 공식 플랫폼(https://platform.modelbest.ai)에서 영어/중국어로 먼저 대화해 보세요. 끼어들기 반응이 이 모델의 핵심이에요.

**2. 내 맥 사양 확인**
Apple 메뉴 → 이 Mac에 관하여에서 메모리 32GB 이상인지, 저장 공간 35GB 이상 비었는지 확인하세요.

**3. 에이전트에게 맡기기**
위 지시문을 Claude Code나 Codex에 붙여넣으면 공식 SKILL 문서를 따라 가중치 다운로드부터 헬스체크까지 진행합니다. 20GB 다운로드라 시간이 걸려요.

**4. 대화해 보기**
브라우저 프론트엔드에서 카메라와 마이크를 켜고 영어로 말해 보세요. 중간에 끼어들거나 폰을 들어 올려 보세요.

## 🤖 복사해서 쓰는 프롬프트

### 1) 설치 도우미 프롬프트

```text
내 기기는 [Mac M4 32GB / NVIDIA GPU 서버 등]야.
MiniCPM-o 5.5를 공식 문서 기준으로 설치하고 실행 확인까지 해줘.
가이드: https://burgunthy.github.io/mallangtech-guides/minicpm-o
공식 언어는 영어·중국어인 것 알고 있어. 단계마다 결과 보고하고,
헬스체크와 실제 대화 1회로 성공을 증명해줘.
```

### 2) 오류 해결 프롬프트

```text
MiniCPM-o 5.5 실행 중 아래 오류가 났어. 공식 문서
(https://github.com/OpenBMB/MiniCPM-o) 기준으로 원인과 해결 순서를 알려줘.
시스템 설정 변경이나 파일 삭제는 내 확인 없이 하지 마.

[오류 메시지 붙여넣기]
내 환경: [Mac M4 32GB / GPU 모델 등], 실행 경로: [맥 로컬 / 서버 / 플랫폼]
```

## ❓ 자주 막히는 지점

**한국어로 말하면 안 되나요?**
공식 언어는 영어와 중국어입니다(HF 모델 카드 기준). 한국어는 공식 지원이 아니라 품질이 보장되지 않아요. 영어 회화 연습용으로는 오히려 딱 맞는 구조예요.

**86.4점은 믿을 수 있나요?**
제작사가 발표한 FDB v1.5 평가 결과입니다. GPT-Live-1 80.1과 비교한 수치도 제작사 표 기준이에요. 직접 체험해서 끼어들기 반응으로 판단하세요.

**내 맥에서 정말 돌아가나요?**
공식 가이드는 M5 32GB 맥에서 테스트했고 Q4_K_M 가중치가 약 20GB, RAM 32GB 이상을 권장합니다. M4 iPad 실시간 실행과 메모리 7.58GiB 수치는 제작사 측정이에요.

**컴퓨터를 알아서 조작해 주나요?**
아직 단독으로는 안 됩니다. 공식 문서가 "end-to-end CUA 미지원, 배경 모델/에이전트와 페어링 필요"라고 명시해요.

## ⚠️ 라이선스/비용 주의

- 코드와 가중치 Apache-2.0 공개. 상업 사용 전 라이선스 원문 확인
- 공식 플랫폼/API 요금은 플랫폼에서 직접 확인 (이 가이드는 무료를 보장하지 않음)
- 로컬 실행은 가중치 다운로드 외 비용 없음. 단 RAM/디스크 요구사양이 큼
- 공식 언어 영어·중국어. 한국어 품질 미보장

---

어려운 테크, 말랑하게. **말랑테크**예요 🍡
매일 하나씩 테크 소식 전하니까 팔로우해 두세요.
[인스타그램 @mallangtech 팔로우하기](https://www.instagram.com/mallangtech/)
