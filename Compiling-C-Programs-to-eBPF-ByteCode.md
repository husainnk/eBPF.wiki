
Compilation with Clang
``` 
clang -target bpf -Wall -O2 -c my_bpf_program.c -o my_bpf_objfile.o
```

To view the eBPF readable code
```
llvm-objdump -d  my_bpf_objfile.o
```
src: [https://qmonnet.github.io/whirl-offload/2020/04/12/llvm-ebpf-asm/](https://qmonnet.github.io/whirl-offload/2020/04/12/llvm-ebpf-asm/)

## Using Samples in Kernel Src

Clone the kernel and switch to v4.9
```
git clone https://github.com/torvalds/linux.git
git checkout v4.9
```
Install the headers
```
make headers_install
```

```
make defconfig
cd samples/bpf
```

Add this to Makefile
```
always += test_bpf.o
```

Build the samples
```
make
llvm-objdump-12 --arch-name=bpf -S test_bpf.o
````

Sample output
```

test_bpf.o:	file format elf64-bpf


Disassembly of section .text:

0000000000000000 <bpf_prog>:
warning: failed to compute relocation: Unknown, Invalid data was encountered while parsing the file
       0:	b7 01 00 00 0a 00 00 00	r1 = 10
       1:	6b 1a fc ff 00 00 00 00	*(u16 *)(r10 - 4) = r1
       2:	b7 01 00 00 72 6c 64 21	r1 = 560229490
       3:	63 1a f8 ff 00 00 00 00	*(u32 *)(r10 - 8) = r1
       4:	18 01 00 00 48 65 6c 6c 00 00 00 00 6f 20 57 6f	r1 = 8022916924116329800 ll
       6:	7b 1a f0 ff 00 00 00 00	*(u64 *)(r10 - 16) = r1
       7:	bf a1 00 00 00 00 00 00	r1 = r10
       8:	07 01 00 00 f0 ff ff ff	r1 += -16
       9:	b7 02 00 00 0e 00 00 00	r2 = 14
      10:	85 00 00 00 06 00 00 00	call 6
      11:	b7 00 00 00 00 00 00 00	r0 = 0
      12:	95 00 00 00 00 00 00 00	exit

```
### Loader Program

1) Get this value attr.kern_version from 
`usr/include/linux/version.h`
`#define LINUX_VERSION_CODE 264448`

2) Get pattr.config 
```
echo 'p:myprobe do_sys_open' >> /sys/kernel/debug/tracing/kprobe_events
cat /sys/kernel/tracing/events/kprobes/myprobe/id
```

Before launching the loader, open the following file in a separate terminal
`sudo cat /sys/kernel/debug/tracing/trace_pipe`


Program
```
#define _GNU_SOURCE
    #include <unistd.h>
    #include <string.h>
    #include <sys/syscall.h>
    #include <stdlib.h>
    #include <stdio.h>
    #include <sys/stat.h>
    #include <fcntl.h>
    #include <linux/bpf.h>
    #include <linux/version.h>
    #include <linux/perf_event.h>
    #include <linux/hw_breakpoint.h>
    #include <errno.h>


    int main()
    {
        int bfd;
        unsigned char buf[1024] = {};
        struct bpf_insn *insn;
        union bpf_attr attr = {};
        unsigned char log_buf[4096] = {};
        int ret;
        int efd;
        int pfd;
        int n;
        int i;
        struct perf_event_attr pattr = {};

        bfd = open("./test_bpf", O_RDONLY);
        if (bfd < 0)
        {
            printf("open eBPF program error: %s\n", strerror(errno));
            exit(-1);
        }

        n = read(bfd, buf, 1024);
        for (i = 0; i < n; ++i)
        {
            printf("%02x ", buf[i]);
            if (i % 8 == 0)
                printf("\n");
        }
        close(bfd);

        insn = (struct bpf_insn*)buf;
        attr.prog_type = BPF_PROG_TYPE_KPROBE;
        attr.insns = (unsigned long)insn;
        attr.insn_cnt = n / sizeof(struct bpf_insn);
        attr.license = (unsigned long)"GPL";
        attr.log_size = sizeof(log_buf);
        attr.log_buf = (unsigned long)log_buf;
        attr.log_level = 1;
        attr.kern_version = 264656;                  
        pfd = syscall(SYS_bpf, BPF_PROG_LOAD, &attr, sizeof(attr));
        if (pfd < 0)
        {
            printf("bpf syscall error: %s\n", strerror(errno));
            printf("log_buf = %s\n", log_buf);
            exit(-1);
        }

        pattr.type = PERF_TYPE_TRACEPOINT;
        pattr.sample_type = PERF_SAMPLE_RAW;
        pattr.sample_period = 1;
        pattr.wakeup_events = 1;
        pattr.config = 1254;
        pattr.size = sizeof(pattr);
        efd = syscall(SYS_perf_event_open, &pattr, -1, 0, -1, 0);
        if (efd < 0)
        {
            printf("perf_event_open error: %s\n", strerror(errno));
            exit(-1);
        }

        ret = ioctl(efd, PERF_EVENT_IOC_ENABLE, 0);
        if (ret < 0)
        {
            printf("PERF_EVENT_IOC_ENABLE error: %s\n", strerror(errno));
            exit(-1);
        }

        ret = ioctl(efd, PERF_EVENT_IOC_SET_BPF, pfd);
        if (ret < 0)
        {
            printf("PERF_EVENT_IOC_SET_BPF error: %s\n", strerror(errno));
            exit(-1);
        }
        while(1);
    }
```