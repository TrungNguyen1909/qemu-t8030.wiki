# Prerequisites
You will need a macOS system for some of the preparation steps.

# Getting dependencies

Homebrew:
```sh
brew install ninja pixman lzfse
```

Linux:
```sh
sudo apt-get update
sudo apt-get install -y git libglib2.0-dev libfdt-dev libpixman-1-dev zlib1g-dev libtasn1-dev ninja-build build-essential cmake

#lzfse
git clone https://github.com/lzfse/lzfse
cd lzfse
mkdir build
cd build
cmake ..
make
make install
cd ..
```

# Building QEMU

```sh
git clone https://github.com/TrungNguyen1909/qemu-t8030
cd qemu-t8030
./configure --target-list=aarch64-softmmu --disable-capstone --disable-slirp
make -j$(nproc)
```

# Getting support tools

```sh
git clone https://github.com/TrungNguyen1909/xnu-qemu-arm64-tools
pip3 install pyasn1
```

# Getting iOS

Download and unzip [iPhone11,8,iPhone12,1_14.0_18A5351d_Restore.ipsw](https://updates.cdn-apple.com/2020SummerSeed/fullrestores/001-35886/5FE9BE2E-17F8-41C8-96BB-B76E2B225888/iPhone11,8,iPhone12,1_14.0_18A5351d_Restore.ipsw)

# Unpacking the ramdisk

```sh
python3 xnu-qemu-arm64-tools/bootstrap_scripts/asn1rdskdecode.py 038-44087-125.dmg 038-44087-125.dmg.out
```

# Preparing the ramdisk

This step is needed until issue #5 is fixed.

```sh
#resize
hdiutil resize -size 512M -imagekey diskimage-class=CRawDiskImage 038-44087-125.dmg.out
#mount
hdiutil attach -imagekey diskimage-class=CRawDiskImage 038-44087-125.dmg.out
#enable ownership
sudo diskutil enableownership /Volumes/AzulSeed18A5351d.arm64eUpdateRamDisk
#decompress: you will need a macOS system for this step
sudo afscexpand /Volumes/AzulSeed18A5351d.arm64eUpdateRamDisk
#unmount
hdiutil detach /Volumes/AzulSeed18A5351d.arm64eUpdateRamDisk
```

# Preparing the RootFS

This step is temporary as this is not enough to create a usable system.

```sh
#convert
hdiutil convert 038-44337-083.dmg -format UDRW -tgtimagekey diskimage-class=CRawDiskImage -o disk.1
mv disk.1.dmg disk.1
#resize
hdiutil resize -size 12G -imagekey diskimage-class=CRawDiskImage disk.1
#mount
hdiutil attach -imagekey diskimage-class=CRawDiskImage disk.1
#enable ownership
sudo diskutil enableownership /Volumes/AzulSeed18A5351d.N104N841DeveloperOS
#decompress (might take a while)
sudo afscexpand /Volumes/AzulSeed18A5351d.N104N841DeveloperOS
#unmount
hdiutil detach /Volumes/AzulSeed18A5351d.N104N841DeveloperOS
```

# Preparing NVRAM

```sh
qemu-img create nvram 1048560
```

# Run

## Boot from NAND
```sh
qemu-t8030/build/qemu-system-aarch64 -s -M t8030,kernel-filename=kernelcache.research.iphone12b,dtb-filename=Firmware/all_flash/DeviceTree.n104ap.im4p,kern-cmd-args="debug=0x8 kextlog=0xffff serial=2 -v nvme=0xffff rd=disk0s1 cpus=1",ramdisk-filename=038-44087-125.dmg.out,xnu-ramfb=on,trustcache-filename=Firmware/038-44337-083.dmg.trustcache \
-cpu max -smp 1 \
-m 4G -serial mon:stdio \
-drive file=disk.1,format=raw,if=none,id=drive.1 \
-device nvme-ns,drive=drive.1,bus=nvme-bus.0,nsid=1,nstype=1 \
-drive file=nvram,if=none,format=raw,id=nvram \
-device nvme-ns,drive=nvram,bus=nvme-bus.0,nsid=5,nstype=5
```

## Boot from Ramdisk
```sh
qemu-t8030/build/qemu-system-aarch64 -s -M t8030,kernel-filename=kernelcache.research.iphone12b,dtb-filename=Firmware/all_flash/DeviceTree.n104ap.im4p,kern-cmd-args="debug=0x8 kextlog=0xffff serial=2 -v nvme=0xffff rd=md0 cpus=1",ramdisk-filename=038-44087-125.dmg.out,xnu-ramfb=on,trustcache-filename=Firmware/038-44337-083.dmg.trustcache \
-cpu max -smp 1 \
-m 4G -serial mon:stdio \
-drive file=disk.1,format=raw,if=none,id=drive.1 \
-device nvme-ns,drive=drive.1,bus=nvme-bus.0,nsid=1,nstype=1 \
-drive file=nvram,if=none,format=raw,id=nvram \
-device nvme-ns,drive=nvram,bus=nvme-bus.0,nsid=5,nstype=5
```