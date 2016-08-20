## 실습 1. Main 함수 parameter 사용해보기

**실습목적**

* main 함수 parameter 사용법을 익힌다.
* if 문 사용법을 익힌다.
* 화면 출력 함수를 익힌다.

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
cc hello.c -o helloMyName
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

**실습목적**

* 반복문 사용방법을 익힌다.
* 화면 출력 방법을 복습한다.
* 문자열을 정수로 형변환하는 방법을 익힌다.

프로그램은 다음 사항을 만족한다.

* 결과 파일 이름: drawTriangle
* 입력 / 출력 예시
```bash
./drawTriangle 3 --> 높이 3 인 삼각형 출력. 삼각형의 문자열은 * 
./drawTriangle --> 높이 5 의 삼각형 출력. 삼각형의 문자열은 * 
```

<img src="https://googledrive.com/host/0B0Hb6p6B_LC5VU5paTNod2xvcFE/egodev/cstudy/triangle.png" width="70px" />

## 실습 3. 숫자 야구 게임 만들기

* 대화형 프로그램 방법을 익힌다.
* 사용자의 입력을 받는 방법을 익힌다.

프로그램은 다음 사항을 만족한다.
* 결과 파일 이름: baseball
* 입력/출력 예시

```bash
./baseball 3 --> 3자리의 난수 생성
> 숫자 3자리를 맞추세요. --> 사용자 입력 대기
사용자 입력 327
> 1S 2B
// 정답 맞춘 경우
> 이겼어요!
```
