스터디 5주차 (20.06.27)

## 오늘의 목표
1. **JPA 매핑관계 설계**
    - User, Board, Reply 객체 관점에서 매핑 관계 설계하기
        - OneToMany
        - ManyToOne
        - OneToOne
        - ManyToMany
    - FetchType 고민하고 적용
    - Cascading 방식 고민하고 적용
    
    ⇒ 각자 고민하고 설계한 매핑 관계를 그림으로 그려보고(손으로 그려도 됨) 그림을 바탕으로 다음주에 스터디원에게 설명한다.
2. **한글 인코딩 오류 분석**
    - 어떤 문제 때문에 브라우저에서 한글이 깨졌을까?
        - 오류 원인 분석
    - servlet.encoding 설정이 대체 뭐길래, 한글 오류가 해결됐을까?
        - 해결된 이유 분석
3. **게시글 수정/삭제 구현**
    - 게시글 CRUD 구현 다 했다면, User와 Reply CRUD 구현한다.

## 스터디 내용 정리

<details>
<summary>1. JPA 매핑관계 설계</summary>
<p>

### 1. 사용자 - 게시글

<div align="center">
<img src="https://user-images.githubusercontent.com/47711143/86445529-83d30e80-bd4d-11ea-9d94-425e3db6e3b6.png" width="500px" />
</div>

**단방향 매핑** 

   - [요구사항](https://github.com/im-yeobi/spring-bulletinboard/blob/master/docs/requirement.md)에 따르면 사용자가 등록한 게시글/댓글 조회 등의 기능이 없다. 따라서 현재 게시판 프로젝트에서는 게시글을 기준으로 단방향 매핑 관계를 설정한다. 게시글 입장에서 어떤 사용자가 등록한 게시글인지 알아야 하기 때문에, `사용자 <==단방향== 게시글` 관계를 형성해서 게시글이 사용자 정보를 지니고 있도록 한다.

**ManyToOne**

   - 사용자 한 명이 여러개의 게시글을 등록할 수 있다. 게시글 입장에서 보면 N개의 게시글이 사용자 1명에게서 생성되기 때문에 ManyToOne이 된다.

**FetchType.Eager**

   - ManyToOne의 default FetchType은 Eager이다. 게시글 조회 시 한 사용자의 데이터만 추가로 조회하면 되기 때문에 리소스가 낭비되지 않는다고 판단.

**Cascading**

   - 영속성 전이를 사용하지 않는다. 사용자가 삭제된다고 해서 게시글이 함께 삭제되지 않는다. 처음 ERD를 설계할 때 `delete_flag`를 두어서 삭제 시 데이터가 지워지는 것이 아니라 상태값을 변경하도록 했다. (댓글도 동일)

### 2. 사용자 - 댓글

<div align="center">
<img src="https://user-images.githubusercontent.com/47711143/86445532-86356880-bd4d-11ea-89f3-cf27b9053e14.png" width="500px" />
</div>

**단방향 매핑** 

   - `사용자 - 게시글` 관계와 비슷하다. `사용자가 등록한 댓글 전체보기`와 같은 기능은 프로젝트의 요구사항이 아니다. 따라서 댓글을 기준으로 단방향 매핑 관계를 설정한다. 댓글 입장에서 어떤 사용자가 등록한 댓글인지 알아야 하기 때문에, `사용자 <==단방향== 댓글` 관계를 형성한다.

**ManyToOne**

   - 사용자 한 명이 여러개의 댓글을 등록할 수 있다. 댓글 입장에서 보면 N개의 댓글이 사용자 1명에게서 생성되기 때문에 ManyToOne이 된다.

**FetchType.Eager**

   - ManyToOne의 default FetchType은 Eager이다. 댓글 조회 시 한 사용자의 데이터만 추가로 조회하면 되기 때문에 리소스가 낭비되지 않는다고 판단.

**Cascading**

   - 영속성 전이를 사용하지 않는다. 사용자가 삭제된다고 해서 댓글이 함께 삭제되지 않는다. 삭제 시 게시글과 동일하게 처리되도록 설계했다.

### 3. 게시글 - 댓글

<div align="center">
<img src="https://user-images.githubusercontent.com/47711143/86445533-87669580-bd4d-11ea-8bd9-4d56a83ebe02.png" width="500px" />
</div>

**양방향 매핑** 

   - 게시글 단건 조회에서 해당 게시글에 등록된 전체 댓글을 보여준다.
   - 특정 댓글이 어떤 게시글에서 파생되었는지 알아야 하기 때문에, 댓글 역시 게시글 정보를 가지고 있어야 한다.

**OneToMany & ManyToOne**

   - 하나의 게시글에 여러개의 댓글이 등록될 수 있다. => OneToMany
   - 여러개의 댓글이 하나의 게시글에서 파생됐다. => ManyToOne

**FetchType**

   - `게시글 ==Lazy==> 댓글`
      - 게시글 전체 조회에서는 댓글 정보를 지니고 있을 필요가 없기 때문에 지연로딩을 사용한다. 필요에 매핑 관계를 이용해 따라 댓글 정보를 함께 조회한다.
   - `게시글 <==Eager== 댓글`
      - 댓글은 본래 게시글 정보를 항상 알고 있어야 한다.

**Cascading**

   - 영속성 전이를 사용하지 않는다. 본 게시글이 삭제되면, 파생된 댓글들의 `delete_flag`를 true로 변경한다.

</p>
</details>

<details>
<summary>2. 한글 인코딩 문제</summary>
<p>

<img width="100" alt="image" src="https://user-images.githubusercontent.com/47711143/85828619-c764d000-b7c3-11ea-83f5-e68fc6fcc912.png">

페이지를 요청하였을 때 ^와 같이 한글이 깨지는 문제가 발생했다. 이상한 건 크롬 브라우저로 테스트를 했는데, 크롬 언어 설정을 한글로 하면 깨지고 영어로 설정하면 깨지지 않았다.
한글이 깨지는 이유를 파악하고 오류를 해결한 과정을 정리했다. 추가로 크롬 브라우저의 한글/영어 설정에 따라 결과가 달랐던 이유를 찾아보았다.

### 1. 한글이 왜 깨지는가?

먼저 한글이 깨지는 이유는 인코딩 문제 때문이다. 웹 서비스에서 기본적으로 UTF-8 인코딩 방식으로 한글을 표현한다. 서블릿에서 View를 내려줄 때 UTF-8 인코딩이 제대로 설정되지 않았기 때문에 브라우저에서 한글이 깨진 것으로 판단된다. 

<img width="1000px" src="https://user-images.githubusercontent.com/47711143/85884573-d4161200-b81d-11ea-9495-fc651ad51b3c.png" />

- [Servlet encoding spec 참고](http://itdoc.hitachi.co.jp/manuals/3020/30203Y0510e/EY050051.HTM)
- [Servlet 문서 참고](https://cwiki.apache.org/confluence/display/TOMCAT/Character+Encoding)

서블릿 기본 인코딩 설정을 찾아보았다. ^ 내용을 보면 Servlet 버전 2.4 이후로 인코딩 설정을 하지 않으면 기본으로 `ISO-8859-1`을 사용한다고 설명하고 있다. 서블릿 인코딩이 문제의 원인이라면 서블릿 인코딩을 UTF-8로 변경하면 되지 않을까? 

application.yaml을 다음과 같이 서블릿 request, response 인코딩 방식을 UTF-8로 지정했다.

```yaml 
servlet:
  encoding:
    charset: UTF-8  # 서블릿 인코딩 설정
    force-request: true
    force-response: true
```

결과는 

<img width="150" src="https://user-images.githubusercontent.com/47711143/85885539-77b3f200-b81f-11ea-8680-37f29332e93f.png" />

한글 출력이 잘 된다. 
<br />
근본적인 원인은 서블릿 인코딩 문제였다.(새로운 배움) 


### 2. 크롬 언어 설정에 따른 한글 깨짐 차이

크롬에서 언어 설정을 한글로 하면 깨지고 영어로 하면 한글이 제대로 출력됐는데, 왜 이런 상황이 발생한걸까?
1번에서 문제를 해결하기 전 상태로 돌아가서, 언어 설정에 따른 request, response를 확인해보았다.

**크롬 언어 설정 영어일 때**

<img width="300" alt="Screen Shot 2020-06-26 at 3 26 10 PM" src="https://user-images.githubusercontent.com/47711143/85886214-95ce2200-b820-11ea-8ac6-2cbc8073fe02.png">

영어일 때 charset="UTF-8"로 인코딩 설정이 되어 있다.

**크롬 언어 설정 한글일 때**

<img width="300" alt="Screen Shot 2020-06-26 at 3 25 52 PM" src="https://user-images.githubusercontent.com/47711143/85886325-d332af80-b820-11ea-9aea-6b553dc74858.png">

한글일 때는 charset="ISO-8859-1"로 설정되어 있다. 

영어와 한글일 때 response header의 `Content-Type` 값의 차이가 발생한다. 브라우저에서 동일한 요청을 했고 서버에서 동일하게 처리되었지만, 언어 설정에 따라 결과가 달라지는 것이다. 

추가로 request, response header를 좀 더 비교해보고 request의 Accept-Language에 따라 서블릿 인코딩 처리가 달라진다는 것을 발견했다. 한글인 경우 default 서블릿 인코딩인 `ISO-8859-1`을 그대로 사용하고, 영어인 경우 서블릿 내부적으로 인코딩을 UTF-8로 변경해서 처리하는 것이다.


### 정리

서블릿 default 인코딩으로 인해 발생한 문제이지만, 추가로 크롬 언어 설정에 따른 예상치 못한 상황을 경험했다. 단순하게 문제를 해결한 것에서 그치지 않고, 왜 문제가 발생했는지 파악하고 정리하는 것이 중요하다고 생각한다.

- 한글 인코딩 깨짐 문제
- 서블릿 4 default 인코딩 확인
- 서블릿 default 인코딩인 `ISO-8859-1`로 인해 한글이 깨진다는 것을 확인
- 서블릿 인코딩 UTF-8로 설정
- 한글 오류 해결
- 크롬 브라우저에서 한글/영어 언어 설정에 따라 한글 깨지는 현상 원인 파악
- request로 전달되는 언어에 따라 서블릿 인코딩 설정이 다르게 적용되는 것을 확인

</p>
</details>
