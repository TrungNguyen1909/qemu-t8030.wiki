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