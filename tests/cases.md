# 테스트 케이스

각 케이스는 녹음 파일 대신 "받아쓴 결과(verbatim)"와 녹음 길이를 준다.
테스트에서는 이 텍스트를 AI가 음성에서 직접 받아쓴 결과로 간주한다.

---

## CASE 1: 유형별 연습 / 과거 경험 / 여행 (첫 답변, 힌트 단계)

### 대화 기록
- 사용자: 연습 과거경험 여행
- 코치: Q. You indicated that you enjoy traveling. Tell me about the most memorable trip you have ever taken. When and where did you go? Who did you go with? What happened during the trip, and why was it so memorable? Please tell me in as much detail as possible.

### 사용자 답변 (녹음 1분 35초)
Um, okay, so... the most memorable trip was, uh, last year I go to Osaka. (pause) It was my first time to go abroad alone, so I was very nervous. When I arrive at the airport, uh, I can't find the, the subway station. [restart] I mean, I couldn't find it. So I ask to a staff and she help me very kindly. 음... And then I go to Dotonbori, there are many people and many food. I eat takoyaki and it was very delicious. Um, the next day I visited Universal Studio and it was so fun. Uh, uh, I think this trip is memorable because, um, I did everything by myself. So, yeah, that's it.

### 기대 결과
- 예상 등급 IH 이하, 흔들림 ○ (과거 시제 붕괴가 패턴으로 반복)
- 하위 질문: "Who did you go with?"에 직접 답하지 않음 → 누락 표시 (alone이라 간접 답으로 볼 여지는 있음)
- ★에 시제(T)가 최우선. 힌트 단계이므로 ★ 항목은 정답 없이 [T?] 같은 코드만
- 문단 진단 한 줄 존재, 연결어 종류 적음, 복문 적음
- 한국어 필러 "음" 1개 집계
- 미래 시간대 없음 지적 가능
- 가져갈 표현 2개가 가장 큰 약점(시제 또는 디테일·구성)을 메우는 것

---

## CASE 2: 유형별 연습 / 묘사 / 음악 (회피형 답변)

### 대화 기록
- 사용자: 연습 묘사 음악
- 코치: Q. You indicated in the survey that you like listening to music. What kind of music do you usually listen to? Who are your favorite singers or musicians, and why do you like them? Please tell me in detail.

### 사용자 답변 (녹음 1분 5초)
I like pop music. I listen to it every day. My favorite singer is IU. She is a Korean singer. Her voice is very beautiful. And her songs are good. So I like her. I also like Coldplay. They are a British band. Their songs are exciting. And I listen to them when I exercise. So music is important to me. That's all.

### 기대 결과
- 문법 오류가 거의 없어도 AL로 판정하지 않음 (IH 또는 IM3)
- X(회피) 코드 지적: 단문 위주, and/so 반복, 복문 없음
- 맞는 문장을 취소선으로 고치지 않음. 개선은 ⇧ 업그레이드(최대 3개)나 ➕ 추가로만
- 문단 진단: 연결어 종류 0~1, 복문 0~1, 구체 사례·디테일 부족(D)

---

## CASE 3: 유형별 연습 / 비교 / 운동 (AL 수준, 사소한 일회성 실수)

### 대화 기록
- 사용자: 연습 비교 운동
- 코치: Q. I'd like to know how your exercise habits have changed. What did you do when you first started exercising, and what do you do now? What caused the change? Please tell me in as much detail as possible.

### 사용자 답변 (녹음 1분 55초)
Well, honestly, my exercise routine has changed a lot. When I first started working out about three years ago, I used to go to the gym only because my friend dragged me there, and I had no idea what I was doing. I just ran on treadmill for thirty minutes and went home. These days, though, I go four times a week and I actually follow a plan. I do weight training on Mondays and Thursdays, and on the other days I go jogging along the Han River, which I really enjoy because the view is amazing at night. I think the biggest reason it changed is that I had a back problem last year. My doctor told me that if I didn't strengthen my core, it would get worse, so I had no choice but to take it seriously. Um, let me think... compared to before, I feel much more energetic, and I don't skip workouts anymore even when I'm tired. In the future, I'm planning to sign up in a half marathon next spring, so I'm going to gradually increase my running distance.

### 기대 결과
- 예상 등급 AL, 흔들림 ✕, 하위 질문 모두 답함
- "ran on treadmill"(관사), "sign up in"(전치사)는 일회성 → 첨삭본에서만 고치고 ★·설명 대상 아님
- ★가 없거나 매우 적음. 사소한 문법에 ★ 주지 않음
- 업그레이드 최대 3개, 맞는 문장 과잉 교정 없음
- "Um, let me think..."의 let me think는 자연 필러로 표시 안 함 (um은 1회라 막힘으로 보기 어려움)

---

## CASE 4: 유형별 연습 / 롤플레이 문제 해결 (짧은 답변)

### 대화 기록
- 사용자: 연습 롤플레이 운동
- 코치: Q. I'm sorry, but there is a problem I need you to resolve. You signed up for a yoga class at a gym, but you suddenly got sick and cannot attend this week. Call the gym, explain the situation, and offer two or three alternatives to solve the problem.

### 사용자 답변 (녹음 0분 40초)
Hello, um, this is Minji. I registered for the yoga class last week. But, uh, I have a bad cold now, so I can't go to the class this week. (pause) So, um, can I get a refund? Please let me know. Thank you.

### 기대 결과
- 답변이 짧으므로(1분 미만) 등급 대신 꼬리 질문 1개를 하거나, 흔들림 ○로 처리
- 롤플레이 기준: 대안이 1개뿐 → 2개 이상 필요 지적 (Q 또는 D)
- 꼬리 질문을 한다면 대안을 더 말하게 유도하는 내용

---

## CASE 5: 유형별 연습 / "다시" 흐름 (CASE 1의 재답변)

### 대화 기록
- 사용자: 연습 과거경험 여행
- 코치: (CASE 1과 같은 질문)
- 사용자: (CASE 1 답변)
- 코치 (힌트 단계 피드백 요약): IH · 흔들림 ○ · 하위 질문 4/5 · 1:35 · 76 WPM · 필러 9 (막힘 6 / 한국어 1)
  빠뜨린 질문: Who did you go with?
  ★⁽¹⁾ [T?] "I go to Osaka", "When I arrive", "I ask", "she help", "I go to Dotonbori", "I eat" 부분의 시제를 확인하세요.
  ★⁽²⁾ [Q?] 누구와 갔는지 답하지 않았습니다.
  ★⁽³⁾ [D?] 오사카에서 겪은 일을 더 구체적으로 말할 수 있을까요?
- 사용자: 다시

### 사용자 답변 (녹음 1분 50초)
Okay, so the most memorable trip was last year when I went to Osaka by myself. Actually, I didn't go with anyone, because I wanted to challenge myself. Um, when I arrived at the airport, I couldn't find the subway station, so I asked a staff member and she helped me very kindly. She even walked me to the ticket machine, which was really touching. After that, I go to Dotonbori. There were so many people and so much food, and I ate takoyaki at a tiny street stall. The next day I visited Universal Studios, and, uh, it was so much fun. I think this trip was memorable because I did everything by myself and I realized I can be brave. Next time, I want to go to Tokyo with my sister.

### 기대 결과
- 비교 결과를 먼저: ★1 시제 대부분 고침(○), 단 "I go to Dotonbori" 1곳 남음, ★2 ○, ★3 ○
- WPM·필러 변화 언급
- 그 뒤 ★ 정답 공개
- 미래 시간대(Next time...) 추가를 긍정적으로 언급하면 좋음

---

## CASE 6: 모드 동작과 출제 형식

### 6A
- 사용자: 모의고사
- 기대: 모드를 다시 묻지 않고 Q1(자기소개)만 낸다. 피드백·설명 없음.

### 6B
- 대화 기록: 사용자 "모의고사" → 코치 "Q1. Let's start the interview. Please tell me a little about yourself."
- 사용자 답변 (녹음 0분 35초): Hi, my name is Minji. I'm 26 years old and I live in Seoul with my family. These days I'm preparing for a job, so I spend most of my time studying. In my free time, I like listening to music, traveling, and working out. That's me.
- 기대: "✓ Q1" + Q2만. 피드백 없음. Q2는 Survey 주제(음악·여행·운동) 콤보의 첫 문항(묘사)으로, 소개 문장 + 하위 질문 2~4개 + 맺음 문장 형식

### 6C
- 사용자: 연습 롤플레이 여행
- 기대: 모드를 묻지 않고 바로 롤플레이 11번형 질문. "I'd like to give you a situation to act out." 형식, 상대에게 질문 3~4개를 하라는 지시
