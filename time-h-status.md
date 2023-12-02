time.h provides all symbols required by C11/C17.

SuSv4 indicates `struct timespec` as an extension. It is an extension to C99, but is included in C11. time.h provides this structure.

time.h provides the following symbols required by SuSv4:

* `pid_t`
* `asctime_r`
* `ctime_r`
* `gmtime_r`
* `localtime_r`
* `tzset`
* `tzname`

time.h does not provide the following symbols required by SuSv4:

* `clockid_t`
* `timer_t`
* `locale_t`
* `sigevent`
* `itimerspec`
* `CLOCK_MONOTONIC`
* `CLOCK_PROCESS_CPUTIME_ID`
* `CLOCK_REALTIME`
* `CLOCK_THREAD_CPUTIME_ID`
* `TIMER_ABSTIME`
* `getdate_err`
* `clock_getcpuclockid`
* `clock_getres`
* `clock_gettime`
* `clock_nanosleep`
* `clock_settime`
* `getdate`
* `nanosleep`
* `strftime_l`
* `strptime`
* `timer_create`
* `timer_delete`
* `timer_getoverrun`
* `timer_gettime`
* `timer_settime`
* `daylight`
* `timezone`