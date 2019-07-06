
> [[HOME]](https://github.com/iamroot16a/study/wiki/home)

# head.S의 stext에서 하는일  
- [preserve_boot_args](#1.-preserve_boot_args)  
- [el2_setup](#2.-el2_setup)  
- [Offset 계산](#3.-Offset-계산)  
- [set_cpu_boot_mode_flag](#4.-set_cpu_boot_mode_flag)  
- [__create_page_tables](#5.-__create_page_tables)  
- [__cpu_setup](#6.-__cpu_setup)  
- [__primary_switch](#7.-__primary_switch)  


## 1. preserve_boot_args  
- 부트 로더에서의 마지막 시스템 상태  
    * MMU는 꺼져 있을 것  
    * 데이터 캐시는 꺼져 있을 것 (인스트럭션 캐시는 상관없음)  
    * X0 레지스터는 FDT(?) 바이너리의 물리 주소를 가리킬 것  

- 부트 파라미터 저장  
    * 이 파라미터는 부트로더부터 파라미터로서 전달된다.  
    * 파라미터로서 전달되는 것은 X0-X3 레지스터에 값이 저장된다는 의미이다.  

- boot_args[4] 배열에 부트로더 부터 넘어서 파라미터 4개를 저장 함.
    ``` 
    u64 __cacheline_aligned boot_args[4];

    boot_args[0] = x21; // 파라미터 1 --    Device Tree
    boot_args[1] = x1;  // 파라미터 2
    boot_args[2] = x2;  // 파라미터 3
    boot_args[3] = x3;  // 파라미터 4
    ```



## 2. el2_setup  
- EL2로 진입했을 경우 EL2 설정  
- SPsel 을 0x1로 설정  
	* 모기향(2판) 설명 내용  
	![SPsel](https://github.com/iamroot16a/study/wiki/image/20190706_125841.png)  

- EL1모드로 진입한것으로 가정하고 진행 함.  

- SCTLR_CL1에 0x30500800 값을 저장  
	* RESERVED된 필드에 값을 설정 함.  
	* 다음과 같이 추정 함 (???)  
		- 부트로더부터 SCTLR_CL1 값이 변경될 있음.  
		- RESERVED 값을 원하는 값으로 다시 설정하여 예외를 방지 함  

- 현재 부팅모드를 저장함
	* BOOT_CPU_MODE_EL1 => 0xe11


## 3. Offset 계산  
- [참조:about physical address](https://stackoverflow.com/questions/51763634/why-physical-address-of-aarch64-kernel-image-is-nonnegative/51765616#51765616)  

- 링커스크립트(vmlinux.lds.S)에서 이미지의 시작을 아래와 같이 설정함
	> linux-5.1.15\arch\arm64\kernel\vmlinux.lds.S  
	![이미지의 시작](https://github.com/iamroot16a/study/wiki/image/20190706_131624.png)  

- 커널의 가상주소 시작에서 TEXT_OFFSET 만큼 떨어진 부분부터 시작 함.  
	> linux-5.1.15\arch\arm64\Makefile
	![TEXT_OFFSET 정의](https://github.com/iamroot16a/study/wiki/image/20190706_132107.png)
	TEXT_OFFSET은 Option에 따라 고정크기 혹은 RANDOM 크기로 주어짐.  
	TEXT_OFFSET은 최소한 4KB로 정렬되어야 한다.  
	TEXT_OFFSET은 2MB보다 작아야 한다.  
	실제 이미지 시작에서 부터 .head.text 사이에 TEXT_OFFSET 만큼 공간이 존재  
	실제 이미지 시작 지점을 계산함  
	```  
	#define KERNEL_START      _text  
		
	__PHYS_OFFSET = KERNEL_START - TEXT_OFFSET  
	__PHYS_OFFSET = _text_ - TEXT_OFFSET  
	_text = KIMAGE_VADDR + TEXT_OFFSET  
	__PHYS_OFFSET = KIMAGE_VADDR  (<- 가상주소와 물리주소가 같다)
	```
- 커널 이미지의 물리주소는 커널 이미지 가상 주소의 시작과 같다.
- 커널 이미지 시작은 2MB로 정렬 되어야 한다.
	> linux-5.1.15\arch\arm64\include\asm\boot.h
	![커널이미지정렬](https://github.com/iamroot16a/study/wiki/image/20190706_134054.png)  


## 4. set_cpu_boot_mode_flag  
- __boot_cpu_mode에 현재 부팅 모드 값을 저장 한다.
	> linux-5.1.15\arch\arm64\include\asm\virt.h
	``` 
	u32 __boot_cpu_mode[2];

	__boot_cpu_mode[0] = 0xe11;

	만약 EL2로 부팅되었다면 다음과 같이 저장 된다.
	__boot_cpu_mode[0] = 0xe12;
	__boot_cpu_mode[1] = 0xe12;
	```

## 5. __create_page_tables  
- 용어 설명
	* PGDIR : Page Global Directory  
	* PUD : Page Upper Directory  
	* PMD : Page Middle Directory  
	* PTE : Page Table Entry
		![변환테이블](https://github.com/iamroot16a/study/wiki/image/20190706_142541.png)
	* TTBR0_EL1 : EL0를 위한 TLB, 유저 주소 공간에서 사용  
	* TTBR1_EL1 : EL1를 위한 TLB, 커널 주소 공간에서 사용  

- 정의된 값들
	* CONFIG_ARM64_PAGE_SHIFT	12	: PAGE_SHIFT determines the page size
	* CONFIG_ARM64_CONT_SHIFT	4   : CONT_SHIFT determines the number of pages which can be tracked together
	* PAGE_SIZE					4K (= 4096 = 1 << 12)
	* VA_BITS					48

- 커널을 위한 페이지 테이블 생성  
	* init_pg_dir :  init page tables. 가상주소를 물리주소와 1:1로 맵핑  
		맵핑 범위 : 커널 이미지 시작부터 끝까지
	* idmap_pg_dir : identity mapping. 가상주소를 물리주소와 1:1로 맵핑  
		맴핑 범위 : __idmap_text_start ~ __idmap_text_end

- SWAPPER_MM_MMUFLAGS
	```  
		#define SWAPPER_PMD_FLAGS	(PMD_TYPE_SECT | PMD_SECT_AF | PMD_SECT_S)
	```
- 커널 컨피그시 설정 사항
	* VA_BITS, MMU Level, Page Size 를 결정 할수 있다.
	* MMU Level
		- 48 비트일 경우
			L0레벨외 다른 레벨의 비트수는 같아야 한다.(가정)  
			![48비트](https://github.com/iamroot16a/study/wiki/image/20190706_212245.png)
		- 48 비트보다 작은 경우
			모든 레벨의 비트수는 같아야 한다.  
			![48비트](https://github.com/iamroot16a/study/wiki/image/20190706_212351.png)

- 가상주소와 물리주소가 1:1 맵핑되는 이유
	* 64비트 전부가 레지스터로 로드가 불가능하여(adr_l등) 하위 4Byte만 로드가 가능하다고 가정 함.  
	* 상위 4Byte는 무시되므로 아래 가상주소와 실제 물리주소가 같아진다.  
	* 단, 부트로더에서 하위 4Byte에 맞도록 커널 이미지를 RAM에 로드한다고 가정한다.  

	```  
	(커널이미지에 할당된 가상주소)
	ffff000010b8d000 g       .text	0000000000000000 __idmap_text_start
	ffff000010b8d658 g       .text	0000000000000000 __idmap_text_end

	ffff000011116000 g       .init.text	0000000000000000 idmap_pg_dir

	ffff00001149d000 g       .bss	0000000000000000 init_pg_dir
	ffff0000114a0000 g       .bss	0000000000000000 init_pg_end
	```

## 6. __cpu_setup  
- 프로세서 초기화  


## 7. __primary_switch  

