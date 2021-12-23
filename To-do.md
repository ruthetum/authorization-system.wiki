- MSA 기본 공부

- 아키텍처 설계
    - [ ] 설계도(draw.io) 작성 후 wiki에 정리

- DB 설계
    - [ ] 사용자 DB 설계
    - [ ] 설계도 작성 후 wiki에 정리
        - 엔티티 및 테이블 설계
    - [ ] 시간되는 경우, DB 비교하기

- API
    - [ ] API 리스트업
    - Auth
        - [ ] 회원가입 API
            - id validation (duplicate -> unique)
            - smtp (이메일 인증)
            - password encoding
            - DB 저장

        - [ ] 로그인 API
            - DB 조회
            - JWT
            - 캐시에 토큰 저장

        - [ ] 비밀번호 찾기 API
            - 저장된 이메일로 초기화된 임시 비밀번호 발송
        - [ ] 토큰 재발급 관리 고민

    - Member API
        - [ ] 사용자 정보 조회, 수정, 삭제 API
        
    - Admin API
        - [ ] 전체 사용자 조회, 생성, 수정, 삭제 API
        - [ ] 괸리자에게 필요한 기능 추가 고민
        - 사용자 로그를 기록하거나 유저의 role 종류가 다양할 경우 구분

- [ ] 가입•로그인 페이지 
    - 템플릿은 thymeleaf, 요청은 jquery+ajax

- [ ] 관리자 페이지(유저 관리 페이지)
    - 템플릿은 thymeleaf, 요청은 jquery+ajax