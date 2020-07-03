스터디 1주차 (20.05.22)

## 오늘의 목표
1. 샘플 프로젝트 로컬에서 실행해보기
2. 샘플 프로젝트 MVC 구조 이해 및 정리하기
3. 요구사항 분석 후 ERD 설계하기

2, 3번은 자료 만들어서 금요일에 다른 스터디원에게 설명하기

## 스터디 내용 정리

<details>
<summary>1. 샘플 프로젝트 로컬에서 실행</summary>
<p>

[프로젝트 README](https://github.com/im-yeobi/spring-bulletinboard)에 정리

</p>
</details>

<details>
<summary>2. MVC 구조 이해 및 정리</summary>
<p>

### 1. Model 1

<img src="https://user-images.githubusercontent.com/47711143/86431555-0ea51080-bd30-11ea-8c2b-91c8a8b1e113.jpg" />
<br /><br />

- HTTP 요청 처리, 프레젠테이션 영역, 비즈니스 로직이 모두 한 곳에서 처리된다.
- 초기 개발이 쉬운 점으로 인해 규모가 작고 단순한 작업에 흔히 사용된다.
- 유지보수에 어려움이 있다.

### 2. Model 2
 
<img src="https://user-images.githubusercontent.com/47711143/86431863-dfdb6a00-bd30-11ea-97f5-8a1455b309ca.jpg" />
<br /><br />

- 컨트롤러(HTTP 요청 처리, 비즈니스 로직)와 뷰(프레젠테이션 영역)를 구분한다. 
- 모델 2 디자인은 MVC 패턴의 기반이 된다.
- 설계가 복잡하고 개발 난이도가 높다.

### 3. MVC

<img src="https://user-images.githubusercontent.com/47711143/86431975-2cbf4080-bd31-11ea-802c-5dbae441b3d6.jpg" />
<br /><br />

- **모델(Model)**
    - 컨트롤러의 요청에 따라 데이터베이스에 접근하여 데이터 조회, 생성, 수정 작업을 한다.
- **컨트롤러(Controller)**
    - 사용자의 요청을 받아 비즈니스 로직을 수행한다. 모델에게 적절한 데이터의 조회, 생성, 수정을 요청. 뷰에 해당 모델을 전달한다. 모델과 뷰의 중재 역할을 한다.
- **뷰(View)**
    - 모델의 데이터를 참조하여 사용자에게 보여줄 화면을 표현한다.

### 4. Layer 구분

<img src="https://user-images.githubusercontent.com/47711143/86432093-99d2d600-bd31-11ea-93cc-21daeca7a01b.png" />

- **Presentation Layer**
    - 사용자와 직접적인 상호작용을 하는 뷰를 담고있는 Layer
- **Controller**
    - request, response를 직접 핸들링하는 역할. 클라이언트의 요청을 받아서 Service Layer에게 적절하게 요청을 위임한다. 결과를 response에 담아 반환한다.
- **Service**
    - 실질적인 비즈니스 로직을 담고 있는 Layer
- **Repository**
    - Database 커넥션을 수행하고 영속성을 관리하는 Layer

</p>
</details>

<details>
<summary>3. ERD 설계</summary>
<p>

### 1. ERD 초안
<div align="center">
<img src="https://user-images.githubusercontent.com/47711143/83221724-86bc6b80-a1b1-11ea-86a8-a9ee5292daee.jpeg" width="500px" />
<br />
<span>< ERD 설계 초안 ></span>
</div>

### 2. Tech 스터디 모집 게시판
어떤 게시판을 만들지 생각해보다가 **스터디 모집 게시판**이라는 토픽을 정하였다. 평소 [오키](https://okky.kr)에 자주가다보니 여기에서 영감을 얻었다.

### 3. ERD 설계
<div align="center">
<img width="1000px" alt="image" src="https://user-images.githubusercontent.com/47711143/83221767-a9e71b00-a1b1-11ea-9d5d-c5e27fe5692e.png">
</div>

스터디 게시글은 분야에 따라 나뉜다. 대략적으로 정한 분야는 Server, Web, Android, iOS, DevOps, DB가 있다. 
<br />
한 명의 사용자가 여러 게시글을 올릴 수 있고, 여러 게시글에 댓글을 달 수도 있다. 1:N 관계가 형성된다. 또한, 사용자가 여러 분야에 관심이 있을 수 있기 때문에 이 역시 1:N 관계이다. 
<br />
사용자마다 관심 분야 설정을 최대 3개까지 할 수 있도록 비즈니스 로직에서 제한을 둘 것이다. 
<br />
게시글 기준에서 댓글은 1:N 관계가 된다.

</p>
</details>