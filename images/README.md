# 그림 파일 이름 규칙

- 모든 그림: 1000×1000px(또는 600×600px) 정사각형, 배경 투명 PNG
- 템플릿(`retro2026-guide/animal-template.png`) 위치에 맞춰 그리면 겹쳤을 때 딱 맞아요.
- 겹치는 순서: 기본 배경(bg) → 몸 → 표정 → 소품별 배경(propbg) → 소품 → 손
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

## prop/ — 소품 (36개)
dumbbell(아령) runshoe(러닝화) tennis(테니스) medal(메달·트로피) laptop(노트북) briefcase(사원증·서류가방)
calendar(할 일 목록) book(책) pencil(공부·시험) heart(하트) letter(편지) gift(선물)
yarn(털실) brush(붓·물감) camera(카메라·사진) music(음악) coffee(커피) moon(달·밤)
ramen(컵라면·주먹밥) headphones(헤드폰) plant(식물) coin(돈·주식·부동산) house(집) suitcase(캐리어·비행기)
phone(휴대폰) flag(깃발) star(별) movie(영화) game(게임) pet(반려동물)
car(자동차) wedding(결혼·반지) salad(샐러드) beer(맥주·모임) umbrella(우산) baby(아기)

번호, 주제, 연결 단어는 `retro2026-guide/소품-목록.md`에 정리돼 있어요.

## propbg/ — 소품별 배경 (선택)
소품 이름 그대로. 예: `propbg/coffee.png`는 커피잔이 나올 때만 함께 나와요.
몸과 표정 **위**, 손 **아래**에 그려져요. 얼굴을 가리지 않게 눈·입 근처는 비워 주세요.
소품별 배경이 있으면 아래 bg/ 기본 배경은 쓰이지 않아요.

## bg/ — 배경 (4개)
`star.png` `cloud.png` `circle.png` `heart.png`
