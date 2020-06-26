## 한글 인코딩 문제 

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

결국 근본적인 원인은 서블릿 인코딩 문제였다.(새로운 배움) 


### 2. 크롬 언어 설정에 따른 한글 깨짐 차이

크롬에서 언어 설정을 한글로 하면 깨지고 영어로 하면 한글이 제대로 출력됐는데, 왜 이런 상황이 발생한걸까? 

1번에서 문제를 해결하기 전 상태로 돌아가서, 언어 설정에 따른 request, response를 확인해보았다.


