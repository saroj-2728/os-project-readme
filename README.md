# Operating Systems Project – xv6-riscv

## Step 1: Repository Selection and Access
We selected the official **MIT xv6-riscv** repository ([mit-pdos/xv6-riscv](https://github.com/mit-pdos/xv6-riscv)) as our base operating system.  
xv6 is a simple Unix-like teaching operating system developed at MIT for educational purposes.  
The **RISC-V** version was chosen because it is the actively maintained version and provides better learning opportunities with modern architecture.

📸 Screenshot: Forked GitHub Repository  
![Forked Repository](./images/step1_repo.png)

---

## Step 2: Repository Cloning
After forking the MIT xv6-riscv repository to our GitHub account  
➡️ [saroj-2728/xv6-riscv](https://github.com/saroj-2728/xv6-riscv),  
we cloned it to our local EndeavourOS system. This creates a local working copy where we can build the operating system and implement our modifications.

**Clone Command:**
```bash
git clone https://github.com/saroj-2728/xv6-riscv.git
cd xv6-riscv
```

Local clone path:
```bash
/home/saroj/Code-Playground/College/xv6-riscv
```

📸 Screenshot: Forked GitHub Repository  
![Forked Repository](./images/step2_clone.png)

## Step 3: Build Environment Setup

To compile and run xv6-riscv, we need specific development tools:
- RISC-V GCC cross-compiler (`riscv64-linux-gnu-gcc`)
- QEMU RISC-V system emulator (`qemu-system-riscv64`)
- Make build system

We verified the presence of these tools and installed any missing components using the **pacman** package manager on EndeavourOS.

**Commands executed:**
```bash
riscv64-linux-gnu-gcc --version
qemu-system-riscv64 --version
make --version
```

📸 Screenshot: Checking installed build tools  
![Build Tools Check](./images/setup/build-tools-check.png)


## Step 4: Initial Build and Testing

With all required tools installed (RISC-V GCC 15.1.0, QEMU 10.0.3, Make 4.4.1), we performed the first compilation of the xv6-riscv operating system.  
This establishes our working baseline before implementing any modifications

**Commands executed:**
```bash
make clean
make
make qemu
```

**Build Environment:**
```bash
RISC-V GCC: 15.1.0
QEMU: 10.0.3
Make: 4.4.1
Host OS: EndeavourOS x86_64
```

📸 Screenshot: Tool Versions  
![Tool Versions](./images/setup/build-tools-check.png)

### Build Process

📸 Screenshot: Cleaning previous build (`make clean`)  
![Make Clean](./images/build/make-clean.png)

📸 Screenshot: Building xv6 (`make`)  
![Make Build](./images/build/make-build.png)

### Running xv6 in QEMU

📸 Screenshot: Launching QEMU (`make qemu`)  
![QEMU Launch](./images/build/qemu-launch.png)

📸 Screenshot: xv6 Kernel Running in QEMU  
![xv6 First Run](./images/build/xv6-first-run.png)


## Step 5: System Exploration and Source Code Overview

We successfully tested the baseline xv6-riscv system functionality.  
The operating system boots with multiple hardware threads (harts) and provides a functional shell environment with basic Unix-like commands.

### Observed Functionality
- Multi-hart boot process (hart 1, hart 2 starting)  
- Working shell with built-in commands: `ls`, `cat`, `echo`, `mkdir`, `rm`, etc.  
- File system with README and various utilities  
- Standard Unix-like directory structure (`.`, `..`)


### Commands Executed

- In the xv6 shell that's currently running:
```bash
cat README
echo "Testing xv6 functionality"
ls -l
```
- Press Ctrl+A, then press X (this exits QEMU)

- Back in the host terminal, explore the source code structure:
```
ls -la
ls kernel/
ls user/
```

📸 Screenshot: Executed shell commands in xv6  
![xv6 Shell Commands](./images/exploration/xv6-shell-commands.png)

📸 Screenshot: Another example of executed shell commands  
![xv6 Shell Commands 2](./images/exploration/xv6-shell-commands-2.png)

📸 Screenshot: Source code directory structure  
![Source Code Structure](./images/exploration/source-structure.png)


## Step 6: Source Code Architecture Analysis

We analyzed the xv6-riscv source code structure to identify modification opportunities aligned with our OS syllabus requirements.

### Key Components Identified
- `kernel/`: Core OS kernel code (process management, memory, file system)  
- `user/`: User-space programs and utilities  
- `Makefile`: Build configuration and targets  

### Syllabus Alignment Opportunities
- **Process Management**: `proc.c`, `sched.c`  
- **System Calls**: `syscall.h`, `syscall.c`  
- **Memory Management**: `vm.c`, `kalloc.c`  
- **File System**: `fs.c`, `file.c`  

### Commands Executed

**Explore the main directories and key files:**
```bash
cd /home/saroj/Code-Playground/College/xv6-riscv

# Check the main structure
ls -la

# Look at kernel source files
ls kernel/ | head -20

# Look at user programs
ls user/ | head -20

# Check the Makefile to understand build process
head -30 Makefile

# Look at key kernel files related to syllabus topics
ls kernel/ | grep -E "(proc|sched|vm|fs|trap|syscall)"
```

**Inspect system call definitions:**
```
grep -n "SYS_" kernel/syscall.h
```

---


### Screenshots of Source Code Analysis

📸 Screenshot: Listing root and kernel directories (`ls -la` and `ls kernel`)  
![Root and Kernel Directories](./images/analysis/ls-root-kernel.png)

📸 Screenshot: Listing user directory and inspecting Makefile (`ls user` and `head -30 Makefile`)  
![User Directory and Makefile](./images/analysis/ls-user-makefile.png)

📸 Screenshot: Key kernel files and system calls (`ls kernel/ | grep -E "(proc|sched|vm|fs|trap|syscall)"` and `grep -n "SYS_" kernel/syscall.h`)  
![Kernel Key Files and System Calls](./images/analysis/kernel-files-syscalls.png)


## Step 7: System Call Implementation - proccount()

Before implementing our custom system call, we analyzed the existing process management structure and system call patterns in xv6-riscv.

### Implementation Plan
- **System Call:** `proccount()` – Returns number of active processes  
- **System Call Number:** 22 (`SYS_proccount`)  
- **Implementation Pattern:** Follows existing `sys_uptime()` pattern  
- **Functionality:** Accesses kernel process table to count active processes  

### Files to Modify
1. `kernel/syscall.h` – Add `SYS_proccount` definition  
2. `kernel/syscall.c` – Register system call in dispatch table  
3. `kernel/sysproc.c` – Implement `sys_proccount()` function  
4. `user/user.h` & `user/usys.pl` – User-space interface  


### Commands Executed

**Examine the process table structure:**
```bash
cd /home/saroj/Code-Playground/College/xv6-riscv

# Look at process structure and how processes are stored
grep -A 10 -B 5 "struct proc" kernel/proc.h

# See how processes are managed
grep -A 5 -B 5 "NPROC" kernel/param.h
```

**Examine the process table structure:**
```bash
# Look at how sys_uptime is implemented (we'll copy this pattern)
grep -A 15 "sys_uptime" kernel/sysproc.c

# Check the system call table
grep -A 25 "static uint64" kernel/syscall.c
```


---

### Screenshots of Analysis

📸 Screenshot: Examining process structure (`struct proc` in `kernel/proc.h`)  
![Process Structure](./images/implementation/process-structure.png)

📸 Screenshot: Checking process limits and `sys_uptime` implementation (`kernel/param.h` & `kernel/sysproc.c`)  
![System Call Pattern](./images/implementation/syscall-pattern.png)

📸 Screenshot: Inspecting system call table (`kernel/syscall.c`)  
![System Call Table](./images/implementation/syscall-table.png)

---


## Step 8: Kernel Implementation - proccount() System Call

We implemented the kernel-side functionality for the `proccount()` system call.  
The implementation follows xv6 conventions for **safe process table access**.

### Implementation Details
- Added `SYS_proccount = 22` in `kernel/syscall.h`  
- Implemented `sys_proccount()` in `kernel/sysproc.c`  
- Iterates safely through the process table using proper locking  
- Returns count of all non-`UNUSED` processes  

---

### Screenshots

📸 Screenshot: Added system call number in `kernel/syscall.h`  
![Syscall Header Changes](./images/implementation/syscall-h-changes.png)

📸 Screenshot: Implemented `sys_proccount()` function in `kernel/sysproc.c`  
![Sysproc Function Changes](./images/implementation/sysproc-c-changes.png)


## Step 9: System Call Registration

Registered the `proccount` system call in the kernel's dispatch table to make it callable from user-space programs.

### Changes Made
- Added `sys_proccount` to the `syscalls[]` dispatch table in `kernel/syscall.c`  
- Kernel-side implementation is now complete and linkable  

---

### Screenshot

📸 Screenshot: System call registration in `kernel/syscall.c`  
![System Call Registration](./images/implementation/syscall-registration.png)



## Step 10: User-Space Interface Implementation

Created the user-space interface to allow user programs to call our `proccount()` system call.

### User-Space Components
- Added `proccount()` declaration in `user/user.h`  
- Added system call stub generation in `user/usys.pl`  
- Complete interface bridge between user programs and kernel  

---

### Screenshots

📸 Screenshot: Declaration in `user/user.h`  
![User Header Declaration](./images/implementation/user-h-changes.png)

📸 Screenshot: System call stub in `user/usys.pl`  
![Usys.pl Entry](./images/implementation/usys-pl-changes.png)


## Step 11: Test Program Implementation and Verification

Created a comprehensive test program to verify our `proccount()` system call functionality and demonstrate its correct operation.

### Test Program Features
- Simple interface demonstrating system call usage  
- Multiple calls to verify consistency  
- Clear output showing process count  
- Validates complete implementation from user-space to kernel  

### Commands Executed

**Clean and rebuild the project:**
```bash
make clean
make qemu
```

```
# When QEMU boots, execute:
proccount
```

---

### Screenshots

📸 Screenshot: Test program (`proccount.c`)  
![Test Program](./images/implementation/proccount-c.png)

📸 Screenshot: Updated Makefile to include test program  
![Makefile Update](./images/implementation/makefile-update.png)

📸 Screenshot: Successful build and test execution in QEMU  
![Test Execution Results](./images/implementation/qemu-test-results.png)


## Step 12: Final Implementation and Testing

Finalized the `proccount()` system call with a clean, simple test program that demonstrates the core functionality without unnecessary complexity.

### Final Implementation Summary
- ✅ System call successfully implemented and working  
- ✅ Clean, professional test program  
- ✅ Consistent results demonstrating reliability  
- ✅ Complete end-to-end functionality from user-space to kernel  
- ✅ Learning objective achieved: Understanding system call implementation in xv6 

### Commands Executed

**Clean and rebuild the project:**
```bash
make clean
make qemu
```

```
# When QEMU boots, execute:
proccount
```

---

### Screenshots

📸 Screenshot: Final test program code  
![Clean Test Program](./images/final/clean-test-program.png)

📸 Screenshot: Test output showing correct and consistent results  
![Final Test Results](./images/final/final-test-output.png)


## Conclusion and Learning Outcomes

### 6.1 Project Summary
This project successfully implemented a custom system call `proccount()` in the xv6 operating system, demonstrating a complete understanding of the system call mechanism from user-space to kernel-space.  

The implementation involved:  
- **Kernel-side implementation:** Created `sys_proccount()` function in `kernel/sysproc.c`  
- **System call registration:** Added proper dispatch table entries  
- **User-space interface:** Implemented user-level function and stub generation  
- **Testing and validation:** Created comprehensive test programs to verify functionality  

---

### 6.2 Technical Achievements

✅ **Complete System Call Pipeline:**  
- System call number assignment (`SYS_proccount = 22`)  
- Kernel function implementation with proper process table iteration  
- Thread-safe implementation using spinlock acquire/release  
- User-space interface generation via `usys.pl`  
- Successful compilation and execution in xv6 environment  

✅ **Code Quality and Safety:**  
- Proper locking mechanisms to prevent race conditions  
- Clean code structure following xv6 conventions  
- Comprehensive commenting for maintainability  
- Error-free compilation and execution  

---

### 6.3 Learning Outcomes

**Understanding of Operating System Internals:**  
- Process table structure and management in xv6  
- System call dispatch mechanism and kernel entry points  
- Memory management and kernel-user space transitions  
- Process state management (UNUSED, RUNNING, SLEEPING, etc.)  

**Practical Systems Programming Skills:**  
- Low-level C programming in kernel environment  
- Cross-compilation toolchain usage (RISC-V)  
- Makefile modification and build system understanding  
- Debugging and troubleshooting in embedded environments  

**Software Development Best Practices:**  
- Version control awareness (commenting changes with author/date)  
- Incremental development and testing methodology  
- Code documentation and professional presentation  

---

### 6.4 Challenges Overcome
- **Process Table Access:** Initially encountered compilation errors with direct `proc` array access, resolved by using proper indexing method  
- **System Call Registration:** Located correct placement for dispatch table entries  
- **Build System Integration:** Successfully modified Makefile `UPROGS` section with proper syntax  
- **Testing Methodology:** Developed simple, effective test programs within xv6 limitations  

---

### 6.5 Future Enhancements
- Process state filtering (count only RUNNING processes)  
- Process information details (PID, names, states)  
- Performance optimization for large process tables  
- Additional system calls for comprehensive process management  

---

### 6.6 Final Reflection
This project provided invaluable hands-on experience with operating system internals, particularly the critical interface between user applications and kernel services.  
The implementation of `proccount()` demonstrates mastery of:  
- Kernel programming concepts  
- System call architecture understanding  
- Safe concurrent programming practices  
- Systems-level debugging and testing  

The successful completion of this project confirms a solid foundation in operating systems concepts and practical systems programming skills essential for advanced computer systems development.

---

### Screenshots

📸 Screenshot: Clean test output demonstrating `proccount()` functionality  
![Clean Test Output](./images/final/clean-output.png)

📸 Screenshot: Files changed during the implementation  
![Changed Files](./images/final/changed-files.png)
