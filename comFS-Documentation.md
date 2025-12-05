## Filesystem Structure
`|--------------------------------|`  
`|           Boot Block           |`  
`|--------------------------------|`  
`|       Volume Info Table        |`  
`|--------------------------------|`  
`|        Allocation Table        |`  
`|--------------------------------|`  
`|  Files/Directories/Free Space  |`  
`|--------------------------------|`  

## Boot Block
The boot block is the area where bootstrap code is located.
### Structure
`Start   Size  Contents`  
`0x0000  4     JMP instruction`  
`0x0004  2     Size of boot block in sectors`  
`0x0006  2     comFS signature (0xc0f5)`  