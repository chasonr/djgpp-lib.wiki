float.h defines all symbols required by C11/C17. SuSv4 imposes no requirements beyond those of C99.

float.h also declares four functions that change the rounding modes of the floating point unit and enable or disable hardware floating point exceptions. The functions in fenv.h are specified in C99, and will also work with the SSE unit if the CPU has one.