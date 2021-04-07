# first step

## 3-level feedback queue 를 구성하기 위한 방법 2가지
공통적으로 
``` 
struct proc{
...
int priority;
}proc;
```
proc struct에 멤버변수에 priority를 추가하여 priority 값으로 highest, middle, lowest를 할당한다

1. 기존에 xv6에서 프로세스를 관리하던 ptable.proc 대신 higestQ, middleQ, lowestQ 세가지를 추가한 후 
proc.c 내에서 proc을 탐색하기 위해 사용되던 코드들을 우선순위에 따라서 탐색할 수 있도록 수정한다.


```
pseudo code
for(higestQ)
    if there is a proc
        goto task;
for(midlleQ)
    if there is a proc
        goto task;
for(higestQ)
    if there is a proc
        goto task;
```

2. 기존에 xv6에서 프로세스를 관리하는 ptable.proc을 그대로 유지하는 방법

```
struct ptable{
...
int highestNum;
int middleNum;
int lowestNum;
}ptable;
```
struct ptable에 멤버변수 highestNum, middleNum, lowestNum을 추가한 후 이를 이용해

```
pseudo code
for(ptable.proc)
    if(ptable.highestNum>0)
        find proc.priority == highest
    else if(ptable.middleNum>0)
        find proc.priority = middle
    else
        find proc.priority = lowest
```

## priority에 따라 다른 time quantum 설정하기
우선
```
struct proc{
...
uint ticks
}
```
변수 ticks를 추가하여 처음 실행될 때 0으로 초기화 한다.

process가 switch 되는 과정을 보면
time interrupt - trap - yield - sched - swtch 순으로 구성되는 것을 알수 있고 trap 함수 내에서 myproc->state == RUNNIG이고 tf->trapno == T_IRQ0+IRQ_TIMER 일때 yield를 호출하는 것을 알 수 있다.


따라서 trap 함수 내에서
yield를 호출하기전 proc->ticks++를 해주고.
이후 proc에 priority와 ticks를 확인한 후 yield를 수행할지 그냥 return 할지를 정한다
```
if(proc->priority == highest)
    yield()
else if(proc->priority == middle && proc->ticks >=2)
    yield()
else if(proc->priority == lowest && proc->ticks >=4)
    yield()
```

## different time allotment && priority boost

이를 위해 총 프로세스가 실행한 시간을 알아야하기 때문에 프로세스의 총실행시간과 현재실행시간을 둘다 저장해야한다.
```
struct proc{
...
uint curticks
uint totalticks
}

struct ptable{
...
uint ticks
}
```

이후 scheduler 함수 내에서 process로 swtch되기 전 총실행시간들을 비교해 priority를 변경한다
```
// time allotment 에 따른 priority 변화
if(proc->priority == highest && proc->totalticks >=5)
    proc->priority = middle
else if(proc->priority == middle && proc->totalticks >= 10)
    proc->priority = lowest

// priority boost
if(ptable.ticks %100 == 0)
    for(ptable.proc)
        proc->priority = highest
```

# second step

## cpu를 할당해주는 system call 

pseudo code
```
cpu_share(portion)
    if( portion + assigned portion > total portion)
        share_fail;
    

    allocproc;
    proc->ticket = portion
    proc->pass = now minimum pass in running processes

    delete proc in MLFQ
``` 

## stride scheduler

stride scheduler에서 process list는 priority queue(min heap)를 통해 관리하고 process의 stride 변수를 통해 portion을 정한다.
```
struct proc{
...
uint stride
uint pass
}
```

이를 MLFQ와 결합하기 위해 CPU의 main scheduler를 stride scheduler로 설정하고 기존에 MLFQ를 stride scheduler의 proc으로 등록
MLFQ의 ticket 을 20%로 설정한다.

stride sceduler pseudo code
```
while(true){
   
    acquire(stride_lock)
   
    //pick process
    cur = remove_min(process_list)
    schedule(cur)// do task
    cur->pass += cur->stride
    insert(process_list, cur)      

    release(stride_lock)

}
```
