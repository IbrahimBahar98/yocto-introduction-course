# Homework 1 Notes — Cross-Compiled C Application and Shared Library

## 1. Environment & Toolchain Used

- **Host OS / Kernel:** Ubuntu 26.04.1 LTS (`x86_64 GNU/Linux`, kernel `7.0.0-1020-azure`)
- **Cross-Compiler Prefix:** `CROSS_COMPILE=aarch64-linux-gnu-`
- **Compiler:** `aarch64-linux-gnu-gcc (Ubuntu 15.2.0-16ubuntu1) 15.2.0`
- **Binutils (`readelf`):** `GNU readelf (GNU Binutils for Ubuntu) 2.46`
- **Build Tool:** `GNU Make 4.4.1`
- **Architecture Check Tool:** `file-5.46`

## 2. Build & Verification Commands

The complete, clean build log is in [`build.log`](build.log), captured verbatim with:

```bash
export CROSS_COMPILE=aarch64-linux-gnu-

{
    printf 'CROSS_COMPILE=%s\n' "$CROSS_COMPILE"
    "${CROSS_COMPILE}gcc" --version &&
    make clean &&
    make
} 2>&1 | tee build.log
build_status=${PIPESTATUS[0]}
printf 'Build exit status: %d\n' "$build_status" | tee -a build.log
```

The plain-text, ordered CLI verification command list for automated host-side verification is provided in [`commands.txt`](commands.txt).

## 3. Runtime Dynamic-Loader Choice (`$ORIGIN`)

I chose an **`$ORIGIN`-based runtime search path** via `-Wl,-rpath,'$$ORIGIN'` in `Makefile` (`LDFLAGS := -Wl,-rpath,'$$ORIGIN'`), which embeds the following dynamic tag into `hello`:

```text
0x000000000000001d (RUNPATH)            Library runpath: [$ORIGIN]
```

**Why `$ORIGIN` instead of `LD_LIBRARY_PATH`:**
- When `hello` and `libmessage.so` are copied together into any directory on an AArch64 target, the dynamic linker (`/lib/ld-linux-aarch64.so.1`) expands `$ORIGIN` at runtime to the directory containing `hello` itself.
- No host-specific absolute path is baked into the binary, so the pair of files is completely relocatable across machines and directories.
- Users can execute `./hello` directly without remembering to export `LD_LIBRARY_PATH=.` on every run, while `DT_RUNPATH` still allows overriding with `LD_LIBRARY_PATH` if needed during debugging.
- `libmessage.so` is also linked with `-Wl,-soname,libmessage.so` so that `hello`'s `DT_NEEDED` entry cleanly records `libmessage.so`.

## 4. Answers to Checkpoint Questions

### Checkpoint 2 — Position-Independent Code (`-fPIC`)
> **Which compiler option produces position-independent code, and why is it used for shared-library objects?**

- **Option:** `-fPIC` (Position-Independent Code).
- **Why it is required:** A shared library (`.so`) cannot assume a fixed load address in virtual memory—different processes map it at different virtual addresses (and ASLR randomizes addresses on every run). Compiling `message.c` with `-fPIC` instructs GCC to access global data and external functions via PC-relative addressing and the Global Offset Table (GOT) / Procedure Linkage Table (PLT) instead of absolute addresses. This allows the kernel to share a single read-only copy of the library's `.text` pages across processes without patching code relocations at load time.

### Checkpoint 3 — Cross-Compilation vs. Host Execution
> **Why does successfully compiling on your Linux PC not imply that the resulting program can run on that PC?**

- Compiling and linking succeed on an `x86_64` host because the cross-toolchain (`aarch64-linux-gnu-gcc` and `aarch64-linux-gnu-ld`) is itself compiled to run on `x86_64`, while targeting the **AArch64 (64-bit ARM)** ISA, ABI, and sysroot.
- The resulting binaries contain AArch64 machine instructions and request the AArch64 dynamic linker (`/lib/ld-linux-aarch64.so.1`). An `x86_64` CPU cannot natively execute AArch64 instructions, and the host lacks a native AArch64 dynamic loader/runtime, so running `./hello` directly on the `x86_64` host fails (typically with `Exec format error`) unless explicitly run under an emulator.

#### Architecture Verification (`file`)
Full output saved in [`file-output.txt`](file-output.txt):

```text
$ file hello libmessage.so
hello:         ELF 64-bit LSB pie executable, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-aarch64.so.1, BuildID[sha1]=b71df8dba839e74f27c9d8714d45b0d406428d1c, for GNU/Linux 3.7.0, not stripped
libmessage.so: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically linked, BuildID[sha1]=4585cb711a405dba4ea9dba5afd1e3b7061b0895, not stripped
```

### Checkpoint 4 — Dynamic Linkage Inspection (`readelf`)
Full output saved in [`readelf-output.txt`](readelf-output.txt).

1. **Which `NEEDED` entry in `hello` records its dependency on your library?**
   From `aarch64-linux-gnu-readelf -d hello`:
   ```text
   0x0000000000000001 (NEEDED)             Shared library: [libmessage.so]
   ```

2. **Where is `print_message` undefined, and where is it defined?**
   - **Undefined in `hello`** (`aarch64-linux-gnu-readelf --dyn-syms -W hello`):
     ```text
     6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message
     ```
   - **Defined in `libmessage.so`** (`aarch64-linux-gnu-readelf --dyn-syms -W libmessage.so`):
     ```text
     8: 0000000000000620    12 FUNC    GLOBAL DEFAULT   11 print_message
     ```
     (Section `11` is `.text`, `FUNC GLOBAL DEFAULT`, 12 bytes.)

3. **Which library supplies the C output routine used by `message.c`?**
   - **`libc.so.6`** (GNU C Library / glibc).
   - `aarch64-linux-gnu-readelf -d libmessage.so` lists `NEEDED: [libc.so.6]`, and `aarch64-linux-gnu-readelf --dyn-syms -W libmessage.so` shows `puts` as an undefined dynamic symbol resolved from glibc:
     ```text
     6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND puts@GLIBC_2.17 (2)
     ```

4. **How will the runtime dynamic loader find `libmessage.so` after the two files are copied to another machine?**
   - `aarch64-linux-gnu-readelf -l -W hello` shows the ELF program interpreter `/lib/ld-linux-aarch64.so.1`.
   - `aarch64-linux-gnu-readelf -d hello` shows `0x000000000000001d (RUNPATH) Library runpath: [$ORIGIN]`.
   - When both `hello` and `libmessage.so` reside in the same directory on the target system, `/lib/ld-linux-aarch64.so.1` expands `$ORIGIN` to `hello`'s directory and loads `libmessage.so` from there automatically.

## 5. Problems Solved

- **Escaping `$ORIGIN` in `Makefile`:** In GNU Make, a single `$` starts a Make variable reference (`$O`), and in the shell, double quotes expand `$ORIGIN` as an empty shell variable. Writing `LDFLAGS := -Wl,-rpath,'$$ORIGIN'` escapes `$` for Make (`$$` -> `$`) and quotes `$ORIGIN` for the shell so the literal token `$ORIGIN` reaches the linker and is stored in `DT_RUNPATH`.
- **Flexible toolchain selection (`CROSS_COMPILE`):** Using `CROSS_COMPILE ?= aarch64-linux-gnu-` lets `make` pick up any exported `CROSS_COMPILE` prefix (such as `aarch64-linux-` for a Bootlin toolchain) while defaulting to `aarch64-linux-gnu-` without hardcoding host `gcc`.
- **Avoiding host absolute paths and ensuring proper linkage:** Linked `hello` with `-L. -lmessage` (using `libmessage.so` only as a Make prerequisite and passing `$<` = `main.o` to `$(CC)`), and added `-Wl,-soname,libmessage.so` when linking the shared library so `hello` records `NEEDED [libmessage.so]` cleanly.

## 6. Optional: ARM64 Hardware Run (Checkpoint 5)

Skipped (no ARM64 hardware board attached for this submission). When running on a Raspberry Pi 4 or another 64-bit ARM Linux system with compatible glibc, copy both artifacts into the same directory and execute:

```bash
scp hello libmessage.so <user>@<target-ip>:/tmp/hello-shared/
ssh <user>@<target-ip> 'cd /tmp/hello-shared && ./hello'
```

Expected output:

```text
Hello from a shared library!
```
