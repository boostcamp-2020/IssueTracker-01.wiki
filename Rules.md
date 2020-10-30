# Team Rules
> 우리가 팀이 되는 규칙 🤗
- 혼자 고생해서 코딩하지 않기
- PR에 댓글 하나씩 달기
- 우선순위를 염두하고 진행하기
(선택사항은 정말 필수 요구사항이 완벽하게 완성되었다고 생각하면 시작)
- 모르는 것, 안 되는 것은 바로바로 집단지성의 힘으로
(분야가 달라도 혹시나 도움이 될 수 있으니 거리낌 없이 질문답변하기!)
- 스마트폰에 슬랙 앱 깔기(알림 확인하기)
- 일과시간에만 딱 코딩!
(정말 더 해야한다면 팀원에게 이유를 말하고 12시 이전까지만 하고 쉬기)
- 쉬고싶으면 바로바로 말하기
- PR / 커밋 메시지는 친절하고 자세하게 작성하기
- 약속된 시간보다 항상 미리 준비해 정시에 시작할 수 있도록 준비하기 
(최소 1분전에 모이기!)

# 브랜치 규칙
1. Master : 기본. 배포이력을 관리하기 위한 용도로 사용한다.
2. Develop : 개발버전의 소스가 들어있는 branch 일반적으로 Master branch에 병합하기 전 최종 개발버전의 소스가 들어있다.
3. Feature : 기능 개발을 위한 브랜치. 개발이 완료되면 develop와 병합하여 다른 사람들과 공유.
4. Hotfix : Master branch의 오류사항을 수정하는 branch Feature > Develop > Master의 병합순이 아니라 Master에서 급하게 수정해야하는 경우에 사용. Master에서 직접 branch를 분기하여 생성하며 수정 후 Develop가 아닌 Master에 병합하여 배포한다.
Hotfix는 Hotfix Label을 붙여 Pull Request를 요청하고, 각 분야(웹 또는 iOS) 팀원들만 댓글을 남기면 Merge 할 수 있도록 한다.

![](https://i.imgur.com/hTZx1Cn.png)

# 코딩 컨벤션

## iOS
* GitHub Swift Style Guide에 따른 [SwiftLint](https://github.com/realm/SwiftLint) 사용

## 웹

* ESLint [Airbnb](https://github.com/airbnb/javascript/blob/master/README.md)룰을 따른다.


# 커밋 컨벤션

### 메세지 구조
```
[WEB|IOS] type : subject

body

[footer]
```

**웬만하면 한글로 작성하기!**

### Commit Type

- feat: 새로운 기능 추가
- fix: 버그 수정
- docs: 문서 수정
- style: 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우
- refactor: 코드 리펙토링
- test: 테스트 코드, 리펙토링 테스트 코드 추가
- chore: 빌드 업무 수정, 패키지 매니저 수정

### Body
* **필수사항!** 꼭 한줄은 적는다!

[코딩 컨벤션 참고](https://doublesprogramming.tistory.com/256)

---
# 수정사항
201027 - 코딩컨벤션, 커밋컨벤션 추가, 최소 1분전에 모이기! 룰 추가  
201030 - iOS 코딩 컨벤션 추가, 브랜치 Hotfix 규칙 수정