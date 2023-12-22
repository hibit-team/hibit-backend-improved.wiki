> 23.12.22 기준 [ERD](https://www.erdcloud.com/d/JEmiFY9RjSiK7AbCX) 입니다. **기존 [hibit-backend](https://github.com/hibit-team/hibit-backend)에 설계된 ERD를 개선하기 위해 재설계했습니다.**

ERD를 재설계한 이유는 아래와 같습니다.
- MVP에 필요없는 테이블이 존재함. (매칭 게시글 히스토리, 관리자)
- 엔티티에 중복되는 데이터가 존재함(상품, 주문 엔티티에서 같은 데이터가 존재하고 있음)
- 값 타입 컬렉션을 지나치게 사용함 -> 컬렉션 대신 엔티티로 생성(추가한 엔티티: 게시글사진, 프로필사진)

![히빗 ERD_2023_12_22](https://github.com/devFancy/hibit-backend-improved/assets/83820185/adc2d769-1e05-46eb-909a-a856562f4e22)

