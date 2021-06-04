# sync system call

## design overview

the write system call to always write data on the buffer cache

filewrite in wrtie system call

```
begin_op
modify data // in memory 상에서 modify
log_write // in memory 상에서 log write이 이루어지는 부분
end_op //실제로 data를 cache에서 log로 쓰는 부분
```
즉 end_op에서 commit하는 부분을 지우고 sync 함수를 통해서만 data를 disk에 write 할 수 있도록 변경한다.

## end_op

```
acquire(&log.lock)
log.outstanding -= 1
release(&log.lock)
```

## sync

implement the sync system call to flush all data in the buffer cache to the disk.

기존 end_op commit하는 부분을 이용해 구현한다.

##if buffer is full

If the in-memory log space(or buffer cache) lacks space to save modified blocks, xv6 must clean the log space by flushing the cached data.

in log_write 에서

(log.lh.n == LOGSIZE || log.lh.n == log.size -1)

인 경우 in-memory log space가 가득찼다고 볼 수 있다.

따라서 해당 케이스에 sync()를 실행해주어서 cache data 를 disk로 flush 해준다.