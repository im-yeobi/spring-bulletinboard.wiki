스터디 3주차 (20.06.05)

## 오늘의 목표

1. 전체 조회 Paging 처리
    - 먼저 직접 구현해보고
    - JPA Paging 사용해보기
    - 위 두 가지 다음 스터디 때 다른 사람에게 설명하기
2. /write, /created, /update 구조 이해하기
    - 샘플에 구현된 구조 이해하기
    - 다른 방법으로도 적용해보면 더 좋다. (예, ajax를 이용한 비동기 처리)


## 스터디 내용 정리

<details>
<summary>1. Git</summary>
<p>

### 버전관리 시스템이란?

버전관리란 애플리케이션의 기능 추가 및 개선, 버그 수정과 같은 변화가 발생하는 시점을 관리하는 것.

- Git
   - 버전관리 시스템 중 하나
   - 현재 가장 많이 사용되고 있는 버전관리 시스템
- Github, Gitlab 등
   - Git 원경 저장소 서비스
   - 네트워크(인터넷) 상의 저장 공간을 제공해주는 서비스

### 버전관리 시스템을 사용하는 이유

- 히스토리 관리
- 백업
- 효율적인 협업

### Git 필수 이해 

#### Repository(저장소)

Git 원격 서버에 프로젝트를 저장하기 위한 공간

<div align="center">
<img width="800" alt="image" src="https://user-images.githubusercontent.com/47711143/87742477-c9014100-c821-11ea-8c39-5dfb7afbeb5f.png">
</div>

#### Fork

다른 원격 저장소의 프로젝트를 내 원격 저장소로 복제하는 것

<div align="center">
<img width="150" alt="image" src="https://user-images.githubusercontent.com/47711143/87742616-1382bd80-c822-11ea-9566-30a6415b4ad8.png">
</div>

#### Clone

원격 저장소의 프로젝트를 내 로컬 저장소로 복제하는 것

<div align="center">
<img width="150" alt="image" src="https://user-images.githubusercontent.com/47711143/87742723-49c03d00-c822-11ea-8f20-460a643d3168.png">
</div>

#### Commit

로컬 저장소에서 추가/변경 사항 기록

<div align="center">
<img width="800" alt="image" src="https://user-images.githubusercontent.com/47711143/87742824-82f8ad00-c822-11ea-8401-15b630d0afc0.png">
</div>

#### Push

로컬 저장소에서 변경한 내용(커밋)을 원격 저장소로 올리는 것

<div align="center">
<img width="500" alt="image" src="https://user-images.githubusercontent.com/47711143/87742924-b50a0f00-c822-11ea-8174-74fc6c002a1b.png">
</div>

#### Pull

원격 저장소로부터 변경사항 로컬 저장소로 내려받기(코드 동기화)

<div align="center">
<img width="500" alt="image" src="https://user-images.githubusercontent.com/47711143/87742964-d539ce00-c822-11ea-979f-04c34f99a442.png">
</div>

</p>
</details>

<details>
<summary>2. /write, /created, /update 구조 이해</summary>
<p>

<div align="center">
<img src="https://user-images.githubusercontent.com/47711143/87743758-a0c71180-c824-11ea-9f23-0c69fef25950.png" width="800" />
</div>


</p>
</details>