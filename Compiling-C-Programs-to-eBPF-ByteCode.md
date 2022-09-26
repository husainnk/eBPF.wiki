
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
