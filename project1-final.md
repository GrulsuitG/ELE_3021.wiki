# design

## 선언된 전역변수들
```
//priority
#define HIGHEST 0
#define MIDDLE 1
#define LOWEST 2
#define STRIDE 3

//time quantum
#define HIGHEST_QUANTUM 1
#define MIDDLE_QUANTUM 2
#define LOWEST_QUANTUM 4

//time allotment
#define HIGHEST_ALLOTMENT 5
#define MIDDLE_ALLOTMENT (10 +HIGHEST_ALLOTMENT) 

#define PRIORITY_BOOST 100

//stride
#define TICKET 1000
#define MLFQPORTION 20
#define MLFQSTRIDE (TICKET/MLFQPORTION)
```

## MLFQ scheduler

MLFQ scheduler를 위해 추가된 변수
```
struct proc{
...
uint priority // priority level을 저장하는 변수 초기값은 highest(0)
uint curtick // time quantum을 측정하기 위해서 현재 실행된 tick을 저장
uint totaltick // time allotment를 넘었는지 측정하기 위헤 총실행된 tick 저장, priority boost가 발생하면 0으로 초기화
struct proc* next // queue를 위한 link
struct proc* prev // queue를 위한 link
}

int MLFQtick // priority가 high, middle, low인 proc이 실행될 때 마다 1씩 증가
```

기존 xv6에 있던 ptable을 유지하고 ptable을 가리키는 priority에 따른 Queue를 세개(high, middle, low) 만들어서 Queue를 이용해 scheduling 한다

queue에는 proc의 state가 runnable로 바뀌는 지점(initproc, fork, yield)에서 queue에 넣어주어 queue의 들어있는 proc들을 모두 runnable한 상태로 유지해준다.

trap 함수 내에서 yield를 호출하기 전 proc->curtick을 증가시킨다.

만약 curtick이 각 priority에 따른 time quantum을 넘으면 yield를 호출 넘지않으면 호출하지 않는다.

yield 내에서 queue에 넣기전 time allotment에 따른 priority를 변화시켜준다


```
scheduler{
  find proc according to priority
  
  do task
  dequeue()
  
  if(MLFQ tick % 100 == 0)
    priority boost
}

```

## Stride scheduler

stride scheduler를 위해 추가된 변수들

```
struct proc{
...
uint stride // 해당 proc의 stride를 저장하는 변수 TICKET/portion 으로 계산
uint pass // 해당 proc이 얼마나 실행되었는지를 저장하는 변수
uint index // min heap 구조를 위한 index를 저장하는 변수
int portion // proc이 차지하는 portion을 저장하는 변수
}

struct proc *heap[NPROC+1] // heap 구조를 위해 1번부터 저장하기 때문에 +1
int heapSize // 현재 heap의 크기를 저장
int allocated // 현재 점유하고 있는 cpu share를 저장, 초기값은 MLFQ의 portion인 20

```

역시 기존에 xv6에 있는 ptable을 유지하면서 이를 가리키는 array를 이용한 min heap을 이용해 proc의 pass 값이 가장 적은 proc부터 schedule될 수 있도록 설계

trap 함수 내에서 priority가 stride라면 yield를 호출

yield함수 내에서 pass += stride를 수행해 pass 값 변화. 

```
scheudler{
  if(heapSize>0){
     remove proc in heap
     do task
  }
}
```

## MLFQ & Stride

MLFQpass라는 변수를 두어 MLFQ가 실행될때마다 MLFQStride를 더해주어서 stride scheduler에서 관리하는 proc중 제일 작은 pass와 mlfq pass를 비교하여 더 적은 scheduler가 실행되는 방향

```
scheduler{
   if(heapSize >0 && minimum pass in stride < MLFQpass){
    do stride scheduler
  }
  else{
   do mlfq scheduler
  }
}
```
## etc

### get_lev()

proc 구조체 안에 있는 priority를 Return
```
HIGHEST = 0
MIDDLE = 1
LOWEST = 2
STRIDE = 3
```

### set_cpu_portion(portion)

```
if(allocated + portion > 100) //이미 할당된 점유율(allocated)와 새로 할당할 점유율(portion)의 합이 100이 넘으면 실패
  return -1
```
기존 mlfq Queue에 들어있다면 Queue에서 제거를 해준 후
```
p->stride = TICKET/portion
p->priority = STRIDE
p->portion = portion
allocated += portion
```
등 stride를 위한 변수들을 저장해준다.

# analysis 

주어진 test 프로그램을 통해
stride 20 3개, stride 5 3개 mlfq(non lev cnt) 4개를 이용한 테스트 결과


```
10회 평균
stride 20 cnt 24만
stride 5 avg cnt 약 5만 5천
mlfq avg cnt 약 12만
(특정 proc에서 cnt 개수가 심히 낮거나 높은 것을 제외한 절사평균 결과)
```
stride를 비교한 경우 점유율 20%를 가진 process가 5%를 가진 프로세스 보다 약 4배정도 높은 cnt를 기록한 것을 확인할 수 있다.

mlfq 같은 경우는 4개의 process가 등록되어 전체 20%를 4개로 나뉘어 가지므로 한 process당 5%의 점유율을 가지고 있다고 생각할 수 있다.

따라서 stride 5와 비슷한 결과를 나타내야 하지만 mlfq의 경우 time quantum이 넘지 않으면 yield되지 않도록 프로그래밍 해놨기 때문에
 
한번 schedule되면 평균 2.3tick((1+2+4)/3)을 실행한다고 생각할 수 있다.

따라서 mlfq같은 경우는stride 5의 약 2.3배의 가까운 cnt가 기록된 것으로 확인된다.