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

## 사용법

```bash
make          # 필수 함수만 libft.a로 묶기
make bonus    # 연결 리스트 함수까지 포함
make clean    # 오브젝트 파일(.o) 삭제
make fclean   # libft.a까지 삭제
make re       # fclean 후 다시 빌드
```

다른 프로젝트에서는 헤더를 포함하고 `libft.a`를 함께 링크합니다.

```c
#include "libft.h"

int main(void)
{
    char **words = ft_split("hello 42 seoul", ' ');

    ft_putendl_fd(words[1], 1);   // 42
    return (0);
}
```

```bash
cc main.c -L. -lft
```

## 파일 구조

```
.
├── libft.h            함수 원형과 t_list 정의
├── ft_*.c             Part 1, Part 2 함수 (파일 하나에 함수 하나)
├── ft_lst*_bonus.c    연결 리스트 함수
└── Makefile           ar rc로 libft.a 생성
```
