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



and  If the in-memory log space(or buffer cache) lacks space to save modified blocks, xv6 must clean the log space by flushing the cached data.