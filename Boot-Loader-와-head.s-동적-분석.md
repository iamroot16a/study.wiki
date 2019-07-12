# Boot Loader의 동작
### Reference: [arm64/booting.txt](https://github.com/torvalds/linux/blob/v4.16/Documentation/arm64/booting.txt)
1. Setup and initialise the RAM (필수)
2. Setup the device tree (필수)
3. Decompress the kernel image (선택)
4. **Call the kernel image (필수)**

부트로더는 최소 위에 나열된 기능을 수행해야한다.

## 1. Call the kernel image
커널 이미지(Image file)은 아래와 같은 헤더를 포함하고 있다.
 
    The decompressed kernel image contains a 64-byte header as follows:
    
      u32 code0;				/* Executable code */
      u32 code1;				/* Executable code */
      u64 text_offset;			/* Image load offset, little endian */
      u64 image_size;			/* Effective Image size, little endian */
      u64 flags;				/* kernel flags, little endian */
      u64 res2	= 0;			/* reserved */
      u64 res3	= 0;			/* reserved */
      u64 res4	= 0;			/* reserved */
      u32 magic	= 0x644d5241;		/* Magic number, little endian, "ARM\x64" */
      u32 res5;				/* reserved (used for PE COFF offset) */

### 1.1. flags의 각 필드 의미
````
  Bit 0:	Kernel endianness.  1 if BE, 0 if LE.
  Bit 1-2:	Kernel Page size.
			0 - Unspecified.
			1 - 4K
			2 - 16K
			3 - 64K
  Bit 3:	Kernel physical placement
			0 - 2MB 정렬된 베이스 주소는 가능한 DRAM의 시작 주소에 가까워야 한다. 
                            (v4.6 이전 버전은 이미지의 물리적 오프셋 아래에 있는 메모리를 사용할 수 없으므로 
                            이미지를 시스템 RAM 시작에 최대한 가깝게 배치하는 것이 좋다.)
			1 - 2MB 정렬된 베이스 주소가 물리 메모리의 어느 곳이나 가능하다.
  Bits 4-63:	Reserved.
````
### 1.2. head.s파일에 포함된 헤더 정보
````
_head:
        ...
	add	x13, x18, #0x16
	b	stext
#else
	b	stext				// branch to kernel start, magic
	.long	0				// reserved
#endif
	le64sym	_kernel_offset_le		// Image load offset from start of RAM, little-endian
	le64sym	_kernel_size_le			// Effective size of kernel image, little-endian
	le64sym	_kernel_flags_le		// Informative flags, little-endian
	.quad	0				// reserved
	.quad	0				// reserved
	.quad	0				// reserved
	.ascii	ARM64_IMAGE_MAGIC		// Magic number
````

***

## 2. QEMU를 통한 kernel debugging
부팅 초기단계를 동적 분석하는 것이므로, 루트 파일시스템이 없이 진행하였습니다.

````
qemu-system-aarch64 -s -S -machine virt -cpu cortex-a57 -machine type=virt -nographic -smp 1 -m 2048 -kernel arch/arm64/boot/Image  --append "console=ttyAMA0"
````

### 2.1. [-machine virt](https://github.com/qemu/qemu/blob/master/hw/arm/virt.c)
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

### 2.2. 동적 분석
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
## 2.3. __create_page_tables
두번째 map_memory 함수 호출 전에 다음과 같은 instruction이 있습니다. 

베이스 어드레스를 고려하여 다시 분석하면 다음과 같습니다 
````
mov_q	x5, KIMAGE_VADDR + TEXT_OFFSET => x5 : 0xffff000010080000 (가상 주소를 로딩)
 ...
adrp	x3, _text                      => x3 : 0x40080000         (pc relative 어드레싱)
````
## 3. 마무리
- 커널 이미지는 환경에 따라 로딩되는 물리 주소가 다를 수 있다.
- PC-relative 어드레싱 방식을 사용하여 relocation에 상관없이 작동할 수 있다
