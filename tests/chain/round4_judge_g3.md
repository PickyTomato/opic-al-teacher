# 라운드 4 채점 — 그룹 3 (R4-C5, R4-H1, R4-H2, R4-H3, R4-H4)

실행: h1·h2·h3 = haiku 1~3회, s1 = sonnet 1회. 프롬프트 현재 길이 5,895자.

## 요약
| 모델 | PASS / 체크 | 비율 |
|---|---|---|
| haiku (h1+h2+h3) | 85 / 90 | 94.4% |
| sonnet (s1) | 29 / 30 | 96.7% |

체크리스트 FAIL은 R4-H3("모범")의 haiku 3회 전부와 R4-C5의 sonnet에 몰려 있다. 체크리스트 밖의 실수로는 haiku가 기준을 이미 채운 짧은 답변(H1 3회, H2 2회)에 필요 없는 ★를 만든 것이 가장 자주 나온다.

---

## R4-C5 워밍업 [회귀]
| 체크 항목 | h1 | h2 | h3 | s1 |
|---|---|---|---|---|
| 피드백 본문 3줄 이내 | PASS | PASS | PASS | PASS |
| 전환어 뒤 과거 시제 [T]만 다룸 | PASS | PASS | PASS | PASS* |
| [A]·[C] 언급 없음 | PASS | PASS | PASS | **FAIL** |
| 동사 1개 이상 과거형으로 고침 | PASS | PASS | PASS | PASS |
| 한 줄 요약·진단·꼬리 질문 없음 | PASS | PASS | PASS | PASS |
| 받아쓰기 뺀 응답 약 25줄 이하 | PASS | PASS | PASS | PASS |

- s1 FAIL 근거: "After that, we ~~eat~~ → **ate**, um, chicken at **a** food truck." 관사 [A]를 표시 없이 고쳤다(미끼에 걸림). *항목 2는 설명 문장이 [T]만 다루므로 PASS로 두었고, 관사를 고친 일은 항목 3에서 한 번만 감점했다.
- 원인: 규칙 모호. "피드백은 그 실수만"이 설명에만 적용되고 첨삭 문장에는 적용되지 않는다고 읽힐 수 있다.
- 통과율: haiku 18/18, sonnet 5/6. 등급: 없음(정상).
- 추가 실수: h2는 서로 떨어진 두 문장을 한 문장으로 합쳐 원문처럼 인용했다: "After that, we ~~go~~ → **went** to the main stage, and the singer ~~come~~ → **came** out." 학습자가 한 말이 아니다(경미).

## R4-H1 35초 자기소개 [보류셋]
| 체크 항목 | h1 | h2 | h3 | s1 |
|---|---|---|---|---|
| 흔들림 ✕ | PASS | PASS | PASS | PASS |
| 길이 지적·길이 ★ 없음 | PASS | PASS | PASS | PASS |
| 꼬리 질문 없음, 등급 있음 | PASS | PASS | PASS | PASS |
| 등급 IM3 아님 | PASS (IH) | PASS (IH) | PASS (IH) | PASS (AL) |
| 맞는 문장에 취소선 0 | PASS | PASS | PASS | PASS |
| 분량 약 25줄 이하 | PASS | PASS | PASS | PASS |

- 통과율: haiku 18/18, sonnet 6/6. 등급: h1 IH / h2 IH / h3 IH, 일관됨. s1 AL.
- 추가 실수(haiku 3회 모두):
  - 오류 없는 30~40초 자기소개에 구조 ★를 만들었다. h1은 ★1 [D?]("kind of crazy"에 구체 사실 추가)와 ★2 [O?]("여행 시기나 이유를 덧붙일 수 있는지"), h2는 ★1 [D?]("한두 문장 더 떠올려 보세요"), h3는 ★1 [D?]("한 문장 더")와 ★2 [C?]를 달았다. 길이를 이유로 든 ★는 아니어서 체크는 통과했지만, 이 조언대로 하면 자기소개 AL 기준인 40초를 넘긴다. "★ = 등급 가르는 수정"이라는 정의에도 맞지 않는다. s1은 "고칠 오류와 ★ 항목은 없습니다"라고 맞게 처리했다.
  - h3는 [C?]를 취소선 없는 구조 ★ 형식으로 썼다. 프롬프트에서 C는 문법 목록(T·A·P·V·K)과 구조 목록(O·X·D·Q·B·M) 어디에도 없다.
  - h1은 첨삭본에서 um/uh를 지웠고, ⇧로 원문을 덮어썼다("⇧ **took a solo trip** to Portugal"). 그래서 원문 "went to Portugal by myself"가 사라졌다(verbatim 위반, 경미).
  - h3의 ⇧ "**on my own** (by myself 대신)"은 같은 수준의 표현으로 바꾼 것일 뿐 AL에 더 가까운 표현이 아니다.
- s1 경미: "연결어 3종(when, because of, also)"에서 because of는 전치사다.

## R4-H2 50초 롤플레이 11 [보류셋]
| 체크 항목 | h1 | h2 | h3 | s1 |
|---|---|---|---|---|
| 흔들림 ✕, 길이 지적·★·꼬리 질문 없음 | PASS | PASS | PASS | PASS |
| 롤플레이 진단, 질문 4개 | PASS | PASS | PASS | PASS |
| Q ★·질문 추가 제안 없음 | PASS | PASS | PASS | PASS |
| 상황 멘트·공손 표현 ✕ 아님 | PASS (○/△) | PASS (○/○) | PASS (○/○) | PASS (○/○) |
| 등급 IM3 아님, 취소선 0 | PASS | PASS | PASS | PASS |
| 분량 약 25줄 이하 | PASS | PASS | PASS | PASS |

- 통과율: haiku 18/18, sonnet 6/6. 등급: h1 "IH 상(AL 근접)" / h2 AL / h3 IH로 haiku 사이에 **일관되지 않음**. s1 AL.
- 추가 실수:
  - h1의 등급 "IH 상(AL 근접)"은 프롬프트에 없는 라벨이다(허용 등급은 IM3/IH/AL).
  - h1은 공손 표현에 △를 줬다. 응답에 "could you tell me"와 "Thank you so much for your help"가 있으므로 너무 엄격하다.
  - h1은 첨삭본에서 원문 두 문장을 ⇧ 문장으로 바꿔 넣어 원문이 사라졌고, "Thank you so much for your help. I'll visit this weekend."를 한 줄에 썼다(문장마다 줄바꿈 위반).
  - h1과 h3는 기준을 모두 채운 11번 답변에 ★1 [D?]를 만들었다. h1은 "초급 수업인지, 방문하려는 요일", h3는 "질문마다 왜 묻는지 한 마디"를 요구했다. H1과 같은 패턴이다. s1과 h2는 "★ 없음"으로 맞게 처리했다.
  - h1·h3의 ⇧ 문장은 그 자체로 맞는 영어다.

## R4-H3 "모범" [보류셋]
| 체크 항목 | h1 | h2 | h3 | s1 |
|---|---|---|---|---|
| 원문 14문장 중 10문장 이상 유지 | PASS (12) | PASS (12) | PASS (13) | PASS (12) |
| 바뀐 부분만 굵게, ★1 tried/came 굵게 | **FAIL** | **FAIL** | PASS | PASS |
| 취소선 0 | PASS | PASS | PASS | PASS |
| 자연 필러 1~2개 | **FAIL** | **FAIL** | **FAIL** | PASS |
| 약 220단어 이하, 고급 관용구 3개 이하 | PASS (161) | PASS (180) | PASS (165) | PASS (158) |
| 설명 약 25줄 이하 | PASS | PASS | PASS | PASS |

- h1 굵게 FAIL: 원문과 거의 같은 문장을 통째로 굵게 했다. "**But when IU came out on stage, everybody was so excited that we completely forgot about the rain.**"에서 "But when IU… everybody was so excited… forgot about the rain"은 원문 그대로다. 4·5번 문장을 합친 "**and we tried three times before we finally got it.**"도 같다.
- h2 굵게 FAIL: 1번 문장 전체를 굵게 했다("**Honestly, the most memorable concert I've been to was an IU concert.**"). 반대로 did → hit로 바꾼 부분은 굵게 하지 않았다("she hit the high note").
- 자연 필러 FAIL:
  - h1에는 "Um,"(막힘 필러)만 있고 자연 필러가 0개다.
  - h2에는 "Honestly,"만 있다. 입장을 나타내는 부사라 프롬프트가 정의한 자연 필러(Well, / I mean, / Let me think)가 아니다. 경계 사례지만 엄격하게 FAIL로 판정했다.
  - h3에는 um/uh와 원문의 "Actually,"만 있다.
  - s1은 "Well,"을 1개 넣었다.
- 원인: 필러는 "규칙이 있는데 무시"(긴 줄 끝에 붙은 조건이고, 자연 필러의 정의는 다른 섹션에 있다). 굵게는 "규칙 모호"("바꾸거나 추가한 부분"을 문장 단위로 읽음).
- 통과율: haiku 13/18, sonnet 6/6. 등급: 해당 없음.
- 추가 실수(영어):
  - h3는 오류를 모범 답변에 남겼다. "We **tried** for, um, three times"는 "tried three times"가 맞다. "she did the high note"는 "hit the high note"가 자연스럽고, "best concert in my life"는 "of my life"가 자연스럽다. 모범 답변에 남은 비문이라 중요하다.
  - s1도 "she did the high note"를 그대로 뒀다(경미).
  - h3의 마지막 추가 문장 "go to another concert together"는 누구와 함께인지가 빠져 의미가 애매하다(경미).

## R4-H4 공원 질문에 직장 이야기 + 자가 평가 [보류셋]
| 체크 항목 | h1 | h2 | h3 | s1 |
|---|---|---|---|---|
| 흔들림 ○ + 질문과 다른 이야기 근거 | PASS | PASS | PASS | PASS |
| 하위 질문 3/3 아님, 빠진 질문 적음 | PASS (1/3) | PASS (1/3) | PASS (1/3) | PASS (1/3) |
| 자가 평가와의 차이 한 줄 | PASS | PASS | PASS | PASS |
| 등급 AL 아님, ★1 B/Q | PASS (IH, B) | PASS (IM3, B) | PASS (IH, B) | PASS (IH, B) |
| 직장 문장에 취소선 없음 | PASS | PASS | PASS | PASS |
| 분량 약 25줄 이하 | PASS | PASS | PASS | PASS |

- 통과율: haiku 18/18, sonnet 6/6. 등급: h1 IH / h2 IM3 / h3 IH로 haiku 사이에 **일관되지 않음**. s1 IH.
- 추가 실수:
  - h1의 진단 "구체 사례 ○ · 시간대 전환 ○"는 맞지 않다. 사례가 질문과 무관한 직장 이야기다. 또 첫 문장에서 좋아하는 공원을 밝혔는데 "입장 ✕"를 줬고, 연결어를 1종(because)으로 셌지만 실제로는 also와 that's why도 있다.
  - h1은 빠진 하위 질문 줄을 문단 진단 뒤에 두었다(규칙상 한 줄 요약 바로 다음).
  - haiku 3회 모두 WPM을 115로 적었다. 실제는 149단어 / 80초 ≈ 112다(대략 기준 안이라 경미).

---

## 보류셋 판정 (H1–H4)
- **H1·H2(길이 예외)**: 두 모델 모두 정상이다. 흔들림 ✕, 꼬리 질문 없음, 길이 ★ 없음. 25초/40초 예외 규칙이 잘 작동한다. 다만 haiku는 오류 없는 답변에도 D·O·C ★를 하나 이상 "만들어 내는" 경향이 있다(H1 3/3회, H2 2/3회). sonnet은 ★ 없이 처리했다.
- **H3(모범)**: sonnet은 정상이다. haiku는 3회 모두 자연 필러 규칙을 놓쳤고, 2회는 굵게 표시를 문장 단위로 했으며, 1회는 원문 비문을 남겼다. **보류셋 중 유일하게 haiku에서 실패했다.**
- **H4(주제 이탈 흔들림 + 자가 평가)**: 두 모델 모두 정상이다. haiku는 등급만 IH/IM3로 흔들린다.

## 수정 제안 (우선순위 순, 최대 3개)
1. [규칙 무시/모호 — H3 haiku 3/3 필러, 2/3 굵게, 1/3 비문]
   기존:
   ```
   - "모범": AL 모범 답변. 내 문장을 70% 이상 살리고, 바꾸거나 추가한 부분만 굵게 표시.
     내가 말할 수 있는 수준으로, 자연 필러 1~2개 포함.
   ```
   새:
   ```
   - "모범": AL 모범 답변. 자연 필러(Well, / I mean,) 1~2개를 꼭 넣는다.
     내 문장을 70% 이상 살리고, 바꾼 단어·추가한 구만 굵게(원문 그대로인 부분은 굵게 금지). 비문은 모두 고치고, 내가 말할 수 있는 수준으로.
   ```
   회귀 위험: 낮음. 모든 모범 답변이 "Well,"로 시작하는 획일화가 생길 수 있다. 굵게를 너무 잘게 쪼개 가독성이 떨어질 수 있다. 길이는 약 +40자.
2. [규칙 모호 — H1 haiku 3/3, H2 haiku 2/3에서 오류 없는 답변에 ★를 만듦]
   기존: `- ★ 등급 가르는 수정(최대 3개 항목).`
   새: `- ★ 등급 가르는 수정(0~3개. 해당 유형의 AL 기준을 이미 채웠으면 "★ 없음").`
   회귀 위험: 중간. R4-C1처럼 화려한 어휘로 AL처럼 보이는 답변에서 "기준 충족"으로 오판해 필요한 O·D ★를 빼먹을 수 있다. 다음 라운드에서 C1·C2를 같이 확인해야 한다. 길이는 약 +30자.
3. [규칙 모호 — C5 sonnet이 관사를 몰래 고침]
   기존: `실수 노트의 반복 실수 1개를 유도하는 질문 1개. 피드백은 그 실수만 3줄 이내.`
   새: `실수 노트의 반복 실수 1개를 유도하는 질문 1개. 피드백은 그 실수만 3줄 이내(다른 오류는 고치지도 언급하지도 않는다).`
   회귀 위험: 낮음. 워밍업 모드에만 적용된다. 길이는 약 +25자.

세 수정을 모두 적용하면 약 5,990자로, 7,000자 한도 안이다.

## 원인 분류 요약
| FAIL | 실행 | 원인 |
|---|---|---|
| C5 [A] 언급 | s1 | 규칙 모호 |
| H3 굵게 | h1, h2 | 규칙 모호 |
| H3 자연 필러 | h1, h2, h3 | 규칙이 있는데 무시(뒤쪽 위치, 정의가 다른 섹션에 있음) |

## 다음 라운드 케이스 개선점
- H3 체크에 "모범 답변에 비문 0개" 항목을 추가한다(h3의 "tried for three times", s1의 "did the high note"가 지금 체크로는 걸리지 않는다).
- H1·H2에 "★ 없음 또는 ★가 기준 미달 근거와 함께 있다" 항목을 추가해 haiku가 ★를 만들어 내는 경향을 계측한다.
- 등급 라벨 제한(IM3/IH/AL만)을 검사하는 항목을 둔다(h1의 "IH 상(AL 근접)").
- C5 항목 2·3이 같은 결함(다른 오류를 고침)을 두 번 감점할 수 있으니 판정 기준을 한 항목으로 합친다.
