# Overview
The boot module is the initial code loaded by the GRUB bootloader. 
This module is responsible for setting up the platform environment, as well as loading in all of the modules, and jumping to the kernel module.

# Requirements
This module is multiboot 1 compliant and requires the presence of a valid multiboot 1 header to be present and passed to boot_main.
This module requires the presence of an elf based kernel module - named "kernel" - loaded in by GRUB as a multiboot module.
Currently this module only supports 32 bit.
Currently this module only supports the i386 architecture and its derivitives.

# Flow
```mermaid
flowchart LR

A[GRUB Bootloader] --> boot_main.asm --> boot_higher.asm --> init.cpp --> Kernel[Kernel Module]

subgraph boot_main.asm
  Entry --> SetupStack[Setup Stack]
  SetupStack --> SetupPaging[Create identity and higher page tables]
  SetupPaging --> Paging[Enable Paging]
  Paging --> JumpHigh[Jump to higher kernel]
end

subgraph boot_higher.asm
  ResetStack[Reset Stack Pointer] --> Global[Call Global C++ Constructors]
end

subgraph init.cpp
  InitSerial[Initialize Serial Port] --> InitTables
  InitTables[Initialize GDT, IDT, and TSS] --> LoadModules
  LoadModules[Parse and load boot modules] --> Unmap
  Unmap[Unmap the identity page table] --> Jump
  Jump[Jump to Kernel Module]
end
```
