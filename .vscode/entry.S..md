# 커널 설정 변수

## 용어 참조
| configuration item                                                                    |  
| :------------------------------------------------------------------------------------ |  
| [.align](#.align)                                                                     |  
| [alternative_xxx marco](#alternative-macro)                                           |  
| [CONFIG_UNMAP_KERNEL_AT_EL0](#CONFIG_UNMAP_KERNEL_AT_EL0)                             |  
| [ARM64_UNMAP_KERNEL_AT_EL0](#ARM64_UNMAP_KERNEL_AT_EL0)                               |  
| X30 - Link Register                                                                   |  
| [TPIDR_ELn](#TPIDR_ELn)                                                               |  
| [TPIDRRO_ELn](#TPIDRRO_ELn)                                                           |  
| [XZR/WZR](#XZR-WZR)                                                                   |  
| S_FRAME_SIZE is 320                                                                   |  
| [CONFIG_VMAP_STACK](#CONFIG_VMAP_STACK)                                               |  
| [Check Overflow](#TEST-Overflow)                                                      |  
| [TBNZ](#TBNZ)                                                                         |  
| [el\()\el\()_\label](#el\()\el\()_\label)                                             |  
| [Synchronous Exceptions](#Synchronous-Exception)                                      |  
| [.irq directive](#.irq-directive)                                                     |  
| [DEFINE_PER_CPU](#DEFINE_PER_CPU)                                                     |  
| [Kernel entry macro](#Kernel-entry-macro)                                             |  
| [Kernel exit macro](#Kernel-exit-macro)                                               |  
  

## 흐름도
```  
0. UNMAP을 위한 처리 (?)

1. CONFIG_VMAP_STACK=1 인 경우
    1.1 스택 오버 플로우 체크
    1.2 오버플로 발생 하면 label 0에서 오버플로 처리하고 리턴 하지 않음.
    1.3 핸들러로 점프(b)

2. CONFIG_VMAP_STACK=0 인 경우
    2.1 핸들러로 점프(b)
```  


### .align
> *.align n*
> 2^n 만큼의 크기로 메모리를 정렬 시킨다.
```  
.align 7    -> 2^7 -> 128 byte 단위로 메모리를 정렬시킨다.
```  

### alternative macro
> capability가 존재하지 않는 경우 이 코드는 어셈블되고 정상적으로 링크된다.  
> 이 코드에는 제한이 없습니다.  
> capability가 존재하는 경우 이 코드는 어셈블되고 동적 패치에 사용되는 특별한 섹션에 위치 합니다.  
> 해당 케이스의 코드는 다음과 같아야 합니다.  
>> 1 default 코드 순서와 정확히 같은 길이 (바이트 길이)여야 합니다.  
>> 2 그것이 선언된 대체 시퀀스의 외부에서 사용되는 분기 타겟을 포함하지 않습니다.(대체 시퀀스 안에 있는 분기는 수정되지 않음.)

### CONFIG_UNMAP_KERNEL_AT_EL0
> 일부 고성능 프로세서에 대한 추측 공격을 사용하여 MMU 권한 검사를 우회하고, 커널 데이터를 UserSpace로 유출 합니다.  
> 이것은 UserSpace에서 unmapping 커널이 동작할때, Vector Table의 Trampoline page를 통하여 익셉션 entry에서 다시 매핑 하여 방지 할수 있습니다.  


### ARM64_UNMAP_KERNEL_AT_EL0
> 가짜 CPU 기능(ARM64_UNMAP_KERNEL_AT_EL0)을 추가하여 커널 명령 라인에서 "entry trampoline"을 비활성화를 할수 있게 합니다.
> 이 기능은 entry code 에서 대안의 순서를 토글 하거나 원하는 경우 trampoline의 사용을 피할 수 있습니다.
> 이것은 또한 arm64_kernel_unmapped_at_el0()에서 정적 키를 사용할 수 있게 해줍니다.


### TPIDR_ELn
> *User Read/Write Thread ID Register*  
> *n is 0, 1, 2, 3*
>  
> ELn에서 실행되는 소프트웨어가 스레드 식별정보를 저장할 수 있는 공간을 제공합니다.  
> refer ::


### TPIDRRO_ELn
> *User Read-Only Thread ID Register*  
> *n is 0*
>  
> EL1 이상에서 실행되는 소프트웨어가 스레드 식별정보를 저장할 수 있는 공간을 제공합니다.  
> 이 정보는 OS 관리 목적으로 EL0에서 실행되는 소프트웨어에서 볼수 있습니다.


### XZR WZR
>  *The zero register*  


### CONFIG_VMAP_STACK
> *Use a virtually-mapped stack*  
>
> 만약 guard pages와 같이 가상 맵핑된 커널 스택을 사용하길 원한다면 이것을 enable 하십시오.  
> 이것으로 인해 커널 스택 오버플로우가 진단하기 힘든 손상을 초래하기 전에 감지 할수 있습니다.  
> 이것은 현재 KASAN과 호환되지 않습니다.  
>> KASAN은 수식을 이용하여 스택이 KASAN shadow map에 직접 맵핑되기를 기대하지만, 이것은 가상 메모리에서는 부정확 합니다.  

### TEST Overflow
> SP가 overflow인지 GPR을 손상시키지 않고 test 합니다.
> 스택은(1 << THREAD_SHIFT=14)로 정렬되어 있습니다.
```
    SP = SP + X0;
    X0 = SP - X0;       // <= (SP + X0) - X0 = SP
    if (X0 & (1<<14))
    {
        goto   0;
    }
    else
    {
        X0 = SP - X0;   // <= (SP + X0) - SP = X0
        SP = SP - X0;   // <= (SP + X0) - X0 = SP
    }
```
> 16KB의 크기를 가지고 있는 kernel stack이 16KB 이상을 사용하면 오버플로우 이다.
> 스택은 16KB 단위로 정렬되기 때문에 정상 14번째 비트는 항상 0이다.
> 스택의 방향은 아래(큰주소->작은주소)로 증가하기 때문에 3FFF ~ 0000 까지의 범위를 갖는다.
>                     ^(14)
> 16KB - 0x04000 - 0 0100 0000 0000 0000
> 32KB - 0x08000 - 0 1000 0000 0000 0000
> 64KB - 0x10000 - 1 0000 0000 0000 0000
> 80KB - 0x14000 - 1 0100 0000 0000 0000

### TBZ TBNZ
> **TBZ Rt, bit, label**  
> Test the bit(=Rt(bit)) and branch if zero. branch forward or backward up to 32KB
> **TBNZ Rt, bit, label**  
> Test the bit(=Rt(bit)) and branch if non-zero. branch forward or backward up to 32KB


### el\()\el\()_\label
> \xxxx 가 매크로의 파라미터 xxxx로 대체된다
> \()이 왜 무시되는지는 찾지 못했다.
```  
el\()\el\()_\label
 -> el은 존재한다.
 -> \()은 무시된다.
 -> \el은 el 값으로 대체된다.
 -> _는 존재한다.
 -> \label은 label 값으로 대체된다.

 kernel_ventry	1, sync_invalid
 -> el1_sync_invalid
 kernel_ventry	1, sync
 -> el1_sync
```  

### Synchronous Exception  
1. Synchronous Exception의 소스들  
    - Instruction aborts form the MMU.  
      For example, by reading an instruction from a memory location marked as Execute Never.  
    - Data Aborts from the MMU.  
      For example, Permission failure or alignment checking.  
    - SP and PC alignment checking.  
    - Synchronous external aborts.  
      For example, an abort when reading translation table.  
    - Unallocated instructions.  
    - Debug exceptions.  

1. Synchronous aborts  
   발생 가능한 이유는 아래와 같습니다.
   - Aborts from the MMU.  
     For example, permission failures or memory areas marked as Access flag fault.
   - SP and PC alignment checking.  
   - Unallocated instructions.  
   - Service Calls (SVCs, SMCs and HVCs)  


### .irq directive
> **.irq <param> {,<val_1>} {,<val_2>}**  
> Repeats a block of code, once for each value in the value list.  
> Mark the end of the block using a .endr directive.  
> In the repeated code block, use \<param> to subsitute the associated value in the value list.  


### DEFINE_PER_CPU
> **변수를 만들고 각 프로세스 코어가 이것의 사본을 갖도록 한다.**  
> refer : [Per-CPU variables](https://0xax.gitbooks.io/linux-insides/Concepts/linux-cpu-1.html)  
> 
```  
    DEFINE_PER_CPU(int, my_var);
        1. 정의 __attribute__((section(".data..percpu"))) int my_var
        2. .data..percpu section에 저장
        3. setup_per_cpu_areas in kernel initialize 에서 심볼이 CPU core로 로드 됨.
```  


### Kernel entry macro  
```  
1. SP[0 ~ 29] <- X0 ~ X29까지 모두 저장한다.
2. EL == 0 인 경우
    2.1 X0 ~ X29 레지스터를 0으로 초기화
        Context tracking subsystem. Used to instrument transitions between user and kernel mode.
    2.2 X21 = XP_EL0
3. EL != 0 인 경우
```  



