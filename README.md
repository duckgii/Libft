<div align="center">

# Libft

**C 표준 라이브러리 함수와 문자열·연결 리스트 함수 43개를 직접 구현한 정적 라이브러리**

![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![42Seoul](https://img.shields.io/badge/42Seoul-Circle_0-000000?style=flat-square)
![Makefile](https://img.shields.io/badge/build-Makefile-427819?style=flat-square&logo=gnu&logoColor=white)
![flags](https://img.shields.io/badge/flags--Wall_--Wextra_--Werror-555555?style=flat-square)

</div>

> 42서울 공통과정의 첫 과제입니다. 여기서 만든 `libft.a`는 이후 [push_swap](https://github.com/duckgii/pushswap), [fract-ol](https://github.com/duckgii/fract_ol) 같은 과제에 가져가 필요한 부분을 고쳐 가며 썼습니다.

## 과제 소개

자주 쓰는 C 함수를 직접 다시 만드는 과제입니다. 함수마다 man 페이지에 적힌 명세를 읽고 원본과 같은 결과를 내도록 구현했습니다.

## 구현한 함수

**Part 1. libc 함수 재구현 (23개)**

| 분류 | 함수 |
|:--|:--|
| 문자 판별·변환 | `ft_isalpha` `ft_isdigit` `ft_isalnum` `ft_isascii` `ft_isprint` `ft_toupper` `ft_tolower` |
| 메모리 | `ft_memset` `ft_bzero` `ft_memcpy` `ft_memmove` `ft_memchr` `ft_memcmp` `ft_calloc` |
| 문자열 | `ft_strlen` `ft_strlcpy` `ft_strlcat` `ft_strchr` `ft_strrchr` `ft_strncmp` `ft_strnstr` `ft_strdup` |
| 변환 | `ft_atoi` |

**Part 2. 추가 함수 (11개)**

| 함수 | 하는 일 |
|:--|:--|
| `ft_substr` `ft_strjoin` `ft_strtrim` | 부분 문자열, 이어 붙이기, 앞뒤 문자 제거 |
| `ft_split` | 구분 문자로 나눠 `NULL`로 끝나는 문자열 배열 반환. 중간에 `malloc`이 실패하면 그때까지 만든 문자열을 모두 해제 |
| `ft_itoa` | 정수를 문자열로 변환 |
| `ft_strmapi` `ft_striteri` | 문자마다 함수 포인터 적용 |
| `ft_putchar_fd` `ft_putstr_fd` `ft_putendl_fd` `ft_putnbr_fd` | 지정한 fd로 출력 |

**Bonus. 연결 리스트 (9개)**

`t_list` 구조체(`content`, `next`)를 다루는 `ft_lstnew` `ft_lstadd_front` `ft_lstadd_back` `ft_lstsize` `ft_lstlast` `ft_lstdelone` `ft_lstclear` `ft_lstiter` `ft_lstmap`

## 공부하며 정리한 것

- `malloc`이 실패하는 조건과, 실패했을 때 이미 할당한 메모리를 어떻게 정리할지
- double free가 생기는 경우
- `size_t`를 쓰는 이유와 `const`가 붙는 위치에 따라 달라지는 의미
- 함수 포인터를 인자로 받는 함수(`ft_strmapi`, `ft_lstiter`, `ft_lstmap`) 설계

## 실행 가이드

아래 화면은 모두 macOS(Apple clang 21, GNU Make 3.81)에서 실제로 실행한 결과입니다. 처음 보는 분도 순서대로 따라 하면 `libft.a`를 만들고 직접 써 볼 수 있습니다.

### 준비물

| 운영체제 | 설치 명령 |
|:--|:--|
| macOS | `xcode-select --install` (clang, make, git이 함께 설치됨) |
| Ubuntu | `sudo apt install build-essential git` |

설치가 끝났으면 터미널에서 버전이 나오는지 확인합니다.

```bash
cc --version
make --version
```

<img src="https://github.com/user-attachments/assets/2003f9da-9bac-4cd6-a903-769289c6915a" width="720" alt="도구 확인">

### 1단계. 코드 받기

```bash
git clone https://github.com/duckgii/Libft.git
cd Libft
ls
```

`ft_*.c` 파일들과 `libft.h`, `Makefile`이 보이면 됩니다.

<img src="https://github.com/user-attachments/assets/6adc332b-6af8-4fd7-a351-961fb451fdad" width="720" alt="코드 받기">

### 2단계. 라이브러리 빌드

```bash
make
```

파일마다 `cc -Wall -Wextra -Werror -c ...` 한 줄씩 찍히고, 마지막에 `ar rc libft.a ...`가 나오면 성공입니다.

<img src="https://github.com/user-attachments/assets/54b86295-ab8f-4187-b381-6e19a72f1a11" width="720" alt="make">

### 3단계. 보너스(연결 리스트 함수)까지 빌드

```bash
make bonus
```

`ft_lst*_bonus.c` 9개가 컴파일되고 같은 `libft.a`에 들어갑니다.

<img src="https://github.com/user-attachments/assets/74dd1fde-5c52-47ce-b129-3a112ba654d5" width="720" alt="make bonus">

```bash
ls -l libft.a
```

<img src="https://github.com/user-attachments/assets/1e9cdda9-e405-4bdc-8d59-611a2f37b563" width="720" alt="libft.a 확인">

### 4단계. 테스트 코드로 직접 써 보기

같은 폴더에 `main.c`를 만들고 아래 코드를 그대로 붙여 넣습니다. 문자열, 메모리, 변환, 연결 리스트 함수를 하나씩 불러 결과를 출력합니다.

<details>
<summary><b>main.c 펼치기</b></summary>

```c
#include <stdio.h>
#include <limits.h>
#include "libft.h"

static void	to_upper(unsigned int i, char *c)
{
	(void)i;
	*c = ft_toupper(*c);
}

static void	no_free(void *content)
{
	(void)content;
}

int	main(void)
{
	char	**words;
	char	*str;
	char	buf[] = "hello libft";
	char	dst[8];
	t_list	*list;
	t_list	*node;
	int		i;

	printf("ft_strlen(\"hello\")           = %zu\n", ft_strlen("hello"));
	printf("ft_atoi(\"   -42abc\")         = %d\n", ft_atoi("   -42abc"));
	printf("ft_isalpha('a'), isdigit('7')  = %d, %d\n", ft_isalpha('a') != 0, ft_isdigit('7') != 0);
	printf("ft_strchr(\"libft\", 'f')    = %s\n", ft_strchr("libft", 'f'));
	printf("ft_strrchr(\"a/b/c\", '/')   = %s\n", ft_strrchr("a/b/c", '/'));
	printf("ft_strnstr(\"42 Seoul\",\"Se\") = %s\n", ft_strnstr("42 Seoul", "Se", 8));
	printf("ft_strncmp(\"abc\",\"abd\",3)  = %d\n", ft_strncmp("abc", "abd", 3) < 0 ? -1 : 1);
	i = (int)ft_strlcpy(dst, "overflow!", sizeof(dst));
	printf("ft_strlcpy(dst[8], \"overflow!\") = %d, dst = %s\n", i, dst);
	ft_memset(dst, '*', 3);
	printf("ft_memset(dst, '*', 3)       = %s\n", dst);
	str = ft_itoa(INT_MIN);
	printf("ft_itoa(INT_MIN)             = %s\n", str);
	free(str);
	str = ft_substr("libft project", 6, 7);
	printf("ft_substr(..., 6, 7)         = %s\n", str);
	free(str);
	str = ft_strjoin("42", "Seoul");
	printf("ft_strjoin(\"42\", \"Seoul\")    = %s\n", str);
	free(str);
	str = ft_strtrim("***hello***", "*");
	printf("ft_strtrim(\"***hello***\")    = %s\n", str);
	free(str);
	ft_striteri(buf, to_upper);
	printf("ft_striteri(toupper)         = %s\n", buf);
	words = ft_split("  split   by  spaces ", ' ');
	i = 0;
	while (words[i])
	{
		printf("ft_split[%d]                  = %s\n", i, words[i]);
		free(words[i]);
		i++;
	}
	free(words);
	list = ft_lstnew("first");
	ft_lstadd_back(&list, ft_lstnew("second"));
	ft_lstadd_front(&list, ft_lstnew("zero"));
	printf("ft_lstsize(list)             = %d\n", ft_lstsize(list));
	node = list;
	while (node)
	{
		printf("  node: %s\n", (char *)node->content);
		node = node->next;
	}
	ft_lstclear(&list, no_free);
	fflush(stdout);
	ft_putendl_fd("ft_putendl_fd: done", 1);
	return (0);
}
```

</details>

라이브러리와 함께 컴파일하고 실행합니다. `-L.`은 현재 폴더에서 라이브러리를 찾으라는 뜻이고, `-lft`는 `libft.a`를 링크하라는 뜻입니다.

```bash
cc -Wall -Wextra -Werror main.c -L. -lft -o libft_test
./libft_test
```

<img src="https://github.com/user-attachments/assets/7a44f7da-1182-471c-b36b-b32f367af028" width="720" alt="테스트 실행">

결과를 읽는 법:

- `ft_strlcpy(dst[8], "overflow!")`는 원본 길이 9를 돌려주고, `dst`에는 7글자와 널 문자만 들어가 `overflo`가 됩니다. 원본 `strlcpy`와 같은 동작입니다.
- `ft_itoa(INT_MIN)`처럼 부호를 바꾸면 넘치는 값도 그대로 나옵니다.
- 연결 리스트는 `ft_lstadd_front`로 넣은 `zero`가 맨 앞, `ft_lstadd_back`으로 넣은 `second`가 맨 뒤에 옵니다.

### 5단계. 정리

```bash
make fclean
```

오브젝트 파일과 `libft.a`가 지워집니다. 남은 `.a`, `.o` 파일이 0개인지 확인했습니다.

<img src="https://github.com/user-attachments/assets/4cebbb99-538d-4802-a90f-84146da6ca3c" width="720" alt="make fclean">

Makefile 명령 정리:

| 명령 | 하는 일 |
|:--|:--|
| `make` | 필수 함수만 `libft.a`로 묶기 |
| `make bonus` | 연결 리스트 함수까지 포함 |
| `make clean` | 오브젝트 파일(.o) 삭제 |
| `make fclean` | `libft.a`까지 삭제 |
| `make re` | `fclean` 후 다시 빌드 |

### 자주 나는 문제

**Ubuntu의 gcc 15에서 `make`가 `ft_substr.c`에서 멈춥니다.**

이 코드는 42서울 클러스터의 macOS clang 기준으로 작성했습니다. 최신 gcc는 `size_t len < 0` 비교와 `malloc(0)`을 경고로 잡고, `-Werror` 때문에 경고가 에러로 바뀝니다.

<img src="https://github.com/user-attachments/assets/fc8aeedc-bf06-42fe-a2cf-d218b95d78e2" width="720" alt="Ubuntu gcc 에러">

라이브러리를 써 보기만 할 거라면 `-Werror`를 빼고 빌드하면 됩니다. 경고는 나오지만 `libft.a`는 만들어집니다.

```bash
make CFLAGS='-Wall -Wextra'
```

<img src="https://github.com/user-attachments/assets/3db111d1-5e4a-480f-9ca6-b6d0a658c4dc" width="720" alt="-Werror 없이 빌드">

**`main.c`를 컴파일할 때 `undefined reference` 또는 `Undefined symbols`가 나옵니다.**

`make bonus`를 하지 않으면 `ft_lst*` 함수가 `libft.a`에 들어가지 않습니다. 3단계를 먼저 실행하세요.

## 파일 구조

```
.
├── libft.h            함수 원형과 t_list 정의
├── ft_*.c             Part 1, Part 2 함수 (파일 하나에 함수 하나)
├── ft_lst*_bonus.c    연결 리스트 함수
└── Makefile           ar rc로 libft.a 생성
```
