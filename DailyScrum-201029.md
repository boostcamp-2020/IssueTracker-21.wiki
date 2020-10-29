## 어제 한 일

김민지: issue router, issue controllers 구현

류찬규: passport+jwt+oauth 인증 구현, Auth middleware 구현, user router, user controller 구현

윤석주: comment, milestone router, controllers 구현

이국신: label router + controller,  sequelize-cli를 활용한 seed data 생성 및 삭제 기능

## 결정 사항

- 데이터 필터링 방식 → 필터 걸 때마다 api 불러오고(백엔드에서 처리) & 필터링 된 정보 가져올 때는 총 개수도 가져오기 (페이지 수 계산을 위해서)

## 오늘 할 일

- [ ]  issue controller 수정 : 민지
    - label id, milstone id, assignee id 외의 이름, 색상 등의 정보도 가지고 오도록
- [ ]  데이터 필터링 api 구현 : 민지
- dao 리팩토링
    - [ ]  comment, user : 국신
    - [ ]  milestone, label : 찬규
    - [ ]  issue : 석주
    - [ ]  추가되는 부분 : 민지
- [ ]  createDate삭제 등 간단한 리팩토링 : 국신
- [ ]  open/close 한 사람 표시할 수 있도록 db 구조 변경 (issue에 column 하나 추가) : 국신
- [ ]  더미데이터 추가 : 국신
- [ ]  api 테스트 코드 작성 : 찬규
- [ ]  이미지 업로드 방식 결정 : 이따가 다같이 ~ ! 4시