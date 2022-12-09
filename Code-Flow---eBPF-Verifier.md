```bpf_check()``` -> Entry point to the kernel

```do_check()```  -> Actual verification routine


Some basic checks in initial verifier commit.

```
check_reg_arg()
check_stack_write()
check_stack_read()
check_map_access()
check_ctx_access()
check_mem_access()
check_xadd()
check_stack_boundary()
check_func_arg()
check_call()
check_alu_op()
check_cond_jmp_op()
check_ld_imm()
```

ALU OPS verification

/* check validity of 32-bit and 64-bit arithmetic operations */
static int check_alu_op(struct bpf_verifier_env *env, struct bpf_insn *insn)