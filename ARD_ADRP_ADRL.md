> [[HOME]](https://github.com/iamroot16a/study/wiki/home)
> [[어셈블러]](https://github.com/iamroot16a/study/wiki/어셈블러)

# ADR ADRP ADRL
[refer 1: What are the semantics of ADRP and ADRL instructions in ARM assembly?](https://stackoverflow.com/questions/41906688/what-are-the-semantics-of-adrp-and-adrl-instructions-in-arm-assembly)  

[refer 2: getting function address by reading ADRP and ADD instruction value](https://reverseengineering.stackexchange.com/questions/15418/getting-function-address-by-reading-adrp-and-add-instruction-values)


ARMv7 / ARMv8 명령어는 4Byte 길이입니다.  
이것은 많은 작업을 단순화 하지만, 불행한 의미를 가지고 있습니다.  
: 명령어 자체를 인코딩 할 몇비트가 필요하기 때문에, 하나의 단일 명령어에서 전체주소(4/8 바이트)를 인코딩 할 수 없습니다.  
우리는 전체 주소를 저장할 수 없지만, PC에 대한 상대 주소로 부터 인코딩의 일부를 참조 할 수 있습니다.  
이것은 많은 어플리케이션을 위해서 충분합니다.  
![ADR_ARDP_OP_Code](https://github.com/iamroot16a/study/wiki/image/20190708_201525.png)  


## ADR
ADR 명령어는 임시 offset을 위해 21 bit를 사용합니다. 이것은 ±1MiB(20-bits + 1 for sign) 점프를 허용합니다.  
때때로, ADR은 PC에 ADD와 SUB를 사용하여 수행 됩니다.  

> 참고문서 : ARMv7 DDI 0406C.d manual D9.4 "Explicit use of the PC in ARM instructions"
```  
Some forms of the ADR instruction can be expressed as forms of ADD or SUB, with the PC as Rn.
ADR 명령의 일부 형식은 PC를 Rn으로 사용하여 ADD 또는 SUB 형식으로 나타낼 수 있습니다.

Those forms of ADD and SUB are permitted, and not deprecated.
이러한 형태의 ADD 및 SUB는 허용되며 더 이상 사용되지 않습니다.

This instruction will load the address of label into the indicated register.
이 명령어는 label의 주소를 지정된 레지스터에 로드 합니다.

The instruction will evaluate to a PC relative ADD or SUB instruction depending upon where the label is located.
명령은 레이블이 있는 위치에 따라 PC 에서 ADD 또는 SUB 명령으로 평가됩니다.

If the label is out of range, or if it is not defined in the same file (and section) as the ADR instruction, then an error will be generated.
만약, 레이블이 범위를 벗어 났거나 ADR 명령과 동일한 파일 (및 섹션)에 정의되어 있지 않으면 오류가 생성됩니다.

This instruction will not make use of the literal pool.
이 명령어는 리터럴 풀을 사용하지 않습니다.
```  

ARMv8에서는 범용 레지스터와 같은 모든 명령어에서 명시적으로 PC를 사용할 수 없으므로, ADR은 실제로 중요하며 별도의 인코딩을 가지고 있습니다.  
[How to write PC relative addressing on arm asm ?](https://stackoverflow.com/questions/28638981/howto-write-pc-relative-adressing-on-arm-asm/54480999#54480999)  


## ADRP
```  
ADRP Xd, label
where:
**Xd**  
	Is the 64-bit name of the general-purpose destination register, in the range 0 to 31.
**label**
	Is the program label whose 4KB page address is to be calculated. 
	An offset from the page address of this instruction, in the range ±4GB.
```  
ADRP는 ADR과 비슷하지만 12 비트를 제로로 만들고, 바이트 대신 현재 PC의 페이지(4KB)로 이동합니다.  
이렇게 하면 낮은 12 비트의 값을 설정하기 위해 ADRP 이후에 추가 ADD를 수행 해야 하지만 대신 훨씬 더 많은 범위(±4GiB, 32bits + 1 for sign)로 점프 할 수 있습니다.  

> The ARMv8 manual says:  
```  
The ADR instruction adds a signed, 21-bit immediate to the value of the program counter that fetched this instruction, and then writes the result to a general-purpose register
ADR 명령어는 이 명령어를 페치 한 프로그램 카운터의 값에 부호가 있는 21 비트를 즉시 추가 한 다음 그 결과를 범용 레지스터에 씁니다.

This permits the calculation of any byte address within ±1MB of the current PC.
이를 통해 현재 PC의 ±1MB 이내의 바이트 주소를 계산할 수 있습니다.

The ADRP instruction shifts a signed, 21-bit immediate left by 12 bits, adds it to the value of the program counter with the bottom 12 bits cleared to zero, and then writes the result to a general-purpose register.
ADRP 명령은 부호가 있는 21 비트를 즉시 왼쪽으로 12 비트 시프트하고 하위 12 비트를 0으로 지운 PC 값에 추가 한 다음 그 결과를 범용 레지스터에 씁니다.

This permits the calculation of the address at a 4KB aligned memory region. 
이를 통해 4KB 정렬 메모리 영역에서 주소를 계산할 수 있습니다.

In conjunction with an ADD (immediate) instruction, or a Load/Store instruction with a 12-bit immediate offset, this allows for the calculation of, or access to, any address within ±4GB of the current PC.
12 bit 임시 offset이 있는 ADD(임시)/ 로드/저장 명령어와 함께 사용하면 이것은 현재 PC의 ±4GB 이내의 모든 주소를 계산하거나 액세스 할 수 있습니다.
```  
ADRP는 ARMv8에만 존재하고 ARMv7에는 존재하지 않습니다.  

"ARMv8 DDI 0487C.a manual"는 말합니다.  
페이지는 4KB의 단순한 니모닉이며 다른 크기로 구성 할 수있는 실제 페이지 크기를 반영하지 않습니다.  
> C3.3.5 "PC-relative address calculation
```  
The term page used in the ADRP description is short-hand for the 4KB memory region, and is not related to the virtual memory translation granule size.
ADRP 설명에 사용 된 용어인 페이지는 4KB 메모리 영역을 위한 약어이며 가상 메모리 변환 granule 크기와 관련이 없습니다.

Code sample:

    adrp x0, label
    adr x1, label
    /* Clear the lower 12 bits. */
    bic x1, x1, #0xFF	-> ?
    bic x1, x1, #0xF00	-> ?
    /* x0 == x1 */
label:
```

## ADRL
ADRL은 실제 명령어가 아닌 의사 명령어입니다.  
따라서 v7 매뉴얼에는 언급되지 않았으며 v8 매뉴얼에서는 "PC를 읽는 명령어" 같이 언급이 하나 있다.  
하지만 나는 매뉴얼에서 이것에 대해 설명 되어 있는 부분을 찾을 수는 없으므로 아마도 문서화 실수 일것이다.?  
따라서 GNU AS 구현에 초점을 맞추어 설명하겠다.  
```  
> adrl <register> <label>
This instruction will load the address of label into the indicated register.
이 명령어는 label의 주소를 지정된 레지스터에 로드합니다.

The instruction will evaluate to one or two PC relative ADD or SUB instructions depending upon where the label is located.
명령은 레이블 위치에 따라 하나 또는 두 개의 PC 상대 ADD 또는 SUB 명령으로 평가됩니다.

If a second instruction is not needed a NOP instruction will be generated in its place, so that this instruction is always 8 bytes long.
두 번째 명령어가 필요하지 않은 경우 NOP 명령어가 생성되어이 명령어는 항상 8 바이트 길이가 됩니다.
```

Therefore it appears to achieve the same result as ADR, but with different instructions? 
따라서 ADR과 동일한 결과를 얻는 것처럼 보이지만 다른 명령어를 가지고 있습니까 ?
> Objdump confirms what the GNU manual says:
``` 
   adr r0, label
   10478:       e28f0008        add     r0, pc, #8

    adrl r2, label
   10480:       e28f2000        add     r2, pc, #0
   10484:       e1a00000        nop                     ; (mov r0, r0)
```
TODO: what is the advantage of ADRL vs ADR?


