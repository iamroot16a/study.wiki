
* head.S의 stext에서 하는일  
    * [preserve_boot_args](#1.-preserve_boot_args)  
    * [el2_setup](#2.-el2_setup)  
    * [Offset 계산](#3.-Offset-계산)  
    * [set_cpu_boot_mode_flag](#4.-set_cpu_boot_mode_flag)  
    * [__create_page_tables](#5.-__create_page_tables)  
    * [__cpu_setup](#6.-__cpu_setup)  
    * [__primary_switch](#7.-__primary_switch)  


## 1. preserve_boot_args  
- 부트 로더에서의 마지막 시스템 상태
    - MMU는 꺼져 있을 것
    - 데이터 캐시는 꺼져 있을 것 (인스트럭션 캐시는 상관없음)
    - X0 레지스터는 FDT(?) 바이너리의 물리 주소를 가리킬 것
- 부트 파라미터 저장
    - 이 파라미터는 부트로더부터 파라미터로서 전달된다.
    - 파라미터로서 전달되는 것은 X0-X3 레지스터에 값이 저장된다는 의미이다.

- boot_args[4] 배열에 부트로더 부터 넘어서 파라미터 4개를 저장 함.
    ``` 
    u64 __cacheline_aligned boot_args[4];

    boot_args[0] = x21; // 파라미터 1 --    Device Tree
    boot_args[0] = x1;  // 파라미터 2
    boot_args[0] = x2;  // 파라미터 3
    boot_args[0] = x3;  // 파라미터 4
    ```



## 2. el2_setup  
- EL2로 진입했을 경우 EL2 설정
- SPsel 을 0x1로 설정



## 3. Offset 계산  
- 커널 이미지의 가상 주소와 물리 주소 사이 오프셋 계산


## 4. set_cpu_boot_mode_flag  


## 5. __create_page_tables  
- 커널을 위한 페이지 테이블 생성
- MMU 활성화



## 6. __cpu_setup  
- 프로세서 초기화


## 7. __primary_switch  

