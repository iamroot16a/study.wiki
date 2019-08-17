> [[HOME]](https://github.com/iamroot16a/study/wiki/home)  

## 0. 개요
직접 빌드한 kernel과 rootfs을 가지고 arm64 머신을 에뮬레이션 합니다. 또한 GDB를 사용해서 빌드한 kernel을 line by line으로 분석합니다.

## 1. 시스템 환경
이 문서는 Ubuntu 18.04에서 진행되었음을 알려드립니다.

## 2. 필수 패키지 설치
```  
sudo apt install git libncurses-dev qemu-system-arm
```

## 3. Build the buildroot
### Buildroot 다운로드
최신커널 분석을 위해 2019.05.x 버전을 받습니다. 이전버전을 받을 경우 커널 5.1로 빌드가 안됩니다.
```
git clone https://github.com/buildroot/buildroot.git -b 2019.05.x
cd buildroot
```

### python
Buildroot를 빌드할때 특정 부분에서 python을 이요하는 것 같습니다. python이 없으면 빌드 과정에서 에러가 발생됩니다.
그런데, ubuntu 18.04에서는 "/usr/bin/python"이 없고 "/usr/bin/python3"만 있어서 아래와 같은 명령으로 소프트링크를 걸어줍니다.
```
sudo update-alternatives --install /usr/bin/python python /usr/bin/python3 0
```

### virt 머신으로 defalut config 구성
configs 폴더에 여러 default config 파일이 있습니다. 이중에서 우리는 아래와 같이 64bit arm 가상머신으로 구성합니다.
```
make qemu_aarch64_virt_defconfig
```

### kernel 5.1분석을 위해 configuration 변경
```
make menuconfig
```
아래와 같이 3가지를 변경해주고 저장합니다.
```
Toolchain --->
    Toolchain type (Buildroot toolchain) --->
        (X) External toolchain
    Toolchain --->
        (X) Linaro AArch64 2018.05
Kernel --->
    Kernel Version --->
        Latest version (5.1)
```

### Build
아래와 같은 명령으로 빌드를 하게되면 시스템에 따라 약 15~30분정도 시간이 걸립니다. 제 가상머신의 코어는 4개라서 -j5옵션을 주었습니다.
```
make -j5
```
### kernel, rootfs 경로 확인
나중에 qemu 실행과 gdb실행을 위해 경로를 확인해둡니다. 빌드한 kernel, rootfs 이미지는 아래 경로에 있습니다.
kernel : Image
rootfs : rootfs.ext4
```
ls output/images/
```
### toolchain, kernel source 경로 확인
toolchain과 kernel source는 아래 경로에 있습니다.
```
ls output/host/bin/
ls output/build/linux-5.1.16/
```

## 4 QEMU 실행
빌드한 kernel, rootfs를 가지고 QEMU를 실행합니다. 옵션이 많으니 스크립트를 만들어서 실행하겠습니다.
###run_qemu.sh 파일을 만들어서 아래 내용을 복사합니다.
```
#!/bin/bash

qemu-system-aarch64 \
         -kernel ./buildroot/output/images/Image \
         -M virt \
         -smp 1 -m 1024 -cpu cortex-a57 \
         -append "rw root=/dev/vda console=ttyAMA0 loglevel=8 rootwait fsck.repair=yes memtest=1" \
         -drive file=./buildroot/output/images/rootfs.ext4,if=none,id=hd0 \
         -device virtio-blk-device,drive=hd0 \
         -netdev user,id=net0,hostfwd=tcp::5022-:22 \
         -device virtio-net-device,netdev=net0 \
         -no-reboot \
         --nographic \
```
만들어준 스크립트를 실행할 수 있게 만들어준후, 실행합니다.
```
chmod +x run_qemu.sh
./run_qemu.sh
```
아래는 정상적으로 부팅하는 로그입니다. login id는 root입니다.
```
parallels@parallels:~/work$ ./run_qemu.sh 
WARNING: Image format was not specified for './buildroot/output/images/rootfs.ext4' and probing guessed raw.
         Automatically detecting the format is dangerous for raw images, write operations on block 0 will be restricted.
         Specify the 'raw' format explicitly to remove the restrictions.
Booting Linux on physical CPU 0x0000000000 [0x411fd070]
Linux version 5.1.16 (parallels@parallels) (gcc version 7.4.1 20181213 [linaro-7.4-2019.02 revision 56ec6f6b99cc167ff0c2f8e1a2eed33b1edc85d4] (Linaro GCC 7.4-2019.02)) #1 SMP Sat Aug 17 01:19:45 KST 2019
...
...
...
udhcpc: lease of 10.0.2.15 obtained, lease time 86400
deleting routers
adding dns 10.0.2.3
OK

Welcome to Buildroot
buildroot login:
```

## 5. GDB
GDB 사용에는 두가지 과정이 필요합니다. 하나는 qemu실행할때 -s -S옵션을 사용해서 gdb server를 만들어주는 것이고, 나머지 하나는 toolchain의 gdb를 사용해서 해당 서버에 연결하는 과정입니다. 우선 터미널 두개를 띄워놓고 한곳에서는 qemu실행을, 한곳에서는 gdb를 실행하겠습니다.
### QEMU with GDB
터미널 하나를 띄웁니다. 그리고 아래와 같이 위에서 qemu실행했던 스크립트에서 마지막 뒤에 -s -S옵션을 붙여줍니다.
```
#!/bin/bash

qemu-system-aarch64 \
         -kernel ./buildroot/output/images/Image \
         -M virt \
         -smp 1 -m 1024 -cpu cortex-a57 \
         -append "rw root=/dev/vda console=ttyAMA0 loglevel=8 rootwait fsck.repair=yes memtest=1" \
         -drive file=./buildroot/output/images/rootfs.ext4,if=none,id=hd0 \
         -device virtio-blk-device,drive=hd0 \
         -netdev user,id=net0,hostfwd=tcp::5022-:22 \
         -device virtio-net-device,netdev=net0 \
         -no-reboot \
         --nographic \
         -s -S
```
### Run GDB
터미널 하나를 더 띄워줍니다. 그리고 "buildroot/output/host/bin/" 폴더에 "aarch64-linux-gnu-gdb"를 vmlinux와 함께 실행합니다.
저는 buildroot의 루트디렉터리에서 실행한다고 가정하였습니다.
```
./output/host/bin/aarch64-linux-gnu-gdb output/build/linux-5.1.16/vmlinux
```
그런다음 아래와 같이 연결해줍니다.
```
(gdb) target remote 1234
```

### Source driving
이제 GDB사용을 위한 모든 준비과정이 끝났습니다. head.S 및 start_kernel로 이동해보겠습니다.
처음 gdb가 실행되면 0x40000000 번지에 위치하게 됩니다. register 정보와 asm 코드를 확인하기 위해 두개의 레이아웃을 띄웁니다.
```
(gdb) layout asm
(gdb) layout regs
```
info win 명령으로 현재 떠있는 윈도우를 확인해보면 아래와 같습니다.
```
(gdb) info win
        asm      (17 lines) <has focus>
        regs     (17 lines)
        cmd      (16 lines)
(gdb)
```
여기서 사용자의 터미널 해상도에 따라 register값이 몇개 짤릴 수 있습니다. 이럴경우에는 아래와 같이 register의 layout을 좀더 늘려줍니다.
```
(gdb) winheight regs +3
```

다음 명령으로 이동하기 위해 ni(next instruction)
```
(gdb) ni
```

regster의 값을 확인하기 위해 p 
```
(gdb) p $x0
(gdb) p/x $x0
```

b(banch), c(continue) 명령으로 start_kernel로 점프
```
(gdb) b start_kernel
(gdb) c
```