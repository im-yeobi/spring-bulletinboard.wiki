스터디 1주차 (20.05.03)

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