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
kernel, rootfs 경로 확인
```
ls output/images/
```

## QEMU 실행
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
Machine model: linux,dummy-virt
efi: Getting EFI parameters from FDT:
efi: UEFI not found.
On node 0 totalpages: 262144
  DMA32 zone: 4096 pages used for memmap
  DMA32 zone: 0 pages reserved
  DMA32 zone: 262144 pages, LIFO batch:63
psci: probing for conduit method from DT.
psci: PSCIv0.2 detected in firmware.
psci: Using standard PSCI v0.2 function IDs
psci: Trusted OS migration not required
random: get_random_bytes called from start_kernel+0xac/0x3ec with crng_init=0
percpu: Embedded 22 pages/cpu s50456 r8192 d31464 u90112
pcpu-alloc: s50456 r8192 d31464 u90112 alloc=22*4096
pcpu-alloc: [0] 0 
Detected PIPT I-cache on CPU0
CPU features: detected: ARM erratum 832075
CPU features: detected: EL2 vector hardening
Built 1 zonelists, mobility grouping on.  Total pages: 258048
Kernel command line: rw root=/dev/vda console=ttyAMA0 loglevel=8 rootwait fsck.repair=yes memtest=1
Dentry cache hash table entries: 131072 (order: 8, 1048576 bytes)
Inode-cache hash table entries: 65536 (order: 7, 524288 bytes)
Memory: 1020960K/1048576K available (4988K kernel code, 338K rwdata, 1052K rodata, 640K init, 306K bss, 27616K reserved, 0K cma-reserved)
SLUB: HWalign=64, Order=0-3, MinObjects=0, CPUs=1, Nodes=1
rcu: Hierarchical RCU implementation.
rcu: 	RCU restricting CPUs from NR_CPUS=256 to nr_cpu_ids=1.
rcu: RCU calculated value of scheduler-enlistment delay is 25 jiffies.
rcu: Adjusting geometry for rcu_fanout_leaf=16, nr_cpu_ids=1
NR_IRQS: 64, nr_irqs: 64, preallocated irqs: 0
arch_timer: cp15 timer(s) running at 62.50MHz (virt).
clocksource: arch_sys_counter: mask: 0xffffffffffffff max_cycles: 0x1cd42e208c, max_idle_ns: 881590405314 ns
sched_clock: 56 bits at 62MHz, resolution 16ns, wraps every 4398046511096ns
Console: colour dummy device 80x25
Calibrating delay loop (skipped), value calculated using timer frequency.. 125.00 BogoMIPS (lpj=250000)
pid_max: default: 32768 minimum: 301
Mount-cache hash table entries: 2048 (order: 2, 16384 bytes)
Mountpoint-cache hash table entries: 2048 (order: 2, 16384 bytes)
*** VALIDATE proc ***
*** VALIDATE cgroup1 ***
*** VALIDATE cgroup2 ***
ASID allocator initialised with 32768 entries
rcu: Hierarchical SRCU implementation.
EFI services will not be available.
smp: Bringing up secondary CPUs ...
smp: Brought up 1 node, 1 CPU
SMP: Total of 1 processors activated.
CPU features: detected: 32-bit EL0 Support
CPU features: detected: CRC32 instructions
CPU: All CPU(s) started at EL1
alternatives: patching kernel code
devtmpfs: initialized
clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 7645041785100000 ns
futex hash table entries: 256 (order: 2, 16384 bytes)
DMI not present or invalid.
NET: Registered protocol family 16
vdso: 2 pages (1 code @ (____ptrval____), 1 data @ (____ptrval____))
hw-breakpoint: found 6 breakpoint and 4 watchpoint registers.
DMA: preallocated 256 KiB pool for atomic allocations
Serial: AMBA PL011 UART driver
9000000.pl011: ttyAMA0 at MMIO 0x9000000 (irq = 39, base_baud = 0) is a PL011 rev1
printk: console [ttyAMA0] enabled
SCSI subsystem initialized
libata version 3.00 loaded.
clocksource: Switched to clocksource arch_sys_counter
NET: Registered protocol family 2
tcp_listen_portaddr_hash hash table entries: 512 (order: 1, 8192 bytes)
TCP established hash table entries: 8192 (order: 4, 65536 bytes)
TCP bind hash table entries: 8192 (order: 5, 131072 bytes)
TCP: Hash tables configured (established 8192 bind 8192)
UDP hash table entries: 512 (order: 2, 16384 bytes)
UDP-Lite hash table entries: 512 (order: 2, 16384 bytes)
NET: Registered protocol family 1
hw perfevents: enabled with armv8_pmuv3 PMU driver, 1 counters available
workingset: timestamp_bits=62 max_order=18 bucket_order=0
Block layer SCSI generic (bsg) driver version 0.4 loaded (major 252)
io scheduler mq-deadline registered
io scheduler kyber registered
cacheinfo: Unable to detect cache hierarchy for CPU 0
virtio_blk virtio1: [vda] 122880 512-byte logical blocks (62.9 MB/60.0 MiB)
NET: Registered protocol family 10
Segment Routing with IPv6
sit: IPv6, IPv4 and MPLS over IPv4 tunneling driver
NET: Registered protocol family 17
NET: Registered protocol family 15
registered taskstats version 1
hctosys: unable to open rtc device (rtc0)
EXT4-fs (vda): mounted filesystem with ordered data mode. Opts: (null)
VFS: Mounted root (ext4 filesystem) on device 254:0.
devtmpfs: mounted
Freeing unused kernel memory: 640K
Run /sbin/init as init process
EXT4-fs (vda): re-mounted. Opts: (null)
Starting syslogd: OK
Starting klogd: OK
Initializing random number generator... random: dd: uninitialized urandom read (512 bytes read)
done.
Starting network: udhcpc: started, v1.30.1
IPv6: ADDRCONF(NETDEV_CHANGE): eth0: link becomes ready
udhcpc: sending discover
udhcpc: sending select for 10.0.2.15
udhcpc: lease of 10.0.2.15 obtained, lease time 86400
deleting routers
adding dns 10.0.2.3
OK

Welcome to Buildroot
buildroot login:
```