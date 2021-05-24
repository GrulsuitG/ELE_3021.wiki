# Basic Operation

## LWP overview

POSIX thread를 간단한 방식으로 implementation 한다

구현 목록
```
thread_t : uint type을 사용, pid를 이용한다.
thread_create : thread 생성
thread_exit : worker thread 종료
thread_join : main thread에서 worker thread를 wait하고 return value를 획득

default system call : exit, fork, exec, kill, pipe ,sleep

other corner case
```

## struct proc

```
struct proc{
...
struct proc *mainT // 자신의 main Thread를 가리키는 변수 
                   // 본인이 main Thread일 시 본인을 가리킴
                   // 만약 thread가 없는 단일 process 라면 0
uint sn            // thread의 stack frame을 나타내는 변수
                   // main Thread라면 bit단위로 맨 아래 main Thread stack으로 부터 비어있는 stack 표시 
                   // 사용하고 있는 경우 1 비어있는 경우 0
                   // worker thread인 경우 자신이 몇번째 stack인지를 나타내는 값 저장
void *retval       // thread 종료시 return value를 저장하는 변수
}
```

## thread_create

main Thread 의 pgdir과 tf을 새로운 Thread가 가져오고

getsn 이라는 함수를 이용하여 빈 sn을 구한다.

argument가 main Thread 인 경우 빈 sn을 return.

child thread인 경우 자신의 sn을 return.

이 후 구한 sn을 통해 새로만든 thread의 stack frame을 할당한 후

전달 받은 argument를 stack frame에 넣어준후

eip 값은 start_routine으로 설정

mainT의 main Thread를 저장한다.

그 외 priority, pass 값등을 복사해온다.

## thread_exit

wait 하고 있을 main Thread를 깨운뒤

현재 thread의 child들의 parent를 조정

상태를 ZOMBIE로 바꾸면서 retval 변수에 return value를 저장

memory dealloc은 retval을 전달해야하기 때문에 하지 않는다.

## thread_join

wait system call과 유사

기다리는 thread 값이 같은 proc을 찾고

상태가 ZOMBIE라면 메모리를 dealloc 하면서 저장된 return value를 가져온다

상태가 ZOMBIE가 아니라면 ZOMBIE가 되길 Sleep을 통해 기다린다.

## default system call

### exit

When a LWP calls the exit system call, all LWPs are terminated and all resources used for each LWP must be cleaned up

가장먼저 thread인지 아닌지 확인하기 위해 exit을 호출한 proc의 mainT 값을 확인

만약 Thread라면 for 문을 돌면서 ptable에 자신과 같은 mainT값을 가진 proc들을 찾아

file close, memory dealloc하며 UNUSED상태로 만들어 준다. 

### fork

fork 같은 경우는 따로 추가한 사항은 없고 exit이나 thread_exit을 호출할 때 

부모를 변경하는 절차를 추가하였다.

### exec

 If you call the exec system call, the resources of all LWPs are cleaned up so that the image of another program can be loaded and executed normally in one LWP.

exec을 호출한 경우 호출한 proc말고 나머지 proc들을 돌며 proc을 정리해야한다.

이를 위해 exec_thread라는 함수를 만들고

이를 이용해 호출한 proc 외에 같은 공간을 사용하는 thread들을 모두 정리하여 준다.

### kill

역시 같은 mainT값을 가진 proc들을 찾아 killed 값을 1로 변경한다.

### pipe

fd 관련 변수인 ofile과 cwd를 thread 생성시 같은 값을 가질 수 있도록 한다.

### sleep

따로 변경사항이 없어도 잘 동작한다.

## other corner case

### Thread_exit

main Thread의 경우 Thread_exit을 호출할시 panic을 호출하도록 하였다.

### Thread_join
worker Thread의 경우 Thread_join을 호출할시 panic을 호출하도록 하였다.