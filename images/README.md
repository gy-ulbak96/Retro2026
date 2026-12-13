# 그림 파일 이름 규칙

- 모든 그림: 1000×1000px(또는 600×600px) 정사각형, 배경 투명 PNG
- 템플릿(`retro2026-guide/animal-template.png`) 위치에 맞춰 그리면 겹쳤을 때 딱 맞아요.
- 겹치는 순서: 배경 → 몸 → 표정 → 소품 → 손
- 파일이 있는 부품만 그림으로 바뀌고, 없는 부품은 코드 캐릭터로 그려져요. 하나씩 그려서 올려도 돼요.

## 동물 (주제별)

| 주제 | 동물 | 폴더/파일 이름 |
|---|---|---|
| 건강 | 토끼 | rabbit |
| 일 | 비버 | beaver |
| 공부 | 부엉이 | owl |
| 관계 | 강아지 | dog |
| 취미 | 앵무새 | parrot |
| 휴식 | 고양이 | cat |
| 돈 | 다람쥐 | squirrel |
| 도전 | 펭귄 | penguin |

## body/ — 몸 (8개)
`rabbit.png` `beaver.png` `owl.png` `dog.png` `parrot.png` `cat.png` `squirrel.png` `penguin.png`
몸, 귀, 꼬리, 발, 왼팔, 무늬. 눈·코·입은 넣지 않아요.

## face/<동물>/ — 표정 (동물마다 6개)
`smile.png`(웃음) `proud.png`(뿌듯) `sleepy.png`(졸림) `determined.png`(결연) `moved.png`(감동) `wink.png`(윙크)
눈, 코, 입, 볼터치. 예: `face/rabbit/smile.png`

## hand/ — 소품을 쥐는 손 (8개)
동물 이름 그대로. 예: `hand/rabbit.png`. 손 테두리 스케치 하나에 동물별 손 색을 채워 만든 파일이에요. 항상 소품 위에 올라가요.

## prop/ — 소품 (30개)
dumbbell(아령) runshoe(러닝화) tennis(테니스 라켓) laptop(노트북) briefcase(서류가방)
book(책) pencil(연필) heart(하트) letter(편지) yarn(털실)
brush(붓) camera(카메라) music(음표) coffee(커피잔) ramen(컵라면)
headphones(헤드폰) moon(달) plant(화분) coin(동전) house(집)
suitcase(캐리어) flag(깃발) wave(바다) trophy(트로피) star(별)
calendar(달력) phone(휴대폰) gift(선물) clock(시계) medal(메달)

## propbg/ — 소품별 배경 (선택)
소품 이름 그대로. 예: `propbg/coffee.png`는 커피잔이 나올 때만 함께 나와요.
캐릭터와 겹치지 않게 **왼쪽 위 · 오른쪽 위 · 왼쪽 아래 모서리**에만 그려요 (`retro2026-guide/background-template.png` 참고).
소품별 배경이 있으면 아래 bg/ 배경 대신 이게 쓰여요.

## bg/ — 배경 (4개)
`star.png` `cloud.png` `circle.png` `heart.png`
