We are trying to get HAXM admitted to [Google Summer of Code](https://summerofcode.withgoogle.com/) as a mentoring organization for the first time. The idea was first proposed by our community, and since then we have received a lot of support. We have submitted our GSoC 2019 application, and will be notified of the result by the end of February. Meanwhile, if you are interested in participating as either a student or a mentor, do let us know! Please join the discussion at [#153](https://github.com/intel/haxm/issues/153).

**EDIT (2/26/2019):** Unfortunately, HAXM did not make it into GSoC 2019. Nevertheless, we are very grateful for all the support we received from the community during the application process. All the following project ideas remain valid for anyone interested in contributing to HAXM.

---

# Project Ideas

## Develop a more useful haxm-check tool
_haxm-check_ is a CLI tool included in every HAXM release for Windows (binary name `haxm_check.exe`) and macOS (binary name `haxm-check`). Its purpose is to check whether the host computer meets the system requirements for running HAXM (see below), and can be either integrated with the HAXM installer or run manually as a diagnostic tool. However, the current implementation only covers a few basic CPUID checks, which are not enough for today’s computers. For instance, on Windows, the tool may misleadingly report that the host CPU lacks support for Intel VT-x, when the real problem is that the user has not turned Hyper-V off.

The current tool is not open source, but since the code is trivial, it would be easier to start afresh. Your goal is to develop a new haxm-check tool that performs the following checks on the host:

* Hardware
  * CPU vendor and model
  * Whether Intel VT-x is supported by CPU
  * Whether Intel VT-x is enabled in BIOS
  * Whether EPT is supported by CPU
* Software
  * OS version and architecture
  * Whether Hyper-V is enabled (Windows only)

The new tool should be able to run on all Windows and macOS versions that HAXM supports. With a good design, it should be easily portable to other host OSes (e.g. Linux) as well.

* Skills required: Proficiency in C, C++ or Golang.
* Possible mentors: [**@raphaelning**](https://github.com/raphaelning), [**@wcwang**](https://github.com/wcwang).
* Difficulty level: Easy.

References:
1. [System requirements for running HAXM](https://github.com/intel/haxm/blob/master/docs/manual-windows.md#system-requirements)
1. [emulator-check tool (part of Android Emulator)](https://android.googlesource.com/platform/external/qemu/+/emu-master-dev/android/emulator-check/)
1. System Information tool for Windows (`msinfo32.exe`)

## Develop a new HAXM installer for Windows
The HAXM installer is a friendly GUI application that helps the user install HAXM on their computer. It was excluded from the HAXM open source release for various reasons, one of which is that it uses some proprietary components. As an open source project, HAXM should have an open source installer that everyone can help improve.

Your goal is to develop an open source replacement for HAXM’s Windows installer. Conceptually, it is quite simple: because HAXM is a non-PnP (software only) driver, its installation does not require an INF file, and only involves the creation of a kernel driver service, as has been demonstrated by the `HaxmLoader` tool (see below). However, a production quality installer needs to be robust and user friendly. It should:

* Run pre-installation checks (existing installation, active HAXM guests, system requirements, etc.).
* Install different driver binaries for different Windows versions.
* In case of failure, tell the user what went wrong.
* Support uninstallation.
* Support silent (unattended) (un)installation.

Use of a Windows installer builder/framework might speed up development, but these tools usually come with a scripting language that you need to learn.

* Skills required: Proficiency in C, C++ or Golang.
* Skills preferred: Experience with at least one Windows installer framework (NSIS, WiX, msitools, etc.).
* Possible mentors: [**@raphaelning**](https://github.com/raphaelning), [**@wcwang**](https://github.com/wcwang).
* Difficulty level: Medium.

References:
1. [Current HAXM installer for Windows](https://github.com/intel/haxm/releases/tag/v7.3.2)
1. [HaxmLoader](https://github.com/intel/haxm/tree/master/HaxmLoader)
1. [KMDF non-PnP driver sample](https://github.com/Microsoft/Windows-driver-samples/tree/master/general/ioctl/kmdf)
1. [NSIS](https://nsis.sourceforge.io)
1. [WiX](http://wixtoolset.org/)

## Enable persistent HAXM driver logs on Windows
On Windows hosts, the HAXM driver uses `DbgPrint()` to log debug and error messages. These messages are not written to any file, and therefore are permanently lost unless the user takes explicit action to capture them at runtime (e.g. by launching _DebugView_ or _WinDbg_ in advance). This makes it inconvenient for an ordinary user to provide diagnostic information about driver issues, especially in case of a random bug that is hard to reproduce. At least, the critical error messages (including the driver panic dump) need to go into persistent storage for retrieval at a later time.

Your goal is to enhance or even revamp the logging interface used throughout HAXM, and enable persistence for critical errors (or even better, for any type of message) on Windows. One way to do that is to create a system event log entry for each HAXM log entry, which will appear in _Event Viewer_.

* Skills required: Proficiency in C or C++; experience with Windows API.
* Skills preferred: Experience with Windows driver development.
* Possible mentors: [**@raphaelning**](https://github.com/raphaelning).
* Difficulty level: Medium.

References:
1. [Current HAXM logging helpers (Windows)](https://github.com/intel/haxm/blob/119dea0dfb6cb368004a0ecac47882c7c70969a3/platforms/windows/hax_wrapper.c#L240)
1. [Capturing HAXM driver logs](https://github.com/intel/haxm/blob/master/docs/manual-windows.md#capturing-driver-logs)
1. [DbgPrint](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/wdm/nf-wdm-dbgprint)
1. [Logging driver errors](https://docs.microsoft.com/en-us/windows-hardware/drivers/kernel/logging-errors)
1. [Event Tracing for Windows (ETW)](https://docs.microsoft.com/en-us/windows-hardware/drivers/devtest/event-tracing-for-windows--etw-)

## Add AMD SVM support
HAXM is designed as a cross-platform type-2 hypervisor by abstracting away functions specific to the host kernel. It powers several emulators, most notably Android Studio / QEMU, on Windows, MacOS, NetBSD and Linux hosts. To reach as many developers and researchers as possible, we would like to support non-VMX x86 virtualization extensions, particularly AMD SVM (aka. AMD-V). 

Originally, only Intel VMX support was considered, which is reflected in VCPU management code at `vcpu.c` [[1]](https://github.com/intel/haxm/blob/master/core/vcpu.c). After learning about Intel VMX [[2]](https://software.intel.com/sites/default/files/managed/a4/60/325384-sdm-vol-3abcd.pdf) and AMD SVM [[3]](https://www.amd.com/system/files/TechDocs/24593.pdf), your first goal will be (1) designing an interface that both backends should implement, e.g. [[4]](https://github.com/torvalds/linux/blob/42b00f122cfbfed79fc29b0b3610f3abbb1e3864/arch/x86/include/asm/kvm_host.h#L992-L1197), and (2) making `vcpu.c` extension-agnostic by consuming said interface. The Intel VMX backend could be easily implemented from the existing VMX-specific code in `vcpu.c` and `cpu.c`. The second goal, and the main challenge of this project, will be implementing the AMD SVM backend. In addition to your mentor's full support, you might also seek inspiration from other AMD SVM hypervisors [[5]](https://github.com/tandasat/SimpleSvm), insofar as licenses allow that. In summary, in this project you will:

- Learn about AMD SVM, and compare it to Intel VMX.
- Design an interface to abstract away their differences.
- Keep extension-agnostic code in `vcpu.c`, moving VMX-specific code to `vmx.c`.
- Implement an AMD SVM backend in `svm.c`.

By using the existing platform-agnostic functions, this will make HAXM compatible with AMD CPUs on all supported host kernels. This means that developers will be able to create hardware-accelerated emulators using the same interface and still reach nearly everyone running an x86-based computer!

- Skills required: Proficiency in C.
- Skills preferred: Experience with x86 and hypervisors.
- Possible mentors: [**@AlexAltea**](https://github.com/AlexAltea).
- Difficulty level: Hard.

References:
1. [Current VCPU implementation in HAXM](https://github.com/intel/haxm/blob/master/core/vcpu.c)
2. [Documentation for Intel VMX: Intel SDM Vol. 3C, Chapters 23-33](https://software.intel.com/sites/default/files/managed/a4/60/325384-sdm-vol-3abcd.pdf)
3. [Documentation for AMD SVM: AMD64 APM Vol. 2, Chapter 15](https://www.amd.com/system/files/TechDocs/24593.pdf)
4. [Interface for x86 virtualization shared by VMX/SVM in KVM](https://github.com/torvalds/linux/blob/42b00f122cfbfed79fc29b0b3610f3abbb1e3864/arch/x86/include/asm/kvm_host.h#L992-L1197)
5. [SimpleSvm: Minimalistic educational AMD-V hypervisor for Windows](https://github.com/tandasat/SimpleSvm)

## Develop mini-guest based hypervisor unit tests
There are already a small number of unit tests written for HAXM (under `tests/`). They are based on the renowned Google Test framework, and have been very helpful so far in testing code that does not use any privileged instructions (i.e. code that can be made to run in user mode, such as the x86 instruction emulator). However, since these tests do not even load the HAXM driver or launch any guest, they cannot cover the majority of the HAXM code, which only works in kernel mode.

Your goal is to develop a different kind of unit tests for HAXM, which are complementary to the existing ones. Conceptually, they are similar to kvm-unit-tests: each test contains a minimal guest operating system (which can be written in pure assembly), and runs it by calling the HAXM API directly, in order to verify a specific hypervisor behavior (e.g. whether a particular kind of VM exit is handled correctly). Unlike full-blown integration tests, which involve running a sophisticated guest in QEMU, these lightweight tests will allow us to catch bugs early and fix them quickly.

You can choose to adapt kvm-unit-tests for HAXM, in which case we may have to create a separate repository for the new code due to the license difference between the two projects. Or you can write the new unit tests from scratch and put them alongside the existing ones, ideally integrating them with Google Test. Either way, the new hypervisor tests should share a common framework which facilitates adding more tests. In addition, you can develop them on any host OS that HAXM can run on, but they must be easily portable to Windows.

* Skills required: Proficiency in C/C++ and x86 assembly, experience with OS kernel development.
* Skills preferred: Experience with hypervisor development, experience with a unit test framework.
* Possible mentors: We will find you a mentor.
* Difficulty level: Hard.

References:
1. [Current HAXM unit tests](https://github.com/intel/haxm/tree/master/tests)
2. [Google Test](https://github.com/google/googletest)
3. [kvm-unit-tests](https://www.linux-kvm.org/page/KVM-unit-tests)