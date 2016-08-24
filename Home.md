## 실습 1. Main 함수 parameter 사용해보기

**실습목적**

* main 함수 parameter 사용법을 익힌다.
* if 문 사용법을 익힌다.
* 화면 출력 함수를 익힌다.

프로그램은 다음 사항을 만족해야 한다.

* 결과 파일 이름 : helloMyName → 컴파일 시에 옵션으로 설정한다.
* 실행결과

```bash
./helloMyName egodev --> Hello, egodev
./helloMyName $문자열 --> Hello, $문자열
./helloMyName --> Hello, World!
```

## 결과 1.
**컴파일**

```bash
cc hello.c -o helloMyName
```

**결과화면**

<img src="https://googledrive.com/host/0B0Hb6p6B_LC5VU5paTNod2xvcFE/egodev/cstudy/hello.png" width="270"/>

**코드**
```c
#include <stdio.h>

int main(int argc, char** argv) {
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
* 실행결과
```bash
./drawTriangle 3 --> 높이 3 인 삼각형 출력. 삼각형의 문자열은 * 
./drawTriangle --> 높이 5 의 삼각형 출력. 삼각형의 문자열은 * 
```

## 결과 2.

**결과화면**

<img src="https://googledrive.com/host/0B0Hb6p6B_LC5VU5paTNod2xvcFE/egodev/cstudy/triangle.png" width="220px" />

**코드**

```c
#include <stdio.h>
#include <stdlib.h>

/*
문제 : 입력받은 값을 높이로 하는 삼각형그리기

예: 높이가 5일 경우
1: ____*
2: ___*_*
3: __*_*_*
4: _*_*_*_*
5: *_*_*_*_*

이등변삼각형으로 그려야 하므로 각 행마다 공백을 출력해야 한다.
입력받은 높이를 x라고 한다면, 각 행의 공백 길이는 (x - 현재 행)이 된다.
각 행의 "*" 출력 개수는 각 행의 값과 동일하다. (예: 2번째 행인 경우 "*" 2개 출력)
그리고 이등변삼각형 그리기에서 "*" 문자열 뒤에는 반드시 공백이므로 "* "를 하나의 단위로 생각한다면,
의사코드는 다음과 같다.

// x는 높이
for(int i = 1; i <= x; i++) {
  // 공백 출력
  for(int j = 0; j < (x - i); j++){
    printf(" ");
  }
  // "* "  출력
  for(int k = 0; k < i; k++ ){
    printf("* ");
  }
}
*/
int main(int argc, char** argv) {
  // 기본값 5
  int height = 5;

  // 입력받은 파라미터가 있다면 그 값을 int로 변환
  if(argc > 1) {
    height = atoi(argv[1]);
  }

  for(int i = 1; i <= height; i++) {
    // 공백 출력
    for(int j = 0; j < height - i; j++) {
      printf(" ");
    }

    // "* " 출력
    for(int j = 0; j < i; j++) {
      printf("* ");
    }

    printf("\n");
  }

  return 0;
}
```

## 실습 3. 숫자 야구 게임 만들기

**실습목적**

* 대화형 프로그램 방법을 익힌다.
* 사용자의 입력을 받는 방법을 익힌다.
* 난수 생성 방법을 익힌다.

프로그램은 다음 사항을 만족한다.
* 결과 파일 이름: baseball
* 입력/출력 예시

```bash
./baseball 3 --> 입력된 자리수의 난수 생성, 미입력하면 3자리, 중복 없음, 3 <= 자리수 <=9(중복이 없어야하므로)
> 숫자 3자리를 맞추세요. --> 사용자 입력 대기
사용자 입력: 327
> 1S 2B
// 정답 맞춘 경우
> 이겼어요! 도전회수 X회
```

## 결과 3.

**결과화면**

<img src="https://googledrive.com/host/0B0Hb6p6B_LC5VU5paTNod2xvcFE/egodev/cstudy/baseball.png" width="320px">

**코드**
```c
#include <stdio.h>
#include <stdlib.h>
#include <sys/time.h>

typedef int bool;
#define true 1;
#define false 0;

int main(int argc, char** argv) {
  int size = 3;

  // 입력받은 값을 int로 변환
  if(argc > 1) {
    size = atoi(argv[1]);

    // 입력된 값의 범위 체크
    if(size < 3 || size > 9) {
      printf("3 이상 9 이하의 숫자만 입력 가능합니다.\n");
      return 0;
    }
  }

  /*
  매우 짧은 간격으로 난수를 생성하여도 수가 반복되지 않도록
  마이크로초 단위 시간을 리턴하는 gettimeofday()를 사용하여 시드 설정
  */
  struct timeval mytime;
  gettimeofday(&mytime, NULL);
  // 랜덤 함수의 시드를 설정
  srand(mytime.tv_usec);

  // 1 ~ 9까지의 수를 가진 배열을 shuffle 시킴
  int arr_number[9] = {1, 2, 3, 4, 5, 6, 7, 8, 9};
  int length = sizeof(arr_number) / sizeof(int);
  for(int i = 0; i < length - 1; i++) {
    int j = i + rand() / (RAND_MAX / ( length - i) + 1);
    int tmp = arr_number[j];
    arr_number[j] = arr_number[i];
    arr_number[i] = tmp;
  }

  // shuffle한 배열의 앞에서부터 size 만큼의 숫자를 정답으로 선택
  int arr_collect_answer[size];
  for (int i = 0; i < size; i++) {
    arr_collect_answer[i] = arr_number[i];
  }

  char arr_input_number[size];
  bool is_collect = false;

  int strike = 0, ball = 0, try_count = 0;
  do {
    printf("숫자 %d자리를 맞추세요.\n", size);
    printf("사용자 입력:");
    scanf("%s", arr_input_number);
    strike = 0, ball = 0;
    try_count++;

    for(int i = 0; i < size; i++) {
      /*
       char 타입에서 아스키코드 '0'의 값을 빼면 정수값과 동일해진다
       예. '1' - '0' = 49 - 48 = 1
      */
      // strike 카운트
      if(arr_collect_answer[i] == (arr_input_number[i] - '0')) {
        strike++;
      } else {
        // ball 카운트
        for(int j = 0; j < size; j++) {
          if(arr_collect_answer[i] == (arr_input_number[j] - '0')) {
            ball++;
          }
        }
      }
    }

    // 3 strike일 경우 게임 종료
    if(strike == size) {
      is_collect = true;
      printf("이겼어요! 도전회수 %d회\n", try_count);
      break;
    } else {
      if(strike > 0) printf("%dS ", strike);
      if(ball > 0) printf("%dB", ball);
      if(strike == 0 && ball == 0) printf("OUT!");

      printf("\n");
    }
  } while (!is_collect);

  return 0;
}
```

## 실습 4. 최대공약수 구하는 함수 작성

**실습목적**

* C 언어에서 함수 작성 방법을 익힌다.
* 소스코드를 분리하여 컴파일 하는 방법을 익힌다.

프로그램의 main.c 코드는 다음과 같다.

```c
#include <stdio.h>
#include <stdlib.h>
#include "GCD.h"

int main(int argc, char** argv){
  if(argc < 2){
    printf("자연수 2 개를 파라미터로 입력하세요.\n");
    return 0;
  }

  int x = atoi(argv[1]);
  int y = atoi(argv[2]);

  // GCD.h 에 정의 된 getGcd() 함수를 호출하여 화면에 출력한다.
  printf("%d 와 %d 의 최대 공약수는 %d 입니다.\n", x, y, getGcd(x,y));
}
```
main.c 코드에 수정없이 프로그램이 정상 동작할 수 있도록 GCD.h 파일과 GCD.c 파일을 작성하는 것이 미션.
또 분리된 소스코드를 합쳐 컴파일하는 것이 미션.

## 결과 4.

**컴파일 및 결과화면**

<img src="https://googledrive.com/host/0B0Hb6p6B_LC5VU5paTNod2xvcFE/egodev/cstudy/gcd.png" width="380px">


**GCD.h**
```c
int getGcd(int x, int y);
```

**GCD.c**
```c
#include <stdio.h>

int euclidea(int b, int s) {
  int remainder = b%s;
  if(remainder == 0) {
    return s;
  } else {
    return euclidea(s, b%s);
  }
}

int getGcd(int x, int y) {
  int bigger_number = (x > y) ? x : y;
  int smaller_number  = (x > y) ? y : x;

  /*
  최대 공약수를 구하는 알고리즘인 유클리드 호제법을 구현한다.

  입력받은 x, y에서 x > y라고 가정한다.
  x(피제수)를 y(제수)로 나눴을 때 나머지가 있다면, y(피제수)를 그 나머지(제수)로 나눈다.
  나머지가 0이 될 때까지 위의 작업을 반복한다.

  예. 78696과 19332의 최대공약수는 36
    78696%19332 = 1368
    19332%1368 ＝ 180
    1368%180 ＝ 108
    180%108 ＝ 72
    108%72 ＝ 36
    72%36 ＝ 0
  */

  return euclidea(x, y);
}
```

## 실습 5. Linked List 로 구현하는 전화번호 등록 시스템

**실습목적**

* 구조체 사용방법을 익힌다.
* 메모리 동적할당 방법을 익힌다.
* Linked List 구현방법을 배운다.
* 포인터 사용방법을 익힌다.

대화형 프로그램으로 전화번호를 등록하고 등록된 전화번호를 조회하는 프로그램을 구현한다.
등록되는 정보는 "이름", "전화번호" 이다.

프로그램 화면은 다음과 같다.

```bash
작업을 선택하세요: 1 등록 2 조회 3 삭제 4 전체 출력 5 종료
입력: 1
등록할 이름을 입력해 주세요.
이름: ahn
전화번호를 입력해 주세요.
전화번호: 01012345678
등록되었습니다.

작업을 선택하세요: 1 등록 2 조회 3 삭제 4 전체 출력 5 종료
입력: 2
조회할 이름을 입력해 주세요.
이름: ahn
전화번호는 01012345678 입니다.

작업을 선택하세요: 1 등록 2 조회 3 삭제 4 전체 출력 5 종료
입력: 3
삭제할 이름을 입력해 주세요.
이름: ahn
삭제되었습니다.
```

## 결과 5.

**결과화면**

<img src="https://googledrive.com/host/0B0Hb6p6B_LC5VU5paTNod2xvcFE/egodev/cstudy/contact.png" width="550"/>

**코드**
```c
#include <stdio.h>
#include <string.h>
#include <stdlib.h>

typedef int bool;
#define true 1;
#define false 0;

typedef struct contact {
  char name[40];
  char tel[12];
  struct contact* next_contact;
} CONTACT;

void add_contact(CONTACT* contact);
CONTACT* get_contact(char* name);
int del_contact(char* name);
void print_contact_list();

CONTACT* head_contact = NULL;
CONTACT* tail_contact = NULL;

int main(int argc, char** argv) {
  char job;

  do {
    printf("작업을 선택하세요: 1 등록 2 조회 3 삭제 4 전체 출력 5 종료\n입력: ");
    scanf("%c", &job);
    fseek(stdin,0,SEEK_END);

    if(job == '1') {
      printf("등록할 이름을 입력해 주세요.\n이름: ");

      // CONTACT의 사이즈만큼 메모리를 할당하고, 그 메모리 주소를 포인터 변수에 저장.
      // alloc()을 사용할 경우 메모리 초기화 필요하나, calloc()는 초기화까지 해줌.
      CONTACT* contact = (CONTACT*) calloc(1, sizeof(CONTACT));

      scanf("%s", contact->name);
      fseek(stdin,0,SEEK_END);
      printf("전화번호를 입력해 주세요.\n전화번호: ");
      scanf("%s", contact->tel);
      fseek(stdin,0,SEEK_END);
      contact->next_contact = NULL;

      add_contact(contact);
      printf("등록되었습니다.\n\n");
    } else if(job == '2') {
      char name[40] = {0};
      printf("조회할 이름을 입력해 주세요.\n이름: ");
      scanf("%s", name);
      fseek(stdin,0,SEEK_END);

      CONTACT* contact = get_contact(name);

      if(contact == NULL) {
        printf("검색 결과가 없습니다.\n\n");
      } else {
        printf("전화번호는 %s 입니다.\n\n", contact->tel);
      }
    } else if(job == '3') {
      char name[40] = {0};
      printf("삭제할 이름을 입력해 주세요.\n이름: ");
      scanf("%s", name);
      fseek(stdin,0,SEEK_END);

      int result = del_contact(name);

      if(result == 0) {
        printf("삭제되었습니다.\n\n");
      } else {
        printf("삭제될 데이터가 없습니다.\n\n");
      }
    } else if(job == '4')  {
      print_contact_list();
    } else if(job == '5')  {
      printf("작업이 종료되었습니다.\n");
      break;
    }
  } while(1);

  return 0;
}

void add_contact(CONTACT* contact) {
  // 최초 데이터 등록
  if(head_contact == NULL) {
    head_contact = contact;
  } else {
    // tail_contact->next_contact 새로 등록된 contact 저장
    tail_contact->next_contact = contact;
  }

  // 새로 등록된 contact를 tail_contact로 저장
  tail_contact = contact;
}

CONTACT* get_contact(char* name) {
  // head_contact가 NULL인 경우 검색할 데이터가 없으므로 바로 리턴
  if(head_contact == NULL) {
    return NULL;
  }

  CONTACT* current_contact = head_contact;

  // head_contact에서 검색되었을 경우, head_contact 리턴
  if(strcmp(current_contact->name, name) == 0) {
    return current_contact;
  }

  while(current_contact != tail_contact) {
    current_contact = current_contact->next_contact;

    // 같은 이름이 검색되면, 해당 contact를 리턴
    if(strcmp(current_contact->name, name) == 0) {
      return current_contact;
    }
  }

  return NULL;
}

int del_contact(char* name) {
  if(head_contact == NULL) {
    return 1;
  }

  CONTACT* prev_contact = NULL;
  CONTACT* current_contact = head_contact;

  // head_contact를 삭제할 경우,
  // 다음 contact를 head_contact로 저장
  if(strcmp(current_contact->name, name) == 0) {
    head_contact = current_contact->next_contact;
    free(current_contact);
  }

  while(current_contact != tail_contact) {
    prev_contact = current_contact;
    current_contact = current_contact->next_contact;

    if(strcmp(current_contact->name, name) == 0) {
      // tail_contact를 삭제할 경우,
      // 이전 contact를 tail_contact로 저장하고 next_contact를 NULL로 만듬
      if(current_contact == tail_contact) {
        tail_contact = prev_contact;
        tail_contact->next_contact = NULL;
        free(current_contact);
        break;
      } else {
        // 처음이나 끝이 아닌 contact를 삭제할 경우,
        // 삭제할 contact의 next_contact를 이전 contact의 next_contact에 저장
        prev_contact->next_contact = current_contact->next_contact;
        free(current_contact);
        current_contact = prev_contact;
      }
    }
  }

  return 0;
}

void print_contact_list() {
  if(head_contact == NULL) {
    printf("등록된 데이터가 없습니다.\n");
    return;
  }

  int line_number = 1;
  CONTACT* current_contact = head_contact;

  printf("%d. 이름: %s, 전화번호: %s\n", line_number, current_contact->name, current_contact->tel);

  while(current_contact != tail_contact) {
    line_number++;
    current_contact = current_contact->next_contact;
    printf("%d. 이름: %s, 전화번호: %s\n", line_number, current_contact->name, current_contact->tel);
  }
}
```

**에러리스트**

```bash
egodev:c$ cc contact_manager.c
contact_manager.c:10:17: warning: format specifies type 'char *' but the argument has type 'int'
      [-Wformat]
    scanf("%s", job);
           ~~   ^~~
1 warning generated.
```

scanf("%s", <font color='red'>&</font>job);

## 허프만 압축 프로그램 작성

* 무손실 압축 알고리즘 중 허프만 알고리즘을 익힌다.
* 포인터 사용방법에 익숙해진다.
* 파일 입출력에 익숙해진다.

