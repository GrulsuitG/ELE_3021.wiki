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

## thread_create

fork는 copyuvm을 이용해 parent의 메모리 주소를 그대로 복사해오지만 

thread는 복사가 아닌 스택을 제외한 주소는 똑같은 주소를 사용해야 하므로 pgdir을 부모의 pgdir을 사용하고

stack주소를 새로 할당해준다. 이 부분은 exec함수의 allocuvm 부분을 참고하면 될 것 같다.

그리고 새로운 stack frame의 eip를 start_routine으로 설정해준다.

전달 받은 arg를 새로 할당한 stack을 통해 전달한다.

## thread_exit

이 부분은 exit 함수와 유사한 부분이다.

다만 다른 부분이 있다면 함수 호출시 인자로 전달 받은 ret_val을 부모 프로세스로 전달해주어야 한다.

exit을 보면 상태를 ZOMBIE로 만들고 실제로는 메모리를 해제하지 않는 것을 확인할 수 있기 때문에

proc 구조체에 ret_val을 저장할 수 있는 변수를 추가해준다.

이 후 join 함수에서 저장된 ret_val을 사용한다.


## thread_join

이 부분은 wait 함수와 유사하게 동작함을 알 수 있다.

전달 받은 thread(pid)와 해당 쓰레드의 상태를 확인한다.

자식 쓰레드의 상태가 먼저 exit 되었는지 (ZOMBIE인지) 확인 하고

만약 ZOMBIE라면 할당한 메모리를 해제하여주고 저장하였던 ret_val을 전달받은 인자 retval에 전달하여 준다.

ZOMBIE가 아니라면 sleep한다.

## interaction with other services

우선 전체적으로 하나의 LWP의 동작에 다른 LWP들이 영향을 받으므로 

proc 구조체의 같은 LWP임을 식별할 수 있는 변수를 넣어준다. (ex) id, 메인프로세스)

이후 해당 동작들이 실행되면 케이스에 따라서 같은 LWP에 속해있는 proc들에도 동일한 동작을 수행해준다.

## interaction scheduler

time quantum과 time allotment를 공유해야 하므로

메인 쓰레드 proc에 진행된 tick을 저장하도록 한다.

이후 trap함수에서 yield를 호출할 때 메인 쓰레드의 tick을 확인하고 동작한다.

같은 LWP끼리는 스케쥴러를 통해서 context switch를 할 필요 없으므로 time quantum이 지나지 않았다면 yield를 호출하지 않고 

다음 process를 찾아 context swtch를 한다.






