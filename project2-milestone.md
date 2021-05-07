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