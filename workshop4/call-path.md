# getppid in H4X

```mermaid
flowchart TD
    A["Shell command in user/sh.c"] --> B["getppid() in user/ulib.c"]
    B --> C["usyscall puts 24 in a7 and executes ecall"]
    C --> D["uservec saves the registers in the trapframe"]
    D --> E["usertrap advances saved sepc by 4 and calls syscall"]
    E --> F["syscall uses saved a7 to select sys_getppid"]
    F --> G["sys_getppid reads myproc()->parent_pid"]
    G --> H["syscall stores the result in trapframe a0"]
    H --> I["usertrapret and userret restore user state"]
    I -->|"sret"| J["Wrapper returns a0 and shell prints the parent PID"]
```
