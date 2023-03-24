# Overview

# Requirements


# Flow
```mermaid
flowchart LR

A[Boot Module] --> kernel_main.asm --> kernel.cpp --> TBC... --> Kernel[Root Task]

subgraph kernel_main.asm
  SetupMain[Setup Main Function]
end

subgraph kernel.cpp
  initPrint[Initialize Printing] --> Version[Print Version Infomation]
end
```