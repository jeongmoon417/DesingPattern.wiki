`singleton.exe : singletonMulFile.o singletonUser.o`
        `g++ -o singleton.exe singletonMulFile.o singletonUser.o`

`singletonMulFile.o : singletonMulFile.h singletonMulFile.cpp`
        `g++ -c -o singletonMulFile.o singletonMulFile.cpp`

`singletonUser.o : singletonUser.cpp`
        `g++ -o singletonUser.o singletonUser.cpp`

***
(오류 내용) <br/>

$ make
g++ -c -o singletonMulFile.o singletonMulFile.cpp
g++ -o singletonUser.o singletonUser.cpp
g++ -o singleton.exe singletonMulFile.o singletonUser.o
singletonUser.o: In function `mainCRTStartup':
/usr/src/debug/cygwin-2.9.0-3/winsup/cygwin/crt0.c:21: multiple definition of `mainCRTStartup'
/usr/lib/gcc/x86_64-pc-cygwin/6.4.0/../../../../lib/crt0.o:/usr/src/debug/cygwin-2.9.0-3/winsup/cygwin/crt0.c:21: first defined here
singletonUser.o: In function `mainCRTStartup':
/usr/src/debug/cygwin-2.9.0-3/winsup/cygwin/crt0.c:21: multiple definition of `WinMainCRTStartup'
/usr/lib/gcc/x86_64-pc-cygwin/6.4.0/../../../../lib/crt0.o:/usr/src/debug/cygwin-2.9.0-3/winsup/cygwin/crt0.c:21: first defined here
singletonUser.o:cygming-crtbegin.c:(.text+0x60): multiple definition of `__gcc_register_frame'
/usr/lib/gcc/x86_64-pc-cygwin/6.4.0/crtbegin.o:cygming-crtbegin.c:(.text+0x10): first defined here
singletonUser.o:cygming-crtbegin.c:(.text+0xd0): multiple definition of `__gcc_deregister_frame'
/usr/lib/gcc/x86_64-pc-cygwin/6.4.0/crtbegin.o:cygming-crtbegin.c:(.text+0x80): first defined here
singletonUser.o:singletonUser.cpp:(.text+0xe0): multiple definition of `singleton::singleton()'
singletonMulFile.o:singletonMulFile.cpp:(.text+0x0): first defined here
singletonUser.o:singletonUser.cpp:(.text+0xe0): multiple definition of `singleton::singleton()'
singletonMulFile.o:singletonMulFile.cpp:(.text+0x0): first defined here
singletonUser.o:singletonUser.cpp:(.text+0xf6): multiple definition of `singleton::getInstance()'
singletonMulFile.o:singletonMulFile.cpp:(.text+0x16): first defined here
singletonUser.o:singletonUser.cpp:(.text+0x13a): multiple definition of `singleton::getValue()'
singletonMulFile.o:singletonMulFile.cpp:(.text+0x5a): first defined here
singletonUser.o:singletonUser.cpp:(.text+0x14a): multiple definition of `singleton::incValue()'
singletonMulFile.o:singletonMulFile.cpp:(.text+0x6a): first defined here
singletonUser.o:singletonUser.cpp:(.rdata+0x80): multiple definition of `.refptr._ZNSt8ios_base4InitD1Ev'
singletonMulFile.o:singletonMulFile.cpp:(.rdata$.refptr._ZNSt8ios_base4InitD1Ev[.refptr._ZNSt8ios_base4InitD1Ev]+0x0): first defined here
singletonUser.o:crt0.c:(.data+0x0): multiple definition of `__dso_handle'
/usr/lib/gcc/x86_64-pc-cygwin/6.4.0/crtbegin.o:cygming-crtbegin.c:(.data+0x0): first defined here
singletonUser.o:crt0.c:(.text+0x50): multiple definition of `.weak._Jv_RegisterClasses.__dso_handle'
/usr/lib/gcc/x86_64-pc-cygwin/6.4.0/crtbegin.o:cygming-crtbegin.c:(.text+0x0): first defined here
singletonUser.o:cygming-crtbegin.c:(.bss+0x0): multiple definition of `singleton::instance_'
singletonMulFile.o:singletonMulFile.cpp:(.bss+0x0): first defined here
singletonUser.o:singletonUser.cpp:(.rdata+0xb0): multiple definition of `.refptr.__dso_handle'
singletonMulFile.o:singletonMulFile.cpp:(.rdata$.refptr.__dso_handle[.refptr.__dso_handle]+0x0): first defined here
singletonUser.o:crt0.c:(.idata+0x1b0): multiple definition of `__imp__ZSt4cout'
singletonUser.o:crt0.c:(.idata+0x1b0): first defined here
/usr/lib/gcc/x86_64-pc-cygwin/6.4.0/crtbegin.o:cygming-crtbegin.c:(.text+0x73): undefined reference to `_Jv_RegisterClasses'
/usr/lib/gcc/x86_64-pc-cygwin/6.4.0/crtbegin.o:cygming-crtbegin.c:(.text+0x73): relocation truncated to fit: R_X86_64_PC32 against undefined symbol `_Jv_RegisterClasses'
collect2: error: ld returned 1 exit status
make: *** [Makefile:2: singleton.exe] 오류 1
