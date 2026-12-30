---
layout: default
title: 엔비디아 AI가 컴퓨터 여러 대를 대신 쓰는 NOCA 실행 가이드
---

# 엔비디아 AI가 컴퓨터 여러 대를 대신 쓰는 NOCA 실행 가이드

NVIDIA NOCA(NVIDIA Open Computer Agent)는 AI 에이전트가 데스크톱 앱·브라우저·터미널을 직접 조작하게 해주는 **연구용 실험 도구**예요. 내 컴퓨터를 바로 건드리는 게 아니라, 격리된 가상 컴퓨터(VM)에서 움직이고 행동 기록을 확인할 수 있어요. 이 가이드는 **AI 에이전트에게 그대로 던지면 설치까지 대신 해주는 구조**로 만들었어요.

| | |
|---|---|
| **병렬 실행** | 공식 데모에서 VM 8대·작업 8개를 한 터미널에서 동시 실행 |
| **격리 구조** | 에이전트는 OpenShell 샌드박스, 작업 대상은 분리된 VM |
| **기록 확인** | 도구 승인, 행동 이벤트, 결과를 CLI로 조회 |
| **주의** | 모델 가중치 미포함. 모델 API 키와 비용이 따로 필요 |

## 🤖 AI 에이전트에게 이 가이드를 주고 시키세요

클로드코드·Codex 같은 코딩 에이전트, 또는 터미널을 실행할 수 있는 AI 에이전트에게 아래 지시문을 복사해서 주세요.

```text
이 가이드대로 내 기기에 NVIDIA NOCA를 설치하고, 사진 위치 찾기 데모 실행 준비까지 해줘.
가이드: https://burgunthy.github.io/mallangtech-guides/noca

규칙:
1. 가이드의 "에이전트 실행 절차" 순서를 그대로 따라줘. 사전 조건 체크부터 시작해.
2. 각 단계를 실행한 뒤 결과(명령어와 핵심 출력)를 짧게 보고해줘.
3. 성공 판정 기준을 충족하지 못하면 다음 단계로 넘어가지 말고, 가이드의 실패 분기를 먼저 적용해줘.
4. API 키를 채팅이나 파일에 평문으로 남기지 마. 키 입력은 내가 터미널에서 직접 할게.
5. 가이드에 없는 오류면 원인과 대안을 제시하고, 내 확인 없이 시스템 설정을 바꾸거나 파일을 삭제하지 마.
6. 마지막에 noca version, gateway/router/vm/sandbox 상태 확인 결과로 실행 준비를 증명해줘.
7. 라이선스(Apache-2.0)와 모델 API 비용이 별도라는 점을 마지막에 한 줄로 알려줘.
```

## 🧭 에이전트 실행 절차 (Runbook)

### Step 0. 사전 조건 체크

지원 경로는 Apple Silicon 맥, amd64/arm64 리눅스, Windows WSL2(별도 Ubuntu 데스크톱 대상)예요. Docker, Cosign, Multipass(맥/리눅스 VM 생성 시), Git이 필요합니다. 모델은 이미지 입력과 강제 도구 호출(tool call)을 지원해야 하고, API 키가 필요합니다.

```bash
uname -m
git --version
docker info
cosign version
multipass list
```

- **성공 판정**: Docker 서버 정보 출력, Cosign 버전 출력, Multipass 응답(VM 목록 또는 `No instances found.`)
- **실패 분기**: 도구 누락 → 공식 문서의 플랫폼 준비 단계로 안내하고 사용자 확인 후 설치. Docker 미실행 → 먼저 실행. 인텔 맥 → 공식 퀵스타트 지원 경로가 아니므로 중단하고 보고

### Step 1. 저장소와 CLI 준비

검증 시점 최신 릴리스는 `v0.0.2`예요. CLI 아카이브, 서명된 컨트롤러, `agent-image.json`이 포함된 릴리스를 골라 같은 태그를 CLI·VM·샌드박스에 공통으로 씁니다.

```bash
git clone https://github.com/NVIDIA/NOCA.git
cd NOCA
NOCA_TAG=v0.0.2
```

CLI는 릴리스 페이지에서 플랫폼용 `noca_` 아카이브를 받아 `noca` 실행 파일을 PATH에 두거나, Go가 있으면 소스로 빌드합니다.

```bash
cli_dir="$(mktemp -d)"
git clone --branch "$NOCA_TAG" --single-branch https://github.com/NVIDIA/NOCA.git "$cli_dir"
(cd "$cli_dir" && go build -o noca .)
export PATH="$cli_dir:$PATH"
noca version
```

- **성공 판정**: `noca version` 출력 (소스 빌드는 `dev`로 표시될 수 있음)
- **실패 분기**: 릴리스에 필요한 파일이 없으면 다른 릴리스를 확인하고, 태그를 섞어 쓰지 않기. 리눅스/WSL2는 대상 등록 전에 자격 증명 백엔드 설정이 필요하므로 공식 문서를 따르기

### Step 2. 게이트웨이 시작

```bash
noca gateway start
noca gateway status
```

- **성공 판정**: 상태가 `connected`
- **실패 분기**: 연결 실패 → Docker 실행 상태와 소켓 경로 확인 후 재시도, 그래도 안 되면 출력 원문과 함께 보고

### Step 3. 모델 연결

API 키는 사용자가 터미널에서 직접 입력합니다. 키를 파일이나 채팅에 남기지 마세요. 아래는 NVIDIA 엔드포인트 예시이고, `--type`은 `openai`, `anthropic`, `local`도 지원합니다.

```bash
read -r -s -p 'API key: ' NVIDIA_API_KEY
echo
export NVIDIA_API_KEY
noca router provider create --name my-provider --type nvidia --base-url https://integrate.api.nvidia.com --from-existing
noca router route add --alias noca/planning --provider my-provider --model '<model-id>' --timeout 600
noca router route add --alias noca/general --provider my-provider --model '<model-id>' --timeout 600
noca router start
noca router status
```

- **성공 판정**: `Status: running`과 `noca/planning`, `noca/general` 두 라우트 표시
- **실패 분기**: 모델이 이미지 입력/강제 도구 호출을 지원하지 않으면 다른 모델로 교체. 이름이 이미 있으면 새로 만들지 말고 기존 설정을 먼저 확인

### Step 4. VM과 샌드박스 연결

```bash
noca vm create --service-tag "$NOCA_TAG"
noca vm list
noca sandbox create --name demo --base-tag "$NOCA_TAG" --pull-policy always
noca sandbox link demo <vm-name>
noca sandbox info demo
noca router probe demo
```

- **성공 판정**: VM 상태 `ready`, 샌드박스가 VM에 연결됨, probe 성공
- **실패 분기**: VM 이름은 `noca vm list` 출력의 실제 이름으로 교체. WSL2는 VM 생성 대신 기존 Ubuntu 데스크톱을 SSH로 등록하는 공식 경로를 따르기

### Step 5. 첫 데모 실행 (사진 위치 찾기)

입력 파일이 포함돼 다운로드가 필요 없는 데모예요. 공식 기록 기준 약 30분 걸리고, VM에 인터넷이 필요합니다.

```bash
cd examples/demos/photo-geolocation
./setup.sh <vm-name>
noca task start demo --task-id photo-1 --approve-tools --query "$(cat prompt.txt)"
noca task status demo --task-id photo-1
noca task events demo --task-id photo-1 --limit 20
noca task result demo --task-id photo-1
```

- **성공 판정**: 작업이 끝나고 VM 데스크톱의 `position.txt`에 좌표 한 줄이 생김
- **실패 분기**: `awaiting_input`이면 `noca task feedback list demo --task-id photo-1`로 대기 항목 확인 후 응답하고, 같은 task-id로 다시 시작해 재개. `--approve-tools`를 빼면 도구 실행마다 직접 승인할 수 있음

### 기계가 읽는 요약 (복사 블록)

```yaml
name: NVIDIA NOCA (NVIDIA Open Computer Agent)
type: experimental computer-use agent toolkit for research
requirements:
  host: Apple Silicon Mac, amd64/arm64 Linux, or Windows WSL2 with separate Ubuntu desktop target
  tools: Git, Docker, Cosign, Multipass (macOS/Linux VM creation)
  model: API key required; model must accept images and forced tool calls; no weights bundled; API costs may apply
release_checked: v0.0.2
install:
  - git clone https://github.com/NVIDIA/NOCA.git
  - install noca CLI from the release archive, or build from source with Go
verify:
  - noca version
  - noca gateway status
  - noca router status
  - noca vm list
  - noca sandbox info demo
  - noca router probe demo
run_demo:
  - cd examples/demos/photo-geolocation
  - ./setup.sh <vm-name>
  - noca task start demo --task-id photo-1 --approve-tools --query "$(cat prompt.txt)"
license: Apache-2.0 for NVIDIA-authored project code; third-party components retain their terms
official_repo: https://github.com/NVIDIA/NOCA
official_docs: https://nvidia-noca.docs.buildwithfern.com/noca/docs/overview
```

## ✅ 내 기기에서 되는지 체크

- ✅ **됨** — Apple Silicon 맥 + Docker/Colima + Multipass
- ✅ **됨** — amd64/arm64 리눅스 + Docker + 가상화 지원
- ✅ **됨** — Windows WSL2 + SSH로 닿는 별도 Ubuntu 데스크톱
- ❌ **어려움** — 모델 API 키가 없거나, 모델이 이미지 입력/도구 호출을 지원하지 않는 경우
- ⚠️ 연구용 실험 도구예요. 일상 업무 자동화를 보장하는 완성 제품으로 보면 안 돼요

## 🚀 단계별 설치 (초보자 기준)

**1. 준비물 확인**
Git, Docker, Cosign, Multipass가 필요해요. 맥은 Apple Silicon이어야 하고, Docker 엔진이 켜져 있어야 합니다.

**2. 저장소 받기**

```bash
git clone https://github.com/NVIDIA/NOCA.git
cd NOCA
```

**3. CLI 설치**
릴리스 페이지에서 내 플랫폼용 아카이브를 받아 `noca`를 PATH에 두세요. 검증 시점 최신은 `v0.0.2`예요.

```bash
noca version
```

**4. 게이트웨이와 모델 연결**
위 Runbook Step 2~3을 그대로 따라 하세요. API 키는 터미널에서 직접 입력하고, 어디에도 붙여넣지 마세요.

**5. 가상 컴퓨터 만들기**

```bash
noca vm create --service-tag v0.0.2
noca vm list
```

**6. 데모 실행**
사진 위치 찾기 데모부터 해보세요. 약 30분 걸리고, 중간에 승인을 기다릴 수 있어요.

## 🤖 복사해서 쓰는 프롬프트

### 1) 설치 도우미 프롬프트

```text
내 기기에 NVIDIA NOCA를 설치하려고 해. 단계별로 안내해줘.

내 환경:
- 기기/OS: [예: M3 맥북 / Ubuntu 24.04 / Windows WSL2]
- Docker 설치 여부: [예: 있음, 실행 중]
- 사용할 모델 제공자: [예: NVIDIA / OpenAI / Anthropic / 로컬]

조건:
- 연구용 실험 도구라는 점을 전제로, 격리된 VM에서만 실행해줘.
- API 키는 내가 터미널에서 직접 입력할게. 키를 파일에 남기는 방법은 빼줘.
- 한 번에 한 단계씩, 내가 결과를 붙여넣으면 다음 단계로 넘어가줘.
- 각 단계마다 성공 판정 기준을 같이 알려줘.
```

### 2) 오류 해결 프롬프트

```text
NVIDIA NOCA 설치/실행 중에 오류가 났어. 원인하고 해결 방법 알려줘.

내 환경:
- 기기/OS: [예: M3 맥북, macOS 버전]
- NOCA 태그: [예: v0.0.2]
- 단계: [예: noca vm create]

실행한 명령어:
[여기에 명령어]

에러 메시지 전체:
[여기에 터미널 출력 그대로 붙여넣기. API 키는 지우고 붙여넣기]

가능한 원인을 확률 순으로 정리하고, 가장 먼저 시도할 해결 방법부터 단계별로 알려줘.
```

## ❓ 자주 막히는 지점

**내 컴퓨터를 바로 조작하나요?**
아니요. 에이전트는 샌드박스에서 실행되고, 작업 대상은 분리된 VM이나 등록한 대상 머신이에요. 그래서 실험용으로 분리된 환경을 쓰는 구조입니다.

**무료인가요?**
코드는 Apache-2.0 라이선스예요. 다만 모델 가중치는 포함되지 않아서, 사용하는 모델 API 비용은 따로 들 수 있어요.

**어떤 모델을 써야 하나요?**
이미지(스크린샷) 입력과 강제 도구 호출을 지원하는 모델이어야 해요. 계획용과 실행용 라우트에 서로 다른 모델을 쓸 수도 있습니다.

**작업이 중간에 멈췄어요**
승인이나 답변을 기다리는 상태일 수 있어요. `noca task status`로 확인하고, 대기 항목에 응답한 뒤 같은 task-id로 다시 시작하면 재개됩니다.

## ⚠️ 라이선스/비용 주의

NVIDIA가 작성한 프로젝트 코드는 Apache-2.0 라이선스이고, 서드파티 구성 요소는 각자의 조건을 따릅니다. 모델 제공자, MCP 서버, 외부 서비스의 이용 조건과 비용은 별도로 확인하세요. 에이전트가 외부 자료에 접근할 수 있으므로, 민감한 계정이나 자료가 있는 환경에서는 실행하지 않는 게 안전해요.

공식 저장소: [github.com/NVIDIA/NOCA](https://github.com/NVIDIA/NOCA)

---

어려운 테크, 말랑하게. **말랑테크**예요 🍡
매일 하나씩 테크 소식 전하니까 팔로우해 두세요.
[인스타그램 @mallangtech 팔로우하기](https://www.instagram.com/mallangtech/)
