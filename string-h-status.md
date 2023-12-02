string.h provides all symbols required by C11/C17.

`strcoll`() and `strxfrm`() do not respect the configured locale or character set.

string.h provides these functions required by SuSv4:

* `memccpy`
* `stpcpy`
* `stpncpy`
* `strdup`
* `strerror_r`
* `strndup`
* `strnlen`
* `strtok_r`

string.h does not provide these functions required by SuSv4:

* `strcoll_l`
* `strerror_l`
* `strsignal`
* `strxfrm_l`