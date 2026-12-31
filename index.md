---
layout: default
title: 말랑테크 가이드
---

# 말랑테크 가이드 🍡

어려운 테크, 말랑하게. **말랑테크**예요.

릴스에서 소개한 테크를 직접 써볼 수 있게, 실행 가이드를 모아뒀어요.
각 가이드는 **AI 에이전트에게 링크를 던지면 설치까지 대신 해주는 구조**로 만들었어요. 직접 하기 싫으면 가이드 안의 지시문만 복사하세요.

## 가이드 목록

| 가이드 | 키워드 | 내용 |
|---|---|---|
| [맥북에서 무료로 돌리는 추론 AI, Neutrino-2](neutrino-2) | 맥북 | 52GB 모델을 4.8GB로 압축, 맥북에어에서 오프라인 실행 |
| [말로 설명하면 게임 캐릭터를 그려주는 agent-sprite-forge](sprite-forge) | 게임 | 캐릭터·동작·맵을 말로 만들게 해주는 에이전트 스킬, 브라우저 플레이 게임까지 |

| [숫자 352개로 사람 몸 전체를 바꾸는 Google GNM Body](gnm) | 캐릭터 | 뼈 길이 61 + 살 모양 100을 따로 바꿔 체형 다른 사람을 같은 3D 모델에서 뽑기, Apache 2.0 |

| [AI한테 말하면 영상·3D·게임이 나오는 Render Anything](raea) | 영상 | 편집은 에이전트가, 렌더링은 내 GPU로. 4K 광고 12개 36.5초(제작사 측정), 무료·계정 없음 |

| [보고 듣고 말하는 AI, MiniCPM-o 5.5](minicpm-o) | 대화 | 라이브 영상·소리를 보면서 동시에 말하고 도구 호출, 가중치 Apache 2.0 공개 (공식 언어 영어·중국어) |

## 새 가이드 추가 방법 (운영용)

1. `_template.md`를 복제해서 `<slug>.md`로 만들고 내용 교체
2. 이 파일의 가이드 목록 표에 한 줄 추가
3. `git add . && git commit -m "guide: <slug>" && git push`

---

매일 하나씩 테크 소식 전하니까 팔로우해 두세요.
[인스타그램 @mallangtech](https://www.instagram.com/mallangtech/) · [Threads @mallangtech](https://www.threads.com/@mallangtech)
