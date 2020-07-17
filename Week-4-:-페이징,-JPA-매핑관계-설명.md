스터디 4주차 (20.06.12)

## 오늘의 목표 

1. **Model, ModelAndView, ModelMap 비교**
    - 각각의 차이점을 비교하고 어떤 상황에서 구분하여 쓰는지 리서치
    - 다음 스터디에서 각자의 의견 공유
2. **전체 조회 Paging 처리**
    - 1단계. Paging 직접 구현
    - 2단계. JPA를 이용한 Paging
    - 위 단계를 브랜치 두 개로 나눠서 작업하기
    - 스터디 때 논의했듯이 설계를 먼저 해보고 코드로 옮기기
    - 승원, 호진 지난주 개발 어려움 겪음
3. **게시글 수정/삭제 구현**
    - 호진이는 기존에 있던 Sample 참고하지 않고 수정 구현하기
4. **JPA 매핑 관계 설명**

## 스터디 내용 정리

<details>
<summary>1. 페이징</summary>
<p>

### 1. 직접 구현

<div align="center">
<img src="https://user-images.githubusercontent.com/47711143/87675284-2362b900-c7b2-11ea-89ea-46850fa79cd0.png" width="500px" />
</div>

### 2. JPA 사용

[참고 링크](https://www.baeldung.com/spring-data-jpa-pagination-sorting)

JPA 에서는 페이징을 처리할 수 있는 인터페이스를 제공하고 있다. `PagingAndSortingRepository`를 상속하거나 `JpaRepository`를 상속하여 Repository를 정의하면 된다. JpaRepository는 PagingAndSortingRepository를 상속하고 있다.

```
// PagingAndSortingRepository 상속
interface BoardRepository extends PagingAndSortingRepository<Board, Long> {
   ...
}

// JpaRepository 상속
interface BoardRepository extends JpaRepository<Board, Long> {
   ...
}
```

JPA에 구현된 페이징을 사용하는 것은 간단하다. `Pageable` 인터페이스를 구현한 `PageRequest` 객체를 repository 함수를 호출할 때 파라미터로 넘겨주기만 하면 된다.

#### Pageable 타입 객체 생성

```
// 현재 페이지 번호 : 0
// 페이지 당 데이터 수 : 5
Pageable pageable = PageRequest.of(0, 5);
```

#### repository로 페이징된 데이터 요청

```
public Page<Board> getBoardAll() {
   Pageable pageable = PageRequest.of(0, 5);
   Page boards = boardRepository.findAll(pageable);
}
```

^와 같이 Pageable 타입 객체를 파라미터로 넘겨서 페이징된 데이터를 요청할 수 있다. `.findAll()`의 리턴 타입은 Page<T>, List<T>.. 등을 사용할 수 있다. Page 타입을 사용하면 전체 데이터 수, 현재 페이지 등 페이징 관련 추가 정보를 알 수 있다. Page 리턴 타입을 사용하면 오버헤드가 발생하기 때문에 불필요한 경우 List나 다른 컬렉션으로 대체 가능하다.

#### 정렬

기본 정렬은 오름차순 정렬이지만, 의도에 따라 변경할 수 있다.

```
// 오름차순 정렬
Pageable sortedPageable = PageRequest.of(0, 5, Sort.by("created_at"));
// 내림차순 정렬
Pageable sortedPageable = PageRequest.of(0, 5, Sort.by("created_at").descending());
```

</p>
</details>

<details>
<summary>2. JPA 매핑 관계 설명</summary>
<p>

### 1. 단방향/양방향

DB **테이블** 개념에서는 Foreign Key로 조인을 이용해 양쪽 테이블에서 쿼리가 가능하므로 방향이라는 개념이 없다.(1:N, N:1과는 다른 개념) 반면 **객체**에서는 **참조용 필드**를 가지고 있는 객체에서만 연관 객체를 조회할 수 있다.

- **단방향**
   - 객체 관계에서 한 쪽 객체에서만 참조하는 것
- **양방향**
   - 객체 관계에서 양쪽 객체가 서로를 참조하는 것

### 2. 다중성

- **ManyToOne**
   - 다대일
   - DB 테이블의 `일(1)대다(N)` 관계에서 Foreign Key는 항상 `다(N)` 테이블쪽에서 가지고 있다. 객체 관계에서 연관 관계의 주인은 항상 `다(N)`쪽이다.
- **OneToMany**
   - 일대다
   - 다대일 관계의 반대 방향이다.
- **OneToOne**
   - 일대일
   - 양쪽이 서로 하나의 관계만 가진다. 일대일 관계는 그 반대도 일대일이다.
   - 테이블에서 일대일 관계는 어느 테이블에서나 Foreign Key를 가질 수 있다.
- **ManyToMany**
   - 다대다
   - 실무에서는 잘 사용하지 않는다.
   - 데이터베이스는 정규화된 테이블 2개로 다대다 관계를 표현할 수 없다. 보통 다대다 관계를 일대다, 다대일 관계로 풀어내는 연결 테이블을 사용한다.

### 3. 즉시로딩/지연로딩

- **즉시로딩(FetchType.Eager)**
   - 엔티티 객체를 조회할 때 연관된 객체도 함께 조회한다.
- **지연로딩(FetchType.Lazy)**
   - 엔티티 객체를 조회할 때 연관된 객체를 실제 사용할 때 조회한다.

### 4. 영속성 전이(Casecade)

특정 엔티티 객체를 영속 상태로 만들 때 연관된 엔티티 객체도 함께 영속 상태로 만들고 싶을 때, 영속성 전이 기능을 사용한다. 영속성 전이를 사용하면 부모 엔티티를 저장할 때 자식 엔티티도 함께 저장할 수 있다.

- **저장(CascadeType.PERSIST)**
   - 부모를 영속화 할때 연관된 자식도 함께 영속화 한다.
      ```
      Parent parent = new Parent();
      Child child = new Child();
      child.setParent(parent)
      
      // 부모 저장 시, 자식도 함께 저장된다.
      parentRepository.save(parent)
      ```
- **삭제(CascadeType.REMOVE)**
   - 부모 엔티티를 삭제하면 연관된 자식 엔티티도 함께 삭제된다.
      ```
      // 부모 삭제 시, 연관된 자식도 함께 삭제된다.
      parentRepository.delete(parent)
      ```
- **모두 적용(CascadeType.ALL)**
   - 영속성 전이 속성을 모두 적용한다.
- **병합(CascadeType.MERGE)**
   - 병합은 `준영속/비영속 상태 ==> 영속 상태`로 만든다. 영속성 전이에 병합을 사용하면, 부모 영속성 상태 변경 시 자식 영속성 상태도 함께 적용된다.

</p>
</details>