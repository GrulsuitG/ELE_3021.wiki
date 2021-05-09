# Process & Thread

## Process

프로세스는 os로부터 자원을 할당받는 단위/ 프로그램이 메모리에 load되어 있는 것을 의미한다.

각각의 프로세스는 독립된 메모리 영역을 할당받는다


## Thread

쓰레드는 프로세스안에서 실행되는 흐름의 단위이다.

쓰레드끼리는 스택을 제외한 다른 메모리 영역을 공유한다.

## Context switch

Process간 Context switch를 할려면 메모리 영역 전체를 바꾸어주어야 한다

thread간 context switch는 스택을 제외한 다른 메모리 영역을 공유하므로 스택에 주소만 바꾸어주면 된다.

# POSIX Thread

## pthread_create 

```
int pthread_create(pthread_t *thread, const pthread_attr_t *attr, void *(*start_routine)(void *), void *arg);
```

새로운 쓰레드를 생성하는 함수이다.

thread 변수는 쓰레드 생성을 성공했을 때 쓰레드를 식별할 수 있는 변수이다

start routine은 쓰레드가 생성되었을 때 시작되는 지점을 전달해주는 함수이다

성공시 0을 리턴한다

fork함수와 비슷하다고 생각할 수 있다.

## pthread_join

```
int pthread_join(pthread_t thread, void **ret_val);
```
메인 쓰레드에서 생성된 쓰레드들이 종료되길 기다리는 함수이다.

thread 변수는 기다릴 쓰레드를 식별하는 식별자이고

retval은 만약 쓰레드가 return value가 있다면 return value를 저장하는 변수이다

성공시 0을 리턴한다

wait 함수와 비슷하다고 생각할 수 있다.

## pthread_exit

```
void pthread_exit(void *ret_val);
```

쓰레드들이 종료를 선언하는 함수이다.

ret_val은 만약 반환해야할 return value가 있으면 전달해주는 변수

exit 함수와 비슷하다고 생각할 수 있다.

# Design basic operation LWP

lwp는 pthread를 통해서 thread를 만들고 동작하는 방식과 유사하지만 더 간소한 형태이다.



