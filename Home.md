# plan:
## 1 Boot

### 1.1 bootloader
Grub searches for the multiboot header in the loader asm and verifies it 8s compliant. 

Grub loads the boot data and code starting at 0x1000000 and passes the bootloaders magic number and a pointer to the multiboot info block in the eax and ebx registers. 

### 1.2 loader assembly
The lower entry point loader is called and the stack is set up minus the virtual offset. 

### 1. Paging

Firstly the

## Kernel
