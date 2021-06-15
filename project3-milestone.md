# sync system call

## design overview

the write system call to always write data on the buffer cache

filewrite in wrtie system call

```c
begin_op
modify data // in memory 상에서 modify
log_write // in memory 상에서 log write이 이루어지는 부분
end_op //실제로 data를 cache에서 log로 쓰는 부분
```

## begin_op

```c
if(log.lh.n+ MAXOPBLOCKS > (LOGSIZE-1)){
    release(&log.lock);
    sync();
    acquire(&log.lock);
}
```
로그가 가득 찰 것 같은 경우 sync를 통해 실제 데이터블럭에도 데이터를 써주고 로그 버퍼를 비워준다.

## commit
```c
write_log();
write_head();
```
commit에서는 crash recovery를 위해 로그만 먼저 실제 디스크에 적어준다.

## end_op

```c
if(do_commit){
...
  commit();
  if(log.lh.n == (LOGSIZE-1))
    sync();
...
}
```
end_op에서는 commit을 통해 로그데이터만 디스크에 써준다.

## sync

implement the sync system call to flush all data in the buffer cache to the disk.

```c
install_trans();
log.lh.n = 0;
write_head();
```
버퍼에 있는 데이터들을 실제 디스크에 적어준

## if buffer is full

If the in-memory log space(or buffer cache) lacks space to save modified blocks, xv6 must clean the log space by flushing the cached data.

in log_write 에서

log.lh.n == (LOGSIZE-1) 인 경우 in-memory log space가 가득찼다고 볼 수 있다.

따라서 해당 케이스에 commit과 sync를 실행해주어서 cache data 를 disk로 flush 해준다.

# milestone 2

## inode & dinode

dinode : on-disk data structure

inode : in-memory data structure

```c
struct dinode {

...

uint addrs[NDIRECT +1]

...
}

struct inode{

...

uint addrs[NDIRECT +1]

...
}
```
이 부분이 file system size 와 관련이 있는 부분이므로 수정해야한다.

NDIRECT가 10개로 변경 --> addrs[NDIRECT +3] 으로 변경한다.

## FSSIZE

명세에서 주어진 FSSIZE 40000 으로 변경한다.

## some defined constants

```c
#define NDIRECT 10
#define NINDIRECT (BSIZE / sizeof(uint))  // 512/4 = 128
#define NDBLINDIRECT (NINDIRECT * NINDIRECT)  // 128*128
#define NTPLINDIRECT (NINDIRECT * NINDIRECT * NINDIRECT) // 128*128*128 
#define MAXFILE (NDIRECT + NINDIRECT + NDBLINDIRECT + NTPLINDIRECT) 
```

## bmap
...

case 1. NINDIRECT <= bn < NDBLINDIRECT

double indirect block mapping
```c
bn -= NINDIRECT;
	
	if(bn < NDBLINDIRECT){
		if((addr = ip->addrs[NDIRECT+1]) == 0)
			ip->addrs[NDIRECT+1] = addr = balloc(ip->dev);

		bp = bread(ip->dev, addr);
		a = (uint*)bp->data;
		if((addr = a[bn/NINDIRECT]) == 0){
			a[bn/NINDIRECT] = addr = balloc(ip->dev);
			log_write(bp);
		}
		brelse(bp);

		bp = bread(ip->dev, addr);
		a = (uint*)bp->data;
		if((addr = a[bn%NINDIRECT]) == 0){
			a[bn%NINDIRECT] = addr = balloc(ip->dev);
			log_write(bp);
		}
		brelse(bp);
		return addr;
	}
	bn -= NDBLINDIRECT;
```

case 2. NDBLINDIRECT <= bn < NTRIINDIRECT

tirple indirect block mapping


```c	
	if(bn < NTPLINDIRECT){
		if((addr = ip->addrs[NDIRECT+2]) == 0)
			ip->addrs[NDIRECT+2] = addr = balloc(ip->dev);

		bp = bread(ip->dev, addr);
		a = (uint*)bp->data;
		if((addr = a[bn/NDBLINDIRECT]) == 0){
			a[bn/NDBLINDIRECT] = addr = balloc(ip->dev);
			log_write(bp);
		}
		brelse(bp);

		bp = bread(ip->dev, addr);
		a = (uint*)bp->data;
		if((addr = a[(bn%NDBLINDIRECT)/NINDIRECT]) == 0){
			a[(bn%NDBLINDIRECT)/NINDIRECT] = addr = balloc(ip->dev);
			log_write(bp);
		}
		brelse(bp);

		bp = bread(ip->dev, addr);
		a = (uint*)bp->data;
		if((addr = a[(bn%NDBLINDIRECT) % NINDIRECT]) == 0){
			a[(bn%NDBLINDIRECT) % NINDIRECT] = addr = balloc(ip->dev);
			log_write(bp);
		}
		brelse(bp);
		return addr;
	}

```

case 5. NTRIINDIRECT <= bn

out of range

## itrunc

기존에 만들어진 direct mapping과 single indirect mapping 에 다음부분을 추가한다.

```c
//double indirect
if(ip->addrs[NDIRECT+1]){
  bp = bread(ip->dev, ip->addrs[NDIRECT+1]);
  a = (uint*)bp->data;
  for(i = 0; i < NINDIRECT; i++){
    if(a[i]){
      bp2 = bread(ip->dev, a[i]);
      a2 = (uint*)bp2->data;
      for(j = 0; j < NINDIRECT; j++){
	if(a2[j]){
	  bfree(ip->dev, a2[j]);
	  a2[j] = 0;
        }
      }
      brelse(bp2);
      bfree(ip->dev,a[i]);
      a[i] = 0;
    }
  }
  brelse(bp);
  bfree(ip->dev, ip->addrs[NDIRECT+1]);
  ip->addrs[NDIRECT+1] = 0;
}

//triple indirect
if(ip->addrs[NDIRECT+2]){
  bp = bread(ip->dev, ip->addrs[NDIRECT+2]);
  a = (uint*)bp->data;
  for(i = 0; i < NINDIRECT; i++){
    if(a[i]){
      bp2 = bread(ip->dev, a[i]);
      a2 = (uint*)bp2->data;
      for(j = 0; j < NINDIRECT; j++){
	if(a2[j]){
	  bp3 = bread(ip->dev, a2[j]);
	  a3 = (uint*)bp2->data;
	  for(k = 0; k<NINDIRECT; k++){
	    if(a3[k]){
	      bfree(ip->dev, a3[k]);
	      a3[k] = 0;
	    }
          }
      brelse(bp3);
      bfree(ip->dev, a2[j]);
      a2[j] = 0;
      }
    }
    brelse(bp2);
    bfree(ip->dev,a[i]);
    a[i] = 0;
    }
  }
  brelse(bp);
  bfree(ip->dev, ip->addrs[NDIRECT+2]);
  ip->addrs[NDIRECT+2] = 0;
}
```

# pread & pwrite

## pread

read system call 이 호출하는 fileread 함수를 살펴보면 

```c
if((r = readi(f->ip, addr, f->off, n)) > 0 )
  f->off += r;
```

이라는 부분을 확인할 수 있는데 f->off의 위치부터 읽기 시작하고 읽은값(r)만큼 f->off를 더해주는 것을 알 수 있다.

따라서 filepread 함수는 해당 부분을

```c
r = readi(f->ip, addr, off, n)
```

로 변경해주어 f->off 가 아닌 전달받은 off 값의 위치로 읽도록 하고, f->off값을 변경해주지 않는다.

## pwrite

read와 마찬가지로 write도 동일한 부분을 확인할 수 있다.

따라서 해당 부분을

```c
r = writei(f->ip, addr, off, n)
```

로 수정해준다.