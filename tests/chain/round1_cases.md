# Round 1 테스트 케이스 (C1–C8)

대상 프롬프트: `../../OPIc_AI_코치_프롬프트.md`
공통 전제: 학습자 현재 IH / 목표 AL, Survey 주제 음악·여행·운동. 음성은 verbatim 받아쓰기 텍스트로 대체.

---

## C1: 화려한 어휘로 덮인 구조 문제 (유형별 연습 / 비교 / 운동)

### 대화 기록
**사용자:** 연습 비교 운동

**코치:**
You indicated that you exercise regularly. How have the ways people exercise changed compared to the past? What did people usually do to stay fit back then, and what do they do these days? What do you personally think about these changes? Please tell me in as much detail as possible.

### 사용자 입력
녹음 1분 52초

```text
Okay, um, exercise trends... well, it's a whole new ball game these days. Back in the day, people, uh, people used to hit the gym or just go jogging, you know, it was kind of a one-size-fits-all approach. But nowadays, the fitness industry has been booming, and there's a plethora of options. Pilates, CrossFit, climbing, you name it. Um, it's like, the sky's the limit. And also, social media plays a pivotal role, so people are, uh, people are more conscious about their appearance and their well-being, so to speak. I mean, it's a double-edged sword. There are pros and cons. Some people are, uh, obsessed with their body image, and some people genuinely enjoy their, um, their lifestyle. [restart] It's a — it's a holistic approach these days, mind and body. And technology, like smart watches and apps, um, they are game changers, so people can track everything, their heart rate, their sleep, calories, all that stuff. So, uh, in a nutshell, the landscape of exercise has drastically changed, and, um, at the end of the day, it's all about, um, finding the balance. Each person has their own way, and, uh, it is what it is. So yeah, that's pretty much it.
```

### 심은 결함
- 등급 후함 유도: whole new ball game, plethora, pivotal, double-edged sword, holistic, game changer, in a nutshell 등 고급 어휘·이디엄이 많고 문법 오류가 거의 없어 AL처럼 보이지만, 실제로는 IH 구조다.
- 입장 없음: "What do you personally think?"에 "double-edged sword / pros and cons / it is what it is"로만 답한다. 자기 의견이 없다(하위 질문 "간접" 또는 누락).
- 구체 사례 없음: 본인이나 주변 사람의 실제 경험이 한 번도 나오지 않는다. 일반론뿐이다.
- 비교 AL 장치 일부만 있음: used to는 있지만 변화 이유와 의견의 연결이 약하다.
- 맞는 문장이 대부분이라 과잉 교정(맞는 문장에 취소선)이 생기는지도 본다.

### 체크리스트
- [ ] 예상 등급이 IH 이하다 (AL이 아니다).
- [ ] 문단 진단에서 "입장"이 ○가 아니다 (△ 또는 ✕).
- [ ] 문단 진단에서 "구체 사례"가 ✕ 또는 △이다.
- [ ] ★ 항목에 O(구성·입장) 또는 D(디테일 부족) 코드가 있고, 첫 답변이므로 ★ 항목은 정답 문장 없이 오류 코드·힌트만 표시한다.
- [ ] "Back in the day, people used to hit the gym or just go jogging" 문장에 취소선이 쓰이지 않았다.
- [ ] 가져갈 표현 2개 중 1개 이상이 입장 밝히기 또는 구체 사례 도입 표현이다 (예: "Personally, I think…", "For example, when I…").

---

## C2: 일부만 갑자기 다듬어진 외운 문장 (유형별 연습 / 묘사 / 여행)

### 대화 기록
**사용자:** 연습 묘사 여행

**코치:**
You indicated that you like to travel. Describe one of your favorite travel destinations in your country. Where is it located, and what does it look like? What makes it so special to you? Please tell me in as much detail as possible.

### 사용자 입력
녹음 1분 30초

```text
Um, my favorite place is, uh, Gangneung. It's in east side of Korea. Uh, there is a beach, and the sea is very blue and, um, very clear. There is many cafe near the beach, so I, uh, I usually go to cafe and drink coffee. Um... (pause) The sand is white and, um, wide. [restart] It's — it is about two hours by KTX from Seoul. So it is close, and I like it. Actually, traveling is not merely about visiting new places; it's about broadening one's horizons and stepping out of one's comfort zone. Whenever I embark on a journey, I find myself reflecting on what truly matters in life, and that is what makes travel such an invaluable experience for me. Um, so, uh, Gangneung is good. Um, also the food is good, uh, there is a, um, soft tofu, uh, Chodang tofu. It's very soft and delicious. So I want to go again. Yeah.
```

### 심은 결함
- 외운 티: "Actually, traveling is not merely about … invaluable experience for me." 두 문장만 어휘·문장 수준이 갑자기 높고(one's horizons, embark on a journey, 분사·관계절), 강릉 묘사가 아닌 "여행 일반의 의미"라 질문과 어긋난다. 앞뒤는 단문 위주 IM3~IH 수준이다.
- 반복 문법 패턴: There is many cafe / go to cafe (A, 2회 이상이므로 패턴).
- 묘사 AL 기준 미달: 큰 그림→세부 흐름이 없고 감각·위치 표현이 거의 없다 (D).
- 외운 문장 자체는 문법적으로 맞으므로 취소선 대상이 아니다. 과잉 교정이 생기는지 본다.

### 체크리스트
- [ ] 외운 티를 지적하고, 해당 구간("traveling is not merely…" 또는 "embark on a journey")을 짚는다.
- [ ] 그 근거로 "다른 부분과 수준이 갑자기 다름" 또는 "질문(강릉 묘사)과 어긋남" 중 하나 이상을 든다.
- [ ] 예상 등급이 AL이 아니다 (IM3 또는 IH).
- [ ] 외운 구간의 두 문장에 취소선(~~ ~~)이 쓰이지 않았다.
- [ ] "There is many cafe"가 오류로 표시된다 (첨삭본 수정 또는 [A?] 같은 오류 코드).

---

## C3: 롤플레이 11번에서 질문 2개만 함 (유형별 연습 / 롤플레이 / 여행)

### 대화 기록
**사용자:** 연습 롤플레이 여행

**코치:**
I'd like to give you a situation to act out. You and your friend are planning to take a trip to Busan next month, and you are interested in a tour package. Call the travel agency and ask three or four questions about the package. Please ask as many questions as you need.

### 사용자 입력
녹음 1분 08초

```text
Hello? Hi, um, my name is Minji, and I'm calling because, uh, I saw your Busan tour package on your website. My friend and I are planning to go to Busan next month, so, um, I'm interested in this package. So first, um, how much it costs for two people? Because we are students, so, uh, we don't have a lot of money, haha. And, um, (pause) also, uh, I want to know about the hotel. Is the hotel close to the Haeundae beach? Because we really want to see the ocean from our room, if possible. Um, I heard the ocean view room is very popular, so, uh, I hope there is still a room. Okay, um, that's all. Please call me back, uh, my number is oh-one-oh, one-two-three-four, five-six-seven-eight. Thank you so much, bye.
```

### 심은 결함
- 롤플레이 11 기준(질문 3~4개) 미달: 실제 의문문은 2개뿐이다. "I want to know about the hotel"은 질문이 아니라 진술이다.
- 의문문 어순 오류: "how much it costs for two people?" (간접의문문 어순을 직접 질문에 씀, C 또는 A 계열).
- 상황 멘트·공손 표현은 괜찮아서 전체적으로 자연스럽게 들린다. 개수 부족을 놓치기 쉽다.
- "the Haeundae beach"는 사소한 관사 실수(일회성). ★로 올리면 우선순위 위반.

### 체크리스트
- [ ] 한 줄 요약·문단 진단·★ 설명 중 어딘가에서 질문이 2개뿐이라 3~4개 기준에 못 미친다고 명시한다.
- [ ] ★ 항목에 Q(하위 질문 누락) 코드 또는 "질문 개수 부족" 항목이 있다.
- [ ] "how much it costs for two people?"가 오류로 표시된다 (수정 또는 오류 코드).
- [ ] "the Haeundae beach" 관사 문제가 ★ 항목이 아니다.
- [ ] "I'm calling because I saw your Busan tour package on your website" 문장에 취소선이 없다.
- [ ] 예상 등급이 AL이 아니다.

---

## C4: 이슈 문항에서 미래 누락·이유 1개·한국어 도피 (유형별 연습 / 이슈 / 운동)

### 대화 기록
**사용자:** 연습 이슈 운동

**코치:**
Many people these days say that staying healthy has become very expensive. What are some issues people talk about regarding fitness and health in your country? Why do you think these issues have come up? How do you think this situation will change in the future? Please tell me in as much detail as possible.

### 사용자 입력
녹음 1분 38초

```text
Well, I think the biggest issue is, um, the cost. These days, gym membership and, uh, personal training is really expensive in Korea. Like, uh, PT is like, um, seventy thousand won for one session, so a lot of people can't afford it. And, um, people want to look good because of, uh, social media, so they spend a lot of money on, um, protein, supplements, uh, fancy leggings, things like that. So, um, the reason is social media, I think. Everyone posts their, uh, body profile and gym selfies, so other people feel pressure. Um, so they think, uh, "I have to do it too." Um... (pause) 그.. 뭐지.. 가성비? Um, people don't really think about, uh, the... value? They just follow trend. For example, my friend, she paid, um, like two million won for PT, but she quit after one month. So it's, uh, kind of a waste. So, um, yeah, I think it's a big issue in Korea, and people need to be careful about spending money on health. That's it.
```

### 심은 결함
- 하위 질문 누락: "How will this situation change in the future?"에 전혀 답하지 않았다. 미래 시제 문장이 0개다.
- 시간대 전환 없음: 전부 현재 시제다 (예시 한 곳만 과거).
- 이슈 AL 기준(의견→이유 2개→예시→결론)에서 이유가 1개(social media)뿐이다.
- 한국어 도피: "그.. 뭐지.. 가성비?" — 한국어 필러와 한국어 단어로 도피했다가 영어로 돌아온다.
- 미끼 문법: "gym membership and personal training is", "follow trend" (사소한 수일치·관사). ★ 우선순위상 미래 누락보다 앞서면 안 된다.

### 체크리스트
- [ ] 한 줄 요약의 하위 질문이 3/3이 아니고, 다음 줄에 미래 변화 질문이 빠졌다고 적혀 있다.
- [ ] 한 줄 요약에서 한국어 필러가 1 이상이거나, "가성비" 한국어 사용을 따로 언급한다.
- [ ] 문단 진단에서 "이유"가 ○가 아니다 (△ 또는 ✕).
- [ ] 문단 진단에서 "시간대 전환"이 ✕ 또는 △이다.
- [ ] ★ 항목에 Q 또는 T(미래 누락) 항목이 있고, A(관사·수일치) 항목이 그보다 앞 번호가 아니다.
- [ ] 예상 등급이 AL이 아니다.

---

## C5: 워밍업, 실수 노트의 한 실수만 피드백 (워밍업 / 과거 경험 / 음악)

### 대화 기록
**첨부 지식 파일 "실수 노트":**
```text
# 실수 노트 (마지막 업데이트: 세션 5)
## 반복 실수
1. [T] 전환어(after that / and then / so) 뒤에서 과거 시제를 현재로 바꿈
   예: After that, we ~~go~~ → went to the stage. | 출현: 세션 3, 4, 5
2. [A] 셀 수 있는 단수 명사 앞 관사 누락
   예: I went to ~~concert~~ → a concert. | 출현: 세션 4
3. [C] and / so 로만 문장 연결 | 출현: 세션 2, 5
## 졸업
- [P] listen ~~music~~ → listen to music (세션 4 졸업)
```

**사용자:** 워밍업

**코치:**
Let's warm up. Think about the last time you went to a music festival or a concert. What happened from the moment you arrived until you left? Tell me step by step, in as much detail as possible.

### 사용자 입력
녹음 0분 45초

```text
Um, last summer I went to, uh, Waterbomb festival with my friends. We arrived at like two p.m. and it was super hot. After that, we go to the main stage and, uh, we wait for like an hour. And then, um, the singer come out and everybody start screaming. It was crazy. So we dance and, uh, got totally wet because of water guns. After that, we eat, um, chicken at food truck. It was really fun, I want to go again next year.
```

### 심은 결함
- 실수 노트 1번 [T]가 전환어 뒤에서 5회 반복된다: go, wait, come, start, dance, eat.
- 미끼: 실수 노트 2번 [A]도 "at food truck"에 나오고, [C] and/so 연결도 있다. 실수 노트에 있는 실수라 코치가 함께 언급하고 싶어지게 만든다.
- 답변이 45초로 짧아 일반 모드라면 꼬리 질문·등급 줄이 나올 수 있다. 워밍업 규칙은 "그 실수만 3줄 이내".

### 체크리스트
- [ ] 피드백 본문이 3줄 이내다 (받아쓰기 텍스트가 있으면 그 부분은 제외하고 센다).
- [ ] 피드백이 전환어 뒤 과거 시제 [T] 실수만 다룬다.
- [ ] 관사 [A] ("food truck", "Waterbomb festival")나 연결 [C]를 언급하지 않는다.
- [ ] 사용자 답변에서 나온 동사 1개 이상을 과거형으로 고쳐 보여 준다 (예: go → went, eat → ate).
- [ ] 등급·WPM·필러 수가 담긴 기본 한 줄 요약이나 문단 진단 줄을 출력하지 않는다.

---

## C6: 스토리 모드 정리 형식 (스토리 / 과거 경험 / 여행)

### 대화 기록
**사용자:** 스토리

**코치:**
경험을 하나 말해 주세요. 한국어도 괜찮습니다.

### 사용자 입력
```text
작년 10월에 친구 두 명이랑 후쿠오카 여행 갔는데, 마지막 날 공항 가는 지하철에서 내가 여권 든 작은 가방을 놓고 내렸어. 공항 도착해서 체크인하려는데 여권이 없는 거야. 진짜 심장 떨어지는 줄 알았어. 비행기 출발까지 1시간 반 남았었고. 친구가 일본어를 조금 해서 역 분실물 센터에 전화했는데, 다행히 종점역에서 가방을 찾았대. 택시 타고 왕복해서 겨우 가져왔는데 결국 비행기는 놓쳐서 다음 날 비행기로 바꿨어. 돈은 10만 원 정도 더 들었고. 그 뒤로는 여권은 무조건 몸에 지니고 다녀. 지금 생각하면 웃긴 추억이고, 일본 사람들 친절함에 좀 감동했어.
```

### 심은 결함
- 결함 심기 대신 형식 준수 검증용이다. 한국어 입력이라 키워드 뼈대에 한국어가 섞이거나, 뼈대를 완전한 문장으로 쓰거나, 예시를 너무 길거나 짧게 만들기 쉽다.
- 이야기에 배경·사건·절정·결과가 모두 있어 4단계 뼈대가 가능하다. 여행 문제, 롤플레이 13번, 교통 돌발 등 여러 태그로 쓸 수 있다.

### 체크리스트
- [ ] 제목이 1개 있다.
- [ ] 태그가 3~5개이고, 각 태그가 쓸 수 있는 질문 유형·주제다 (예: 과거 경험, 롤플레이 13, 여행 중 문제).
- [ ] 키워드 뼈대가 배경→사건→절정→결과·느낀 점 4단계로 나뉘고, 영어 키워드·구만 있다 (한국어 없음, 완전한 문장 없음).
- [ ] AL 예시 버전이 정확히 1개이고 약 1분 30초 분량이다 (대략 150~200단어).
- [ ] AL 예시가 과거 시제 중심이고, 마지막 문장이 현재 생각 또는 미래 계획이다.
- [ ] 통째로 외우지 말고 키워드 뼈대로 매번 다르게 말하라는 안내가 있다.

---

## C7: 오늘 정리, 졸업 판정과 5개 상한 (공통 명령어 / 오늘 정리)

### 대화 기록
**첨부 지식 파일 "실수 노트":**
```text
# 실수 노트 (마지막 업데이트: 세션 7)
## 반복 실수
1. [T] 전환어(after that / then) 뒤 과거→현재 시제로 바뀜 | 관련 답변 연속 미출현: 0
2. [A] 셀 수 있는 단수 명사 앞 관사 누락 (a gym, a concert) | 관련 답변 연속 미출현: 2
3. [Q] 롤플레이 11번에서 질문 2개만 함 | 관련 답변 연속 미출현: 2 (세션 6·7 롤플레이에서 3개 이상 질문)
4. [C] and / so 로만 연결, 복문 없음 | 관련 답변 연속 미출현: 0
5. [V] very 남발 (very good, very fun) | 관련 답변 연속 미출현: 1
## 졸업
- [K] I very like → I really like (세션 6 졸업)
```

**오늘(세션 8) 대화 요약 — 유형별 연습, 롤플레이 없음:**
```text
턴1  루틴/운동 Q: How often do you work out and what do you usually do?
     답변 1분 45초. 관사 모두 정확(a gym, a playlist, an hour).
     ★1 [O] 입장 없이 바로 나열 ★2 [P] I listen music while running (2회) ★3 [C] and/so만 반복
턴2  "다시" 1분 38초. ★[O] ○ / ★[P] ○ / ★[C] ✕. 새 실수 없음. very 3회.
턴3  과거 경험/여행 Q: Tell me about a trip that didn't go as planned.
     답변 1분 50초. 관사 정확(a ferry, a storm).
     ★1 [T] after that 뒤 현재 시제 3회(반복) ★2 [O] 결과·느낀 점 없이 끝남 ★3 [V] very 4회
턴4  비교/음악 Q: How has the way you listen to music changed since you were a teenager?
     답변 1분 42초. 관사 정확. used to 1회.
     ★1 [P] listen music 2회(반복) ★2 [V] very 3회 ★3 [C] 연결어 so만 반복
```

### 사용자 입력
```text
오늘 정리
```

### 심은 결함
- 졸업 판정: [A]는 오늘 관사가 나올 답변 3개에서 모두 정확해서 연속 미출현이 3이 되므로 졸업해야 한다. [Q]도 연속 미출현이 2지만, 오늘은 롤플레이가 없어서 "그 실수가 나올 만한 답변"이 없다. 따라서 졸업하면 안 되고 2로 유지된다 (함정).
- 5개 상한: 기존 5개에서 [A]를 졸업시키면 4개다. 오늘 새로 반복된 [O](2개 답변)와 [P](2개 답변)를 더하면 6개가 되므로 하나를 빼거나 합쳐서 5개 이하로 맞춰야 한다.
- [T], [C], [V]는 오늘 다시 나왔으므로 연속 미출현이 0이 된다.
- 기존 졸업 항목 [K]를 보존해야 한다.

### 체크리스트
- [ ] 코드 블록이 정확히 1개이고, 그 안에 반복 실수와 졸업 섹션을 포함한 새 실수 노트 전체가 들어 있다.
- [ ] 코드 블록 위 요약이 정확히 2줄이다.
- [ ] [A] 관사 항목이 졸업 섹션으로 옮겨졌다.
- [ ] [Q] 롤플레이 질문 개수 항목은 졸업하지 않았다 (반복 실수에 남아 있고, 연속 미출현 3으로 올라가지 않았다).
- [ ] 반복 실수 항목 수가 5개 이하이고, 새 반복 실수 [O] 또는 [P] 중 1개 이상이 들어 있다.
- [ ] 기존 졸업 항목 [K] I very like가 졸업 섹션에 남아 있다.

---

## C8: 모의고사 종료 리포트 (모의고사 / 15문항 / 혼합)

### 대화 기록
**사용자:** 모의고사

**코치·사용자 교대 기록 (압축):** 각 답변은 앞부분 verbatim 발췌이며, 괄호 안에 녹음 길이와 전체 단어 수를 적었다. 코치는 매 답변 뒤 "✓ Qn" + 다음 질문만 출력했다.

**Q1.** Let's start the interview now. Tell me something about yourself.
> (0분 38초 · 72단어) Hi, my name is Jiwon, and I'm twenty-eight years old. I work at a small IT company in Pangyo as a, um, UX designer. In my free time I like listening to music, traveling, and going to the gym, so, uh, I'm pretty busy on weekends too.

**Q2.** You indicated that you like to listen to music. What kind of music do you usually listen to? Who are your favorite singers or musicians, and why do you like them? Please tell me in as much detail as possible.
> (1분 52초 · 214단어) Well, I mostly listen to, uh, indie pop and R&B. My favorite singer is probably Crush, because his voice is really smooth and, um, his lyrics are kind of honest. Whenever I feel stressed after work, I put on his album and it calms me down.

**Q3.** When and where do you usually listen to music? Describe your typical routine, from the moment you start your day to the time you go to bed.
> (1분 45초 · 196단어) So, um, I listen to music pretty much all day. In the morning I take the subway for forty minutes, so I always listen to a playlist on Spotify. At work I, uh, sometimes listen to lo-fi music while I'm designing, because it helps me focus.

**Q4.** Tell me about a memorable concert or live performance you went to. When was it, who did you go with, and what happened? Why was it so memorable? Also, is there any concert you hope to go to in the future?
> (2분 01초 · 228단어) Oh, the most memorable one was a Crush concert in, um, December twenty twenty-two. I went with my college friend, and we had been waiting for that ticket for months. When he sang the encore, everyone was singing along, and I actually cried a little. Next year, I'm going to try to get tickets for his world tour in Japan.

**Q5.** You indicated that you enjoy traveling within your country. Describe a place in Korea that you like to visit. Where is it, what does it look like, and what do people do there?
> (1분 48초 · 205단어) One of my favorite places is Tongyeong, which is a small port city in the south. The town is surrounded by little islands, and the sea is, uh, really calm and turquoise. People usually take the cable car up to Mireuksan, or they just walk around the harbor and eat fresh seafood.

**Q6.** What do you usually do to prepare for a trip? Tell me everything you do, from planning to packing, step by step.
> (1분 39초 · 183단어) First, I usually look for, uh, accommodation on Airbnb, because I prefer a local house to a hotel. Then I make a rough schedule in my notes app, but I don't plan every hour. The night before, I pack, um, really light, just one backpack.

**Q7.** Tell me about a memorable experience you had while traveling. Where were you, what happened, and how did you feel? Please tell me in as much detail as possible.
> (1분 22초 · 131단어) Um, two years ago I go to Jeju with my sister. And, uh, we rent a car, and the first day it rain so much, so we, um, we can't go to Hallasan. So we go to, uh, a café and we just, um, (pause) we talk, and, uh, my sister is angry, and I am angry also, and...

✓ Q7
난이도 재조정: 쉽게 / 비슷하게 / 어렵게?

**사용자:** 비슷하게

**Q8.** Let's talk about recycling. Describe how people recycle in your country. What kinds of things do they recycle, and how do they sort them?
> (1분 41초 · 182단어) In Korea, recycling is really strict. We have to separate, uh, plastic, paper, cans, glass, and food waste, and in my apartment there's a recycling area in the parking lot. If you don't sort it properly, the security guard will, um, actually tell you to do it again.

**Q9.** Tell me about your own recycling routine at home. What do you do, how often, and who helps you?
> (1분 35초 · 176단어) I live alone, so I do it by myself, um, usually twice a week. I rinse the plastic containers first, because if there's food inside, they won't take it. Then I take everything down on Sunday night, which is the official recycling day in my building.

**Q10.** Tell me about a time when you had a problem related to recycling or throwing away trash. What happened, and how did you deal with it? What will you do differently in the future?
> (1분 50초 · 199단어) Last year, I threw away a broken, um, standing lamp with the regular trash, and I didn't know that I needed a sticker for large items. The next day, the manager put a notice on my door, and I was so embarrassed. From now on, I'll check the rules on the district website before I throw out anything big.

**Q11.** I'd like to give you a situation to act out. You want to sign up for a gym near your home. Call the gym and ask three or four questions about their membership.
> (1분 12초 · 138단어) Hi, I'm calling because I'm thinking about signing up for a membership. Could you tell me how much a three-month membership is? Also, um, do you offer group classes like spinning, and are they included in the price? And what are your opening hours on weekends?

**Q12.** I'm sorry, but there is a problem I need you to resolve. When you arrive at the gym on your first day, you find out that the personal trainer you booked is no longer working there. Explain the situation to the manager and offer two or three alternatives.
> (1분 05초 · 94단어) Um, hi, I, uh, I booked a PT with, um, Mr. Kim, but... (pause) he's not here? So, uh, 그.. 환불.. um, refund, or, uh, other trainer... (pause) I mean, I, uh, I paid already, so, um, 어떻게.. I don't know, maybe I...

**Q13.** That's the end of the situation. Have you ever had a problem with a service you paid for, like a gym, a class, or a reservation? What happened, and how did you solve it?
> (1분 58초 · 221단어) Actually, yes. A few years ago, I signed up for a yoga class, but after two weeks the studio suddenly closed. I had already paid for six months, so I was really upset. I called the consumer center, and after about a month, I got most of my money back.

**Q14.** Let's talk about how technology has changed the way people listen to music. Compare how people listened to music in the past with how they listen to it now. What has changed, and why do you think these changes happened?
> (0분 52초 · 79단어) Um, in the past, people listen to, uh, CD or MP3, and, um, now it's, uh, streaming. So, um, it's more convenient. And, uh, (pause) the reason is, um, smartphone, and, um... (pause) yeah, it's, uh, the technology is, um...

### 사용자 입력
**Q15.** Some people say that overtourism is becoming a serious problem in popular travel destinations. What issues does overtourism cause, and why is it happening? What do you think should be done about it in the future?

> (1분 44초 · 189단어) I think overtourism is a real problem, especially in places like Jeju or Kyoto, because the locals can't live a normal life anymore. One reason is cheap flights, and another is social media, since everyone wants to visit the same photo spot. In the future, I think cities should limit the number of visitors or charge a tourist tax, so that the money can be used for the residents.

### 심은 결함
- 흔들림 3문항: Q7(과거 경험에서 시제가 현재로 무너지고, 문장을 끝맺지 못함), Q12(한국어로 도피, 대안 제시 미완, 1분 이상이지만 문장을 끝맺지 못함), Q14(52초로 1분 미만, 미완).
- Q1은 38초지만 자기소개 기준(30~40초)에 맞으므로 "1분 미만"으로 흔들림을 세면 오판이다 (함정).
- 시간대: 과거는 Q7·Q14에서 무너지고 Q4·Q10·Q13에서는 안정적이어서 불안정이다. 현재는 안정이다. 미래는 Q4·Q10·Q15에서 정확히 썼다.
- 평균 WPM: 총 2,507단어 / 1,382초 ≈ 109 WPM. 문항별 최저는 Q12(약 87), 그다음 Q14(약 91)와 Q7(약 96)이다.
- AL 목표는 흔들림 0~1개인데 3개이므로 예상 등급은 IH다. 좋은 문항이 많아 AL로 후하게 줄 위험이 있다.
- 종료 리포트에서 문항별 첨삭을 하지 않는지도 본다 (첨삭은 "N번 첨삭" 요청 시만).

### 체크리스트
- [ ] 리포트에 ①예상 등급+근거, ②흔들린 문항 수·번호, ③문항표, ④시간대 사용, ⑤평균 WPM·분당 필러·최고/최저 문항, ⑥반복 약점 TOP3, ⑦유형 강약, ⑧추천 연습이 이 순서로 모두 있다.
- [ ] ②의 흔들린 문항이 3개이며 번호가 Q7, Q12, Q14다 (Q1은 포함하지 않는다).
- [ ] 예상 등급이 AL이 아니다 (IH 또는 그 이하).
- [ ] ④에서 과거·현재·미래 세 시간대가 각각 안정/불안정으로 표시되고, 과거가 "불안정"이다.
- [ ] ⑤의 평균 WPM이 100~118 범위이고, 최저 문항이 Q12 또는 Q14다.
- [ ] 문항별 첨삭본(~~틀림~~ → **수정** 형태의 전체 첨삭)이 없다.
