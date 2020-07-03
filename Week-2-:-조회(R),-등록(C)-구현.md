스터디 2주차 (20.05.29)

## 오늘의 목표

1. 기능 개발
   - 게시글 전체 조회/단건 조회 
      - +a 전체 조회 페이징 처리
   - 게시글 등록
2. 개발한 기능과 주요 코드 Github wiki에 정리하기


## 스터디 내용 정리

### 1. 기능 개발

[PR #1](https://github.com/im-yeobi/spring-bulletinboard/pull/1)
- User 엔티티, 레포지토리 생성
- User 서비스 구현
   - 사용자 등록
   - 사용자 전체 조회 (페이징) => Admin 관리
   - 사용자 단건 조회
   - 사용자 수정

<div align="center">
<img width="713" alt="image" src="https://user-images.githubusercontent.com/47711143/83241971-9bf7c100-a1d6-11ea-805e-e2a3df7f997a.png" width="600px">
<br />
<span>< User Service ></span>
</div>
<br />

<div align="center">
<img width="406" alt="image" src="https://user-images.githubusercontent.com/47711143/83241992-a31ecf00-a1d6-11ea-8acf-71dd30da4084.png" width="800px">
<br />
<span>< User Helper ></span>
</div>

JPA CRUD는 Helper 클래스에 정의한다. UserService의 경우 여러 Service 객체에서 사용하다보면 의존 관계가 복잡해질 수 있다. Repository만 바라보는 Helper를 두고, 다른 서비스에서 User에 대한 CRUD가 필요한 경우 Helper에 의존하도록 한다.