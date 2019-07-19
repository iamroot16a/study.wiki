## 1. QEMU를 통한 kernel debugging
부팅 초기단계를 동적 분석하는 것이므로, 루트 파일시스템이 없이 진행하였습니다.

````
qemu-system-aarch64 -s -S -machine virt -cpu cortex-a57 -machine type=virt -nographic -smp 1 -m 2048 -kernel arch/arm64/boot/Image  --append "console=ttyAMA0"
````

### 1.1. [-machine virt](https://github.com/qemu/qemu/blob/master/hw/arm/virt.c)
-machine 옵션의 값을 virt으로 주었고, virt의 메모리 맵은 다음과 같습니다.

DRAM은 0x40000000부터 시작합니다.
````
/* Space up to 0x8000000 is reserved for a boot ROM */
[VIRT_FLASH] =              {          0, 0x08000000 },
                         ...
[VIRT_PLATFORM_BUS] =       { 0x0c000000, 0x02000000 },
[VIRT_SECURE_MEM] =         { 0x0e000000, 0x01000000 },
[VIRT_PCIE_MMIO] =          { 0x10000000, 0x2eff0000 },
[VIRT_PCIE_PIO] =           { 0x3eff0000, 0x00010000 },
[VIRT_PCIE_ECAM] =          { 0x3f000000, 0x01000000 },
/* Actual RAM size depends on initial RAM and device memory settings */
[VIRT_MEM] =                { GiB, LEGACY_RAMLIMIT_BYTES }, 
````
qemu의 내부 함수 [load_aarch64_image()](https://github.com/qemu/qemu/blob/master/hw/arm/boot.c)을 살핀 결과,

flag의 3번 비트에 상관없이 DRAM의 시작 위치를 베이스 주소로 잡습니다(추측) 

### 1.2. 동적 분석
Base address는 DRAM의 시작 주소로 잡힌 것을 확인할 수 있습니다. 
````
Remote debugging using : 1234
0x0000000040000000 in ?? ()
(gdb) display/10i $pc
1: x/10i $pc
=> 0x40000000:  ldr     x0, 0x40000018         /* 부트로더에서 복사한 부팅 코드 */
   0x40000004:  mov     x1, xzr
   0x40000008:  mov     x2, xzr
   0x4000000c:  mov     x3, xzr
   0x40000010:  ldr     x4, 0x40000020
   0x40000014:  br      x4                     /*여기서 head.s 헤더 정보로 (0x40080000)으로 점프 */
          ...
   0x40080000:  add     x13, x18, #0x16
   0x40080004:  b       0x41120000             /*여기서 stext (0x4112000)으로 점프 */
````
## 1.3. __create_page_tables
두번째 map_memory 함수 호출 전에 다음과 같은 instruction이 있습니다. 

베이스 어드레스를 고려하여 다시 분석하면 다음과 같습니다 
````
mov_q	x5, KIMAGE_VADDR + TEXT_OFFSET => x5 : 0xffff000010080000 (가상 주소를 로딩)
 ...
adrp	x3, _text                      => x3 : 0x40080000         (pc relative 어드레싱)
````
