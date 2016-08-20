# C 언어 개발환경 설정 

## OSX(맥북)

* ATOM
* Eclipse
* Sublime Text
* Terminal

## [MIT C 강의](http://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-087-practical-programming-in-c-january-iap-2010/lecture-notes/)

[Lecture 1](http://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-087-practical-programming-in-c-january-iap-2010/lecture-notes/MIT6_087IAP10_lec01.pdf)

## 실습 1. Main 함수 parameter 사용해보기

프로그램은 다음 사항을 만족해야 한다.

* 결과 파일 이름 : helloMyName → 컴파일에서 생성해볼것
* 입력 / 출력

```bash
./helloMyName egodev → Hello, egodev.
./helloMyName $문자열 → Hello, $문자열.
./helloMyName → Hello, World!
```

## 결과 1.
**실행명령어**
```bash
gcc hello.c -o helloMyName
```

**소스**
```c
#include <stdio.h>
int main(int argc, char ** argv) {

  if(argc > 1) {
    printf("Hello, %s\n", argv[1]);
  } else {
    printf("Hello, World!\n");
  }

  return 0;
}
```

## 실습 2. 삼각형 그리기

프로그램은 다음 사항을 만족한다.

* 결과 파일 이름: drawTriangle
* 입력 / 출력 예시
```bash
./drawTriangle 3 --> 높이 3 인 삼각형 출력. 삼각형의 문자열은 * 
```

<img src="https://googledrive.com/host/0B0Hb6p6B_LC5VU5paTNod2xvcFE/egodev/cstudy/triangle.png" width="70px" />


