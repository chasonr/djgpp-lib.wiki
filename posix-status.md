The Single Unix Specification, Version 4, requires these headers. Many provide no features that make sense for MS-DOS.

SuSv4 aims for compatibility with C99 and so does not specify some features found in C11/C17. Headers required by C11/C17 but not by SuSv4 are so noted below.

C11/C17 headers provided by djgpp-lib:

* assert.h -- complete
* complex.h -- complete
* [[ctype.h|ctype-h-status]]
* [[errno.h|errno-h-status]]
* [[fenv.h|fenv-h-status]]
* [[float.h|float-h-status]]
* inttypes.h -- complete
* [[limits.h|limits-h-status]]
* [[locale.h|locale-h-status]]
* [[math.h|math-h-status]]
* [[setjmp.h|setjmp-h-status]]
* [[signal.h|signal-h-status]]
* stdint.h -- complete
* [[stdio.h|stdio-h-status]]
* [[stdlib.h|stdlib-h-status]]
* [[string.h|string-h-status]]
* [[time.h|time-h-status]]
* uchar.h (new to C11) -- complete
* [[wchar.h|wchar-h-status]]
* [[wctype.h|wctype-h-status]]

Headers provided by GCC:

* iso646.h
* stdalign.h (new to C11)
* stdarg.h
* stdbool.h
* stddef.h
* stdnoreturn.h (new to C11)
* tgmath.h

C11 headers not provided:

* stdatomic.h (new to C11) -- makes no sense for MS-DOS
* threads.h (new to C11) -- makes no sense for MS-DOS

SuSv4 headers provided by djgpp-lib:

* dirent.h
* dlfcn.h
* fcntl.h
* fnmatch.h
* ftw.h
* glob.h
* grp.h
* netinet/in.h
* pwd.h
* regex.h
* search.h
* strings.h
* sys/mman.h
* sys/resource.h
* sys/stat.h
* sys/statvfs.h
* sys/time.h
* sys/times.h
* sys/types.h
* sys/uio.h
* sys/utsname.h
* sys/wait.h
* termios.h
* unistd.h
* utime.h

SuSv4 headers not provided:

* aio.h
* arpa/inet.h
* cpio.h
* fmtmsg.h
* iconv.h
* langinfo.h
* libgen.h
* monetary.h
* mqueue.h
* ndbm.h
* netdb.h
* net/if.h
* netinet/tcp.h
* nl_types.h
* poll.h
* pthread.h
* sched.h
* semaphore.h
* spawn.h
* stropts.h
* sys/ipc.h
* syslog.h
* sys/msg.h
* sys/select.h
* sys/sem.h
* sys/shm.h
* sys/socket.h
* sys/un.h
* tar.h
* trace.h
* ulimit.h
* utmpx.h
* wordexp.h