# Introduction to Virtualization
* **Hypervisor**: Software that creates and runs VMs by "abstracting hardware resources from the underlying physical host"
* Two main categories of hypervisors

## Type 1: Bare-Metal Hypervisors
* Run directly on hardware without host operating system underneath. 
* Better performance and lower latency because of a lack of competition with host OS.
* Examples: VMware ESXi, Hyper-V, KVM, Xen, and Proxmox VE.

## Type 2: Hosted Hypervisors
* Run as applications on top of host operating system.
* OS manages hardware and hypervisor requests resources through OS.
* Additional overhead but convenient for dev, testing or desktop use.
* Examples: Oracle VirtualBox, VMware workstation and Parallels.

# Containers vs. VMs
* A VM virtualizes hardware and runs a complete OS. -> provides stronger isolation.
* A container virtualizes the OS and runs the application. -> Provides faster deployment and higher density.

# KVM/QEMU Stack
KVM (Kernel-based Virtual Machine) is a Linux kernel module that turns the kernel into a Type-1
hypervisor. It consists of two loadable modules: kvm.ko (the core module) and either kvm_intel.ko or
kvm_amd.ko (the processor-specific module). KVM requires hardware virtualization extensions: Intel VT-x
or AMD-V on x86 processors.


