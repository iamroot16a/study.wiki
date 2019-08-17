> [[HOME]](https://github.com/iamroot16a/study/wiki/home)  

## 0. 개요
직접 빌드한 kernel과 rootfs을 가지고 arm64 머신을 에뮬레이션 합니다. 또한 GDB를 사용해서 빌드한 kernel을 line by line으로 분석합니다.

## 1. 시스템 환경
이 문서는 Ubuntu 18.04에서 진행되었음을 알려드립니다.

## 2. 필수 패키지 설치
```  
sudo apt install git libncurses-dev
```

## 3. buildroot 다운로드
최신커널 분석을 위해 2019.05.x 버전을 받습니다. 이전버전을 받을 경우 커널 5.1로 빌드가 안됩니다.
```
git clone https://github.com/buildroot/buildroot.git -b 2019.05.x
cd buildroot
```

## 4. Build the buildroot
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