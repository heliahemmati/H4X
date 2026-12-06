# Workshop 4: getppid

Based on H4X commit `6082025bb1cdf2cd1e456594317b96f25a8384aa`. The `getppid` command prints the parent PID of the current shell.

Run `make qemu` with the H4X toolchain. In QEMU, run `ps` and `getppid`, then run `shell` and repeat both commands. Use `exit` to return to the original shell.

The recorded parent PID was 1 in the main shell, 2 in the nested shell, and 1 again after returning. See [QEMU output](qemu-output.txt) and the [call path](call-path.md).

The recorded build used macOS, QEMU 11.1.4 and GCC 16.2.0. With this GCC, use `CROSS=riscv64-elf-` and append `-std=gnu17` to the Makefile's CFLAGS, since H4X defines its own bool type.
