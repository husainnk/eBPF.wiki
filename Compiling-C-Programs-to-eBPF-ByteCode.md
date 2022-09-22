
Compilation with Clang
``` 
clang -target bpf -Wall -O2 -c my_bpf_program.c -o my_bpf_objfile.o
```

To view the eBPF readable code
```
llvm-objdump -d  my_bpf_objfile.o
```
src: [https://qmonnet.github.io/whirl-offload/2020/04/12/llvm-ebpf-asm/](https://qmonnet.github.io/whirl-offload/2020/04/12/llvm-ebpf-asm/)