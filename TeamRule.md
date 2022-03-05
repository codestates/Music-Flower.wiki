# 🎵 Musicker 라면?
* 지성인으로서 행동한다
* 경어를 사용한다.
* 부정적인 언어를 사용하지 않는다 
* 긍정적인 마인드

# 📀 휴식 규칙

* 48시간 내에 사다리 타기를 통해 의견충돌을 해결한다

* 스트레칭 수시로 해준다 

* 전반적인 컨디션 조절에 신경쓴다

# 📀 커밋 메시지 규칙

커밋 메시지는 제목과 본문으로 나누어 집니다. 한 줄만 작성해도 설명이 충분하다면 제목만으로도 괜찮습니다. 하지만 어떤 변경 사항이 있는지 맥락과 설명이 필요하다면 본문을 작성할 수 있습니다. 다음은 제목과 본문을 작성하는 규칙입니다.

1. 제목과 본문을 한 줄 띄워 분리해 주세요.
1. 제목은 영문 기준 50자 이내로 적어주세요.
1. 제목 첫글자를 대문자로 적어주세요.
1. 제목 끝에 . 는 금지합니다.
1. 제목은 명령어로 작성합니다.
1. 본문은 50자마다 줄을 바꿔주세요.
1. 본문은 어떻게 변경했는지 보다 무엇을 변경했는지, 왜 변경했는지 에 맞추어 작성하세요.

### 💿 커밋 규칙 예시
```
Add: [Client] #2 landing page

!BREAKING CHANGE: [Server]  #5 change API arguments
```

# 📀 태그 규칙

태그이름|설명
|--|--|
Feat|새로운 기능을 추가할 경우
Fix|버그를 고친 경우
Design|CSS 등 사용자 UI 디자인 변경
!BREAKING CHANGE|커다란 API 변경의 경우
!HOTFIX|급하게 치명적인 버그를 고치는 경우
Refactor|코드 리팩토링
Comment|필요한 주석 추가 및 변경
Docs|문서를 수정한 경우
Chore|빌드 테스트 업데이트, 패키지 매니저를 설정하는 경우
Rename|파일 혹은 폴더명을 수정하거나 옮기는 작업만 하는 경우
Remove|파일 혹은 폴더를 삭제하는 작업만 수행한 경우
DevSave| commit 시 중간저장 할 경우 

# 📀 Lint 규칙 
* semistandard 를 따릅니다. 
<br>
주요 규칙
<br>

* 변수이름(Camel-case) 사용
* DB  & 생성자 이름(PascalCase & Camel-case) 병용 
* 파일 소문자 & Camel-case & PascalCase 사용
* space는 두 칸, 탭 사용 x
* 오직 single quote만 사용, 템플릿 리터럴은 표현식 사용할때만 사용하세요.
* var 는 사용하지 않습니다.
* 키워드 다음엔 스페이스 하나를 띄워주세요.
* 더 많은 정보는 https://standardjs.com/rules.html 를 참고하세요.
* * 위 링크의 룰에서 오직 한 가지만 예외입니다. 세미 콜론 사용을 허용합니다.
---
# 📀 브랜치 이름 형식
종류|사용패턴|특징|
|--|--|--|
main |	main	|프로덕션 스냅샷 가장 최신의 배포된 버전|
dev|dev|릴리즈 계획에 따라서 Github에서 기본 브랜치로 지정
feature	|feature/이슈번호-이름  feature/1-branch-name	|dev에 병합
hotfix	|	hotfix/이슈번호 hotfix/#911		|메인에 병합 |

---
# 📀 회의
 시간 |	내용|
|--|--|
09:00|오늘 일정 및 이슈 공유|
12:00-13:00| 점심시간
13:00|	중간 회의|
17:00	|코드 리뷰|
18:00| 자율
|중간 회의는 디스코드로 필요여부 확인 후 진행||
매주 월, 목요일 |저녁회의는 화, 금 KPT제출을 위한 회의|
매주 화, 금요일 |저녁은 개인 Dev-log 작성|
매주 수요일 |저녁은 개인 Error Handling Card 작성|

---
# 📀 PR 규칙

[Client] / #89 / edit: readme <br>
[Server] / #89 / edit: readme

----
# 📀 버전 setting

## 💿Front-end
![im hot](https://img.shields.io/badge/nodejs-v16.13.0-red) 
<br>
<img src="https://img.shields.io/badge/npm- 8.1.0-blue" alt="u cool"> 
<br>
<img src="https://img.shields.io/badge/prettier-9.3.0-yellow" alt="u cool">


## 💿Back-end
![im hot](https://img.shields.io/badge/nodejs-v16.13.0-red) 
<br>
<img src="https://img.shields.io/badge/npm- 8.1.0-blue" alt="u cool"> 
<br>
<img src="https://img.shields.io/badge/prettier-9.3.0-yellow" alt="u cool">

