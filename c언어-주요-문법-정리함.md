C언어는 강력한 저수준 언어로, 다양한 시스템 프로그래밍과 응용 프로그램 개발에 사용됩니다. 주요 문법을 아래와 같이 정리해 보겠습니다.

### 1. **변수 선언 및 자료형**
C언어에서 변수를 선언할 때는 변수의 **자료형**과 **변수명**을 지정해야 합니다. 대표적인 자료형은 다음과 같습니다.

- **정수형**: `int`, `short`, `long`, `long long`
- **실수형**: `float`, `double`, `long double`
- **문자형**: `char`
- **불린형**: `bool` (C99에서 추가, `stdbool.h` 헤더 파일 필요)
- **배열**: 동일한 자료형을 여러 개 저장할 수 있는 자료형

```c
int num;           // 정수형 변수
float price;       // 실수형 변수
char letter;       // 문자형 변수
```

### 2. **입력과 출력**
C언어에서는 `printf()`와 `scanf()` 함수를 이용하여 입출력을 처리합니다.

- **출력**: `printf()`는 형식을 지정하여 출력합니다.
- **입력**: `scanf()`는 사용자가 입력한 값을 변수에 저장합니다.

```c
#include <stdio.h>

int main() {
    int num;
    printf("숫자를 입력하세요: ");
    scanf("%d", &num);   // 입력된 값을 num에 저장
    printf("입력한 숫자는 %d입니다.\n", num);
    return 0;
}
```

### 3. **연산자**
C언어는 다양한 연산자를 지원합니다.

- **산술 연산자**: `+`, `-`, `*`, `/`, `%` (나머지 연산)
- **비교 연산자**: `==`, `!=`, `<`, `>`, `<=`, `>=`
- **논리 연산자**: `&&` (논리 AND), `||` (논리 OR), `!` (논리 NOT)
- **대입 연산자**: `=`, `+=`, `-=`, `*=`, `/=`, `%=` 등
- **증감 연산자**: `++`, `--` (값을 1씩 증가 또는 감소)

```c
int a = 5, b = 3;
int sum = a + b;  // 산술 연산자
int result = a > b; // 비교 연산자
```

### 4. **조건문 (if, else, switch)**
조건문을 사용하여 특정 조건에 맞는 코드 블록을 실행할 수 있습니다.

- **if문**: 조건이 참일 때 실행
- **else문**: if문 조건이 거짓일 때 실행
- **switch문**: 여러 조건을 비교하여 실행

```c
int num = 10;

if (num > 0) {
    printf("양수입니다.\n");
} else if (num == 0) {
    printf("0입니다.\n");
} else {
    printf("음수입니다.\n");
}
```

### 5. **반복문 (for, while, do-while)**
반복문을 사용하여 일정한 조건을 만족할 때까지 반복적으로 코드를 실행합니다.

- **for문**: 반복 횟수가 명확할 때 사용
- **while문**: 조건이 참인 동안 반복
- **do-while문**: 최소 한 번은 실행하고, 조건을 체크하여 반복

```c
for (int i = 0; i < 5; i++) {
    printf("%d\n", i);
}

int j = 0;
while (j < 5) {
    printf("%d\n", j);
    j++;
}

int k = 0;
do {
    printf("%d\n", k);
    k++;
} while (k < 5);
```

### 6. **함수**
함수는 코드를 모듈화하여 반복적으로 사용할 수 있도록 합니다. 함수 선언, 정의, 호출의 순서로 이루어집니다.

```c
#include <stdio.h>

void greet() {
    printf("Hello, World!\n");
}

int add(int a, int b) {
    return a + b;
}

int main() {
    greet(); // 함수 호출
    int result = add(3, 4); // 함수 호출
    printf("결과는 %d입니다.\n", result);
    return 0;
}
```

### 7. **배열**
배열은 동일한 데이터 타입을 연속적으로 저장할 수 있는 자료구조입니다.

```c
int arr[5] = {1, 2, 3, 4, 5};  // 배열 선언
printf("%d\n", arr[0]);         // 배열의 첫 번째 요소 출력
```

### 8. **포인터**
포인터는 변수의 메모리 주소를 저장하는 변수입니다.

```c
int num = 10;
int *ptr = &num;  // num의 주소를 ptr에 저장
printf("%d\n", *ptr);  // 포인터를 통해 값에 접근
```

### 9. **구조체 (struct)**
구조체는 여러 개의 서로 다른 데이터 타입을 묶어서 하나의 자료형으로 사용할 수 있게 해줍니다.

```c
struct Person {
    char name[50];
    int age;
};

int main() {
    struct Person p1 = {"Alice", 30};
    printf("이름: %s, 나이: %d\n", p1.name, p1.age);
    return 0;
}
```

### 10. **메모리 동적 할당 (malloc, free)**
동적으로 메모리를 할당하고 해제할 수 있습니다.

```c
#include <stdlib.h>

int main() {
    int *arr = (int*)malloc(5 * sizeof(int));  // 메모리 동적 할당
    if (arr == NULL) {
        printf("메모리 할당 실패\n");
        return 1;
    }
    arr[0] = 10;
    free(arr);  // 동적 메모리 해제
    return 0;
}
```

### 11. **파일 입출력**
C언어에서 파일을 읽고 쓰는 데 사용되는 함수들이 있습니다.

- `fopen()`으로 파일을 열고,
- `fprintf()`나 `fscanf()`로 파일을 읽고 쓰며,
- `fclose()`로 파일을 닫습니다.

```c
#include <stdio.h>

int main() {
    FILE *file = fopen("example.txt", "w");
    if (file != NULL) {
        fprintf(file, "Hello, file!\n");
        fclose(file);
    }
    return 0;
}
```

---

C언어의 문법은 기본적인 것부터 고급 개념까지 매우 다양합니다. 이 외에도 다양한 함수 라이브러리와 고급 개념들이 있으며, 이를 활용해 복잡한 시스템 프로그래밍을 할 수 있습니다. C언어를 배우고 나면 다른 프로그래밍 언어를 배우는 데도 많은 도움이 됩니다!