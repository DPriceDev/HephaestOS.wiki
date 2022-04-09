# plan
## 1 Boot

### 1.1 bootloader
Grub searches for the multiboot header in the loader asm and verifies it 8s compliant. 

Grub loads the boot data and code starting at 0x1000000 and passes the bootloaders magic number and a pointer to the multiboot info block in the eax and ebx registers. 

### 1.2 loader assembly
The lower entry point loader is called and the stack is set up minus the virtual offset. 

### 1.3 Paging

### 1.4 jump to higher half kernel

### 1.5 setup gdt, idt and tss

### 1.6 load kernel module

### 1.7 jump to kernel and interface 

## 2 Kernel
### 2.1 setup physical memory manager

### 2.* setup capability table

### 2.* initialize sys calls and shared libs

### 2.2 setup process table

### 2.* load root module

### 2.* jump to user space root init

## 3 user space

### 3.* setup user virtual memory manager

### 3.* setup user scheduler

### 3.* create file system

### 3.* create terminal process 

