### Bug 1: incorrect tracking of 32-bit bounds for the simulation of and/or/xor bitops

Writeup: https://www.graplsecurity.com/post/kernel-pwning-with-ebpf-a-love-story

Fix:
https://git.kernel.org/pub/scm/linux/kernel/git/bpf/bpf.git/commit/?id=049c4e13714ecbca567b4d5f6d563f05d431c80e

Affected Functions
```
kernel/bpf/verifier.c
scalar32_min_max_and
scalar32_min_max_or
scalar32_min_max_xor
```

Fix available in lkl library: No

### Bug 2

Writeup:
https://pentera.io/blog/the-good-bad-and-compromisable-aspects-of-linux-ebpf/

https://github.com/PenteraIO/CVE-2022-23222-POC

CVE-2022-23222

Fix:

Affected Functions
```
kernel/bpf/verifier.c

```