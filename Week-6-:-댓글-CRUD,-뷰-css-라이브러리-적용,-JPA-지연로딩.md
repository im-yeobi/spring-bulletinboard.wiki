스터디 6주차 (20.07.03)

## 오늘의 목표

1. 댓글 CRUD 완료
2. 뷰 CSS 라이브러리 적용하기
   - 라이브러리 사용. 둘 중 원하는 것 사용하면 된다.  아래 두 개 이외에 개인이 사용하고 싶은 라이브러리가 있거나, 직접 css 작업하고 싶으면 그렇게 하도록.
      - bootstrap : https://getbootstrap.com
      - semantic-ui : https://semantic-ui.com
3. JPA 지연로딩 분석
   - LazyInitializationException 예외는 왜 발생할까?

## 스터디 내용 정리

<details>
<summary>1. 뷰 css 라이브러리 적용</summary>
<p>

뷰를 꾸미기 위해 css를 적용한다. 직접 css 작업을 하는 것은 공수가 많이 들어가기 때문에, 이번 프로젝트에는 오픈소스 css 라이브러리를 활용한다.

오픈소스 css 라이브러리로 부트스트랩이 전세계에서 가장 많이 쓰이고 유명하다고 한다. 하지만 본인 취향에 따라 선택해서 사용하면 될 것 같다.

### 공통 작업

```kotlin
@Configuration
public class WebConfig implements WebMvcConfigurer {
  ...
  /** static resource configuration */
  @Override
  public void addResourceHandlers(ResourceHandlerRegistry registry) {
    registry.addResourceHandler("/**")
            .addResourceLocations("classpath:/static/");
  }
  ...
}
```

`/resources/static` 디렉토리를 정적 리소스의 루트 path로 설정한다. 스프링에서 default path로 `/static, /META-INF, /public, /resource`와 같이 설정되어 있지만, 우리 프로젝트에서 `WebMvcConfigurer`를 상속하여 웹 설정을 변경했기 때문에 직접 지정해줘야 한다.

### 1. Bootstrap

```
Quickly design and customize responsive mobile-first sites with Bootstrap, 
the world’s most popular front-end open source toolkit, featuring Sass variables and mixins, 
responsive grid system, extensive prebuilt components, and powerful JavaScript plugins.
```

^ 부트스트랩 공식 페이지에 있는 내용. 
모바일 기반 반응형 웹으로 빠르게 설계 및 커스터마이징 가능. 전세계에서 가장 많이 쓴다. 등등..

#### (1) bootstrap-css.ftl

css 파일을 한번에 import 하기 위해 bootstrap-css.ftl을 생성한다. 파일 위치는 `/resources/templates/static/bootstrap/` 하위로 지정한다.

```ftl
<!-- bootstrap ui css -->
<link rel="stylesheet" href="/bootstrap/css/bootstrap.min.css">
<link rel="stylesheet" href="/bootstrap/css/bootstrap-grid.min.css">
<link rel="stylesheet" href="/bootstrap/css/bootstrap-reboot.min.css">
```

#### (2) 부트스트랩 css 적용

```ftl
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8" />
    <title>단건 조회</title>

    <!-- 부트스트랩 css -->
    <#include "/static/bootstrap-css.ftl" />
</head>
<body>
    <table class="table table-striped table-dark">
       ...
    </table>
</body>
</html>
```

`<head>`에 bootstrap-css.ftl를 include 하고 html 태그의 class 또는 id 지정을 하면 곧바로 적용된다.

### 2. Semantic-UI

요건 예전에 써본적이 있는 라이브러리라 추가해봤다. 사용하기 편하게 공식 페이지에 잘 정리가 되어있다.

#### (1) semantic-ui-css.ftl

부트스트랩과 동일하게 css 파일을 한번에 import 하기 위해 semantic-ui-css.ftl을 생성한다. 파일 위치는 `/resources/templates/static/semanticui/` 하위로 지정한다.

```ftl
<!-- semantic ui css -->
<link rel="stylesheet" href="/semanticui/css/semantic.min.css">
```

#### (2) semantic-ui css 적용

```ftl
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8" />
    <title>단건 조회</title>

    <!-- semantic ui css -->
    <#include "./static/semantic-ui-css.ftl" />
</head>
<body>
    <table class="ui red table">
       ...
    </table>
</body>
</html>
```

`<head>`에 semantic-ui-css.ftl를 include 하고 html 태그의 class 또는 id 지정을 하면 곧바로 적용된다.

</P>
</details>

<details>
<summary>2. JPA 지연로딩 분석</summary>
<p>

### 1. JPA 동작 방식

#### 자바 애플리케이션에서 JDBC API를 직접 사용하여 데이터베이스와 통신하는 방식

<div align="center">
<img src="https://user-images.githubusercontent.com/47711143/86455239-4b3a3180-bd5b-11ea-8599-1323e16b7a18.png" width="400px" />
</div>

#### 자바 애플리케이션에서 JPA를 사용하여 데이터베이스와 통신하는 방식

<div align="center">
<img src="https://user-images.githubusercontent.com/47711143/86455230-48d7d780-bd5b-11ea-82f7-72a1dc325489.png" width="400px" />
</div>

### 2. 프록시(대리자)

JPA에서 엔티티 객체에 담기는 실제 데이터는 데이터베이스에 담겨있다. 데이터베이스에 저장되어 있기 때문에 연관 객체를 자유롭게 탐색하기 어렵다. 데이터베이스에서 데이터를 조회하지 못한다면, 엔티티 객체는 제 역할을 하지 못한다는 의미이다.

JPA는 이 문제를 해결하기 위해 **프록시**라는 기술을 사용한다. 프록시는 대리자 혹은 가상이라는 의미이다. `엔티티 객체를 처음부터 데이터베이스에서 조회하는 것이 아니라, 가상의 객체를 담고 있다가 실제로 객체가 사용되는 시점에 데이터베이스로부터 조회한다.(이게 엄청나게 중요한 내용이다. 이게 영속성 관리의 시작이다.)`

지연로딩을 사용하는 이유는 효율성 추구 또는 리소스가 불필요하게 사용되는 것을 방지하기 위해서다. 부모 객체를 조회할 때 항상 자식 객체가 조회되어야 할까? 경우에 따라 필수가 아니다. 우리 프로젝트에서 보면 게시글 전체 조회를 할 때 해당 게시글의 댓글 정보는 불필요하다. 이때 지연로딩을 사용한다. 처음에 자식(연관) 객체는 프록시를 담고 있다가, 실제 자식 객체가 사용될 때 데이터베이스에서 조회하는 것이다.

### 3. LazyInitializationException

[참고 링크](https://joont92.github.io/jpa/웹-어플리케이션과-영속성-관리/)

초기화는 영속성 컨텍스트의 도움을 받아야 한다. 영속성 컨텍스트의 상태가 **준영속성** 혹은 **비영속성** 상태라면 데이터베이스에서 데이터를 조회할 수 없기 때문에 LazyInitializationException이 발생한다. 정상적으로 데이터를 조회하기 위해서는 `영속성 컨텍스트를 영속성 상태로 변경해야 한다.`

#### 해결 방법 1. Hibernate.initialize()

[참고 링크](https://howtodoinjava.com/hibernate/use-hibernate-initialize-to-initialize-proxycollection/)

DB 세션이 닫히기 전(영속성 컨텍스트가 살아있는 시점)에 프록시를 강제 초기화하는 방법이다. 강제로 초기화 했기 때문에 준영속성 상태에서도 초기화가 가능하다.

```java
Hibernate.initialize(board.getReplies());
```

영속성 컨텍스트, 영속성/비영속성/준영속성이 대체 뭘까?

### 4. 영속성 컨텍스트, 영속성/비영속성/준영속성

<div align="center">
<img src="https://user-images.githubusercontent.com/47711143/86457314-71ad9c00-bd5e-11ea-85db-14264853d159.png" width="400px" />
</div>

- **영속성 컨텍스트**
   - 영속성 컨텍스트는 JPA를 이해하는 데 가장 기초가 되는 내용이다. 영속성 컨텍스트는 `엔티티를 영구 저장하는 환경`이라는 뜻이다.
   - 엔티티 객체를 저장하거나 조회하면 영속성 컨텍스트에 엔티티를 보관하고 관리한다. (쉽게 생각하면 영속성 컨텍스트라는 저장소에 엔티티를 담아두는 것이다.)
   - 우리가 save(), find(), delete()했던 모든 과정은 사실 `영속성 매니저라는 애가 엔티티 객체를 영속성 컨텍스트로부터 생성, 조회, 수정, 삭제 했던 것이다.`
   - 엔티티 매니저를 통해서 영속성 컨텍스트에 접근한다.
- **엔티티 생명주기**
   - 영속성(managed) : 영속성 컨텍스트에 저장된 상태
   - 비영속성(new/transient) : 영속성 컨텍스트와 전혀 관계가 없는 상태
   - 준영속성(detached) : 영속성 컨텍스트에 저장되었다가 분리된 상태
   - 삭제(removed) : 영속성 컨텍스트에서 삭제된 상태

### 5. 정리

- 즉시로딩(FetchType.Eager)을 사용하면 부모 엔티티 객체를 조회할 때 자식 엔티티 객체도 함께 조회된다.
- 지연로딩(FetchType.Lazy)을 사용하면 부모 엔티티 객체를 조회할 때 자식 엔티티 객체는 프록시를 담고 있다. 자식 엔티티 객체가 사용될 때, 데이터베이스에서 데이터를 조회한다.
   - 데이터베이스에서 데이터를 조회할 때, 영속성 상태에 따라 LazyInitializationException 예외가 발생할 수 있다. 
   - 영속성 컨텍스트라는 저장 공간에 엔티티가 존재해야 데이터를 읽어올 수 있는데, 데이터가 없어서(영속성 상태가 아닌 경우) 읽어올 수 없기 때문이다.

</P>
</details>