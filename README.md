# Sentinel Runtime Defense System

**Experimental Linux Runtime Security Research**

**Sentinel Runtime** explores process-level security enforcement across userspace and the Linux kernel. It investigates two approaches: **Seccomp User Notifications** for selective syscall interception and **eBPF-LSM** for kernel-side execution policy enforcement.

The project evolved from an earlier `ptrace`-based implementation toward more selective kernel-supported enforcement mechanisms. Its current repository contains two distinct research tracks:

- **M4.0:** Seccomp-BPF interception with a C engine and Python userspace supervisor.
- **M8.2:** Experimental eBPF-LSM execution enforcement and process-policy inheritance.

These tracks are separate implementations and should not be treated as one fully integrated security system.

> [!NOTE]
> **Project Status: Experimental Research**
> * **M4.0:** Seccomp user-notification implementation.
> * **M8.2:** eBPF-LSM execution-policy prototype.
> * **Focus:** Linux runtime security, syscall enforcement, process isolation and kernel policy mechanisms.
>
> This project is a research prototype, not a production-ready HIDS, NIDS or EDR platform.

## Architectural Evolution: Ptrace to Seccomp

Earlier iterations used `ptrace` to intercept process system calls. The M4 implementation moved toward **Seccomp User Notifications** (`SECCOMP_RET_USER_NOTIF`), allowing selected system calls to be forwarded to a userspace supervisor while other calls follow the filter's default action.

| Component | Legacy M3 (Ptrace) | M4 (Seccomp) |
| --- | --- | --- |
| Interception | Ptrace-based process tracing | Seccomp-BPF filtering |
| Enforcement | Userspace tracing and decisions | Kernel filter and userspace notification |
| Inspection | Process-level syscall monitoring | Selected syscall notifications |
| Policy engine | Python userspace analysis | Python userspace analysis |
| Performance | Earlier tracing implementation | Requires reproducible evaluation |

The M4 implementation also experiments with `SECCOMP_IOCTL_NOTIF_ADDFD` for file-descriptor mediation. Its race-safety properties have not been established, so it should not be considered a verified TOCTOU solution.

## Core Defense Capabilities

### 1. Selected `io_uring` Restrictions

* **Threat Vector:** Asynchronous I/O through `io_uring` can create visibility gaps for security tools relying exclusively on conventional syscall monitoring.
* **Defense Mechanism:** The M4 Seccomp-BPF filter denies the selected `io_uring_setup` and `io_uring_enter` system calls.
* **Current Scope:** These two operations are returned with `EPERM` by the filter.
* **Limitation:** This is a selected syscall restriction, not comprehensive protection against every asynchronous I/O or kernel-level evasion technique.

### 2. eBPF System Call Monitoring

* **Threat Vector:** Unauthorized use of the `bpf()` system call to load or manage eBPF objects.
* **Defense Mechanism:** M4 forwards `bpf()` notifications to the userspace supervisor, which currently denies the notified operation.
* **Current Scope:** The implementation detects and logs the notified `bpf()` request.
* **Limitation:** It does not implement comprehensive inspection of loaded BPF programs or prove protection against kernel-resident malware.

### 3. Experimental File Descriptor Mediation

* **Threat Vector:** File-path handling and file-descriptor mediation can expose processes to race conditions.
* **Defense Mechanism:** M4 contains an experimental path that reads a target process's path argument, attempts to open the file in the supervisor, and uses `SECCOMP_IOCTL_NOTIF_ADDFD` to inject a descriptor.
* **Current Scope:** A prototype of supervisor-mediated file-descriptor injection.
* **Limitation:** The implementation has not established race-free path resolution or safe replacement of the target process's original `openat()` operation.

### 4. Process Execution Enforcement

* **Threat Vector:** Restricted processes attempting to execute blocked programs.
* **Defense Mechanism:** M8.2 uses the `lsm/bprm_check_security` hook to check whether a process is restricted and whether the executable's inode is present in the blocklist.
* **Current Scope:** Execution restrictions for marked processes using a BPF policy map and inode blocklist.
* **Limitation:** The current implementation focuses on execution checks rather than comprehensive file-system access control.

## eBPF-LSM Architecture: M8.2

The M8.2 implementation explores moving selected enforcement decisions into the kernel using eBPF-LSM and BPF maps.

| Mechanism | Implementation |
| --- | --- |
| Execution enforcement | `lsm/bprm_check_security` |
| Process policy | `sentinel_policy` BPF map |
| Executable blocklist | `sentinel_inodes` BPF map |
| Process inheritance | `tp_btf/sched_process_fork` |
| Process cleanup | `tp_btf/sched_process_exit` |
| Userspace management | libbpf-based loader |

### The Bloodline: Process-Policy Inheritance

The implementation uses the `sched_process_fork` tracepoint to propagate a restricted process's policy to its child.

When a restricted parent creates a child process, the child receives a corresponding entry in the policy map. The exit tracepoint removes the associated process entry during process termination.

This prototype investigates kernel-side policy inheritance without requiring a separate userspace attachment for each child.

### Inode-Based Execution Blocking

The LSM execution hook obtains the executable's inode and checks it against the `sentinel_inodes` map.

When the current process has an active restriction and the executable inode is present in the blocklist, the hook returns `-EPERM`.

The current implementation uses inode numbers as identifiers, so it does not provide a globally unique file identity across filesystems.

## Performance Evaluation

The repository contains benchmark utilities and test workloads for examining different parts of Sentinel.

However, the existing benchmark scripts do not establish a reproducible, end-to-end comparison of the full enforcement pipeline against native Linux and the earlier Ptrace implementation.

| Benchmark Component | What It Measures |
| --- | --- |
| `scripts/benchmark.py` | Python semantic classification and state-machine execution |
| `scripts/head_to_head.py` | Host syscall, file, process, network and memory workloads |
| `src/lsm/run_all_tests.sh` | Build checks, fork workloads and selected enforcement demonstrations |
| `tests/` | M4 test programs and demonstration scripts |

No system-wide throughput or overhead figures are claimed here until the measurement methodology, enforcement configuration and baseline comparisons can be reproduced.

## Research Roadmap

The next development direction is to strengthen the correctness and completeness of the existing enforcement mechanisms.

* **Seccomp Notification Correctness**
  * Improve notification handling and target-process argument validation.
  * Complete the event pipeline between the C engine and Python supervisor.
  * Validate file-descriptor mediation and race handling.

* **Process and Resource Tracking**
  * Improve process identity and lifecycle management.
  * Address descriptor reuse and process inheritance edge cases.
  * Validate state-machine behavior using complete event sequences.

* **eBPF-LSM Enforcement**
  * Expand kernel-side enforcement beyond executable inode checks.
  * Improve policy-map identity and lifecycle handling.
  * Validate behavior under concurrent process creation and termination.

* **Evaluation**
  * Establish reproducible native and enforcement-enabled baselines.
  * Measure syscall latency and workload-specific overhead.
  * Expand regression testing and adversarial test coverage.

## Usage (M4.0)

### 1. Build the Engine

The M4 Makefile builds the Seccomp engine and its test binaries.

Requires GCC and the libseccomp development package.

```bash
make clean && make
```

### 2. Start the Userspace Supervisor

**Terminal 1: The Brain (Policy Supervisor)**

```bash
python3 src/analysis/brain.py
```

The supervisor initializes the named pipes used for communication with the C engine.

### 3. Start the Interceptor

**Terminal 2: The Body (Seccomp Engine)**

```bash
# Launch a shell under the Seccomp filter
sudo ./bin/sentinel /bin/bash
```

The launched process is subject to the installed Seccomp filter. Only the system calls selected by the filter are forwarded for userspace notification.

## Usage (M8.2)

The eBPF-LSM implementation has a separate build system.

```bash
cd src/lsm
make
```

Start the loader:

```bash
sudo ./sentinel_loader
```

Mark a process for the execution policy:

```bash
sudo ./sentinel_loader mark <PID>
```

Display currently restricted processes:

```bash
sudo ./sentinel_loader show
```

This implementation requires a compatible Linux kernel with BPF-LSM and BTF support, along with the Clang/LLVM and libbpf toolchain.

## Repository Structure

```text
sentinel-runtime/
├── src/
│   ├── engine/             # [C] Seccomp notification engine
│   │   ├── main.c          # Filter and notification handling
│   │   ├── fdmap.c         # File descriptor tracking
│   │   └── logger.c        # Logging
│   │
│   ├── analysis/           # [Python] Userspace supervisor
│   │   ├── brain.py        # Policy decision logic
│   │   ├── semantic.py     # Path classification
│   │   └── state_machine.py
│   │
│   └── lsm/                # [C/BPF] eBPF-LSM prototype
│       ├── sentinel_lsm.c  # Execution and process policy hooks
│       ├── sentinel_loader.c
│       ├── Makefile
│       └── tests/          # LSM test programs
│
├── tests/                  # M4 tests and demonstrations
├── benchmarks/             # Benchmark workloads
├── scripts/                # Benchmark and utility scripts
├── docs/                   # Research documentation
├── LICENSE
├── CITATION.cff
└── Makefile
```

## Scope and Limitations

Sentinel Runtime is an experimental systems-security project. Its current implementations demonstrate selected kernel enforcement mechanisms, but several capabilities remain incomplete.

* M4 and M8.2 are independent research tracks rather than one integrated runtime.
* The M4 notification filter and userspace supervisor do not yet implement every event expected by the Python state machine. In particular, the read/write and network data-flow path is incomplete.
* The M4 filter is currently specific to the x86-64 audit architecture.
* The `connect()` notification is present in the filter, but the current C event dispatcher does not forward it to the supervisor as a handled policy event.
* The ADDFD implementation is experimental and has not been validated as a race-free file-opening mechanism.
* M8.2 currently implements restricted-process execution checks, fork inheritance and exit cleanup. It does not implement the broader LSM coverage described in earlier roadmap claims.
* The inode-only blocklist can produce identity ambiguity across filesystems.
* The existing benchmark scripts do not yet provide a reproducible whole-system security-performance evaluation.

These limitations define the current research boundary and should be considered when building, testing or extending the project.

## Citation

```bibtex
@software{sentinel2026,
  author      = {Nevin Shine},
  title       = {Sentinel Runtime: Linux Runtime Security Research},
  year        = {2026},
  version     = {M4.0 / M8.2 Research Prototype},
  url         = {https://github.com/nevinshine/sentinel-runtime}
}
```

---

**Nevin Shine**  
Linux Kernel & Operating System Security Research  
[GitHub](https://github.com/nevinshine) · [Sentinel Runtime](https://github.com/nevinshine/sentinel-runtime)
