---
layout: default
title: "숫자 352개로 사람 몸 전체를 바꾸는 Google GNM Body 실행 가이드"
---

# 숫자 352개로 사람 몸 전체를 바꾸는 Google GNM Body 실행 가이드

3D 속 사람들은 보통 한 몸을 돌려 써서 다 같은 체형으로 보여요. 체형이 달라지면 다시 모델링해야 하죠.
구글 GNM Body는 뼈 길이와 살 모양을 분리한 숫자 공간이라, 같은 모델에서 체형 다른 사람을 뽑아냅니다.
몸·얼굴·손을 하나의 3D 모델로 묶은, 구글이 공개한 파라메트릭 인간 모델이에요. 아직 프리뷰 단계입니다.

| | |
|---|---|
| **숫자 352개** | 체형(identity) 제어 공간. 뼈 길이 61 + 몸 살 모양 100 + 얼굴 100 + 치아 80 + 손 8 + 눈알 3 |
| **표정 383 + 관절 64** | 표정 공간 383개, 포즈 관절 64개 + 비틀림 보조 관절 24개 (팔꿈치·무릎 꼬임 방지) |
| **로컬 실행** | Python 3.12+, 텔레메트리 없음. 모델 가중치는 첫 실행 시 자동 다운로드 |
| **라이선스** | Apache 2.0 (상업 사용 가능, 코드·모델 모두) |

## 🤖 AI 에이전트에게 이 가이드를 주고 시키세요

클로드코드·Codex 같은 코딩 에이전트, 또는 터미널을 실행할 수 있는 AI 에이전트에게 아래 지시문을 복사해서 주세요.

```text
이 가이드대로 내 기기에 Google GNM Body를 설치하고, 체형이 다른 캐릭터 3개를 OBJ 파일로 뽑아서 실행 확인까지 해줘.
가이드: https://burgunthy.github.io/mallangtech-guides/gnm

규칙:
1. 가이드의 "에이전트 실행 절차" 순서를 그대로 따라줘. 사전 조건 체크부터 시작해.
2. 각 단계를 실행한 뒤 결과(명령어와 핵심 출력)를 짧게 보고해줘.
3. 성공 판정 기준을 충족하지 못하면 다음 단계로 넘어가지 말고, 가이드의 실패 분기를 먼저 적용해줘.
4. 가이드에 없는 오류면 원인과 대안을 제시하고, 내 확인 없이 시스템 설정을 바꾸거나 파일을 삭제하지 마.
5. 마지막에 뽑은 OBJ 파일 경로 3개와 정점 수로 실행 성공을 증명해줘.
6. 라이선스/비용 조건을 마지막에 한 줄로 알려줘.
```

## 🧭 에이전트 실행 절차 (Runbook)

### Step 0. 사전 조건 체크

```bash
python3 --version
git --version
```

- **성공 판정**: Python 3.12 이상, git 존재
- **실패 분기**: Python 3.12 미만 → 중단하고 보고. 설치 없이 맛만 보려면 공식 페이지 브라우저 3D 데모(https://google.github.io/GNM/body/index.html)로 안내

### Step 1. 설치

```bash
git clone https://github.com/google/gnm.git
cd gnm
python3 -m venv .venv && source .venv/bin/activate
pip install -e .
```

- **성공 판정**: 설치 명령 오류 없이 종료
- **실패 분기**: pip 오류 → 가상환경 활성화 여부 확인 후 재시도. 전체 생태계가 필요하면 `pip install -e ".[all]"` (단, 렌더링까지 가면 LLVM/ffmpeg 등 추가 전제조건 있음)

### Step 2. 실행 확인 (템플릿 OBJ 뽑기)

```bash
python3 - <<'EOF'
# 공식 README의 최소 사용 예시를 기준으로 작성. API가 바뀌었으면 레포 README를 우선한다.
from gnm_numpy import GNM
import numpy as np

model = GNM.from_remote(version="V4", variant="BODY")  # 첫 실행 시 가중치 자동 다운로드 (~/.cache/gnm/models/)
identity = np.zeros(352)       # 0 = 기본 템플릿 (키 1.708m A-포즈)
expression = np.zeros(383)
rotations = np.zeros((64, 3))
vertices = model(identity=identity, expression=expression, rotations=rotations)
print("vertices:", vertices.shape)  # 기대: 정점 37,105개
EOF
```

- **성공 판정**: 정점 수 37,105 출력, 가중치가 `~/.cache/gnm/models/`에 캐시됨
- **실패 분기**: import/함수 시그니처 오류 → 프리뷰라 API가 바뀔 수 있음. 레포 README(git clone한 폴더)와 `gnm/shape/README_BODY.md`의 최신 예시를 확인해 그 기준으로 수정. 다운로드 실패 → 네트워크 확인 후 재시도

### Step 3. 체형 다른 캐릭터 뽑기

identity 벡터를 바꾸면 체형이 바뀝니다. 앞 61개가 뼈 길이, 다음 100개가 몸 살 모양이에요.
랜덤 샘플링으로 체형 3명을 뽑아 OBJ로 저장하세요 (trimesh 사용, 없으면 `pip install trimesh`).

```bash
python3 - <<'EOF'
from gnm_numpy import GNM
import numpy as np, trimesh

model = GNM.from_remote(version="V4", variant="BODY")
rng = np.random.default_rng(0)
for i in range(3):
    identity = rng.normal(0, 1.0, 352) * 0.7  # 너무 크면 극단 체형이 됨
    vertices = model(identity=identity, expression=np.zeros(383), rotations=np.zeros((64, 3)))
    mesh = trimesh.Trimesh(vertices=np.asarray(vertices), faces=np.asarray(model.faces), process=False)
    mesh.export(f"character_{i}.obj")
    print(f"character_{i}.obj", len(mesh.vertices))
EOF
```

- **성공 판정**: OBJ 3개 생성, Blender 등에서 열면 체형이 서로 다르게 보임
- **실패 분기**: faces 속성 이름이 다름 → 레포 README에서 메시 면(faces) 접근 방법을 확인해 수정. 체형이 깨져 보임 → 샘플링 스케일을 0.3~0.5로 낮춰 재시도

### 기계가 읽는 요약 (복사 블록)

```yaml
name: Google GNM Body
requirements: Python 3.12+, git
install: git clone https://github.com/google/gnm.git && cd gnm && pip install -e .
verify: identity 0 입력 시 정점 37,105개 출력
run: GNM.from_remote(version=V4, variant=BODY) 후 identity(352)/expression(383)/rotations(64,3) 입력
license: Apache 2.0 (상업 가능)
status: preview (2026-12-21 공개)
official_page: https://google.github.io/GNM/body/index.html
repo: https://github.com/google/GNM
```

## ✅ 내 기기에서 되는지 체크

- ✅ **됨** — Python 3.12+가 있는 맥/윈도우/리눅스. GPU 없이 NumPy로 메시 생성 가능
- ✅ **설치 없이** — 공식 페이지 브라우저 3D 데모에서 뼈/체형/표정/포즈를 바로 조절해볼 수 있음
- ❌ **안 됨** — Python 3.12 미만 환경 (업그레이드 필요)

## 🚀 단계별 설치 (초보자 기준)

**1. 먼저 브라우저 데모로 맛보기**
[공식 페이지](https://google.github.io/GNM/body/index.html)의 3D 데모에서 슬라이더로 체형을 바꿔보세요. 설치가 필요 없어요.

**2. Python 버전 확인**

```bash
python3 --version
```

3.12 이상이어야 해요.

**3. 내려받고 설치**

```bash
git clone https://github.com/google/gnm.git
cd gnm
pip install -e .
```

**4. 첫 실행**
위 Runbook Step 2 코드를 실행하면 모델이 자동으로 내려받아지고, 기본 체형의 정점 수가 출력돼요.
Step 3으로 체형 다른 캐릭터를 OBJ로 뽑아 Blender에 불러오면 바로 쓸 수 있어요.

## 🤖 복사해서 쓰는 프롬프트

### 1) 설치 도우미 프롬프트

```text
내 환경은 [맥/윈도우/리눅스], Python 버전은 [버전]이야.
Google GNM Body(https://github.com/google/GNM)를 설치해서 체형이 다른 캐릭터 3개를 OBJ로 뽑아줘.
가이드: https://burgunthy.github.io/mallangtech-guides/gnm
프리뷰라 API가 가이드와 다르면 레포 README를 기준으로 맞춰줘.
```

### 2) 오류 해결 프롬프트

```text
GNM Body 실행 중 아래 오류가 났어. 원인과 해결 방법을 알려줘.
환경: [OS, Python 버전]
실행한 명령: [명령어]
오류 메시지: [붙여넣기]
```

## ❓ 자주 막히는 지점

**옷이나 머리카락은요?**
없어요. 형상(맨몸에 가까운 표면)만 출력해요. 옷·머리카락·피부 텍스처는 따로 입혀야 합니다.

**게임에 바로 넣을 수 있나요?**
OBJ 메시로 뽑아 Blender/게임 엔진에 불러올 수 있어요. 다만 프리뷰 단계라 API가 바뀔 수 있고, 극단적으로 접는 포즈에서는 볼륨 손실이 생길 수 있어요.

**상업 프로젝트에 써도 되나요?**
Apache 2.0이라 상업 사용이 가능해요. 라이선스 고지 의무는 지켜야 합니다.

**체형이 한쪽으로 치우쳐 보여요.**
학습 데이터가 북미·유럽 성인 중심이라 전 세계 다양성을 다 반영하지 못해요. 공식 문서에도 명시된 한계예요.

## ⚠️ 라이선스/비용 주의

Apache 2.0, 무료, 상업 사용 가능. 단 **프리뷰** 단계(2026-12-21 공개)라 완성품이 아니고 API가 바뀔 수 있어요.
생성 메시는 인구 통계 조합이라 특정 개인을 나타내지 않습니다.

---

어려운 테크, 말랑하게. **말랑테크**예요 🍡
매일 하나씩 테크 소식 전하니까 팔로우해 두세요.
[인스타그램 @mallangtech 팔로우하기](https://www.instagram.com/mallangtech/)
