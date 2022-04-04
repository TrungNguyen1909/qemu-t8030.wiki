# Fuzzing
For fuzzing, we dedicated a separate branch `fuzz` for this purpose. This aimed to avoid unrelated changes that might slow down the process.

## Input
AFL supplies input through stdin. In `softmmu/main.c`, we move it to fd 9 (avoid interference with serial console).

## USB Fuzzing design

Our attempt to fuzz iOS USB device-mode driver is mostly contained in the `hw/usb/hcd-fuzz.c` file.
This is a USB host controller that simply reads a USB packet and send it to the connected device (dwc2) in most cases.
Below is our fuzzing cycle for USB.

| ![qemu-t8030-usb-fuzzing](https://user-images.githubusercontent.com/22745058/161464455-974a1442-ee47-429e-8f2c-27b3db2a5b29.jpg) |
|:--:|
| *Our USB fuzzing cycle* |

| ![](https://user-images.githubusercontent.com/22745058/161466003-4223255f-b5d4-4a37-9725-66af7f8b7de5.png) |
|:--:|
| *AFL fuzzing USB* |

## Syscall Fuzzing design

Our syscall fuzzing setup includes a simple userspace program that reads input from AFL and calls `socket`, `setsockopt`, `connect` and `disconnectx` syscalls.

When `sock-fuzz` is launched, it stopped the CPU for the user to create a snapshot of the machine state.

When running under AFL supervision, the snapshot is restored and `sock-fuzz` continues. A fuzzing cycle is started.
When the end of the input file is reached, it stopped the CPU so that AFL can get the status.

`sock-fuzz` communicates with the outside using ARM `hint` syscalls. These are implemented in `target/arm/helper-a64.c`.

Below is our fuzzing cycle for syscall fuzzing.

| ![qemu-t8030-syscall-fuzzing](https://user-images.githubusercontent.com/22745058/161465794-2ee7fc95-6646-4ca2-95fc-f0ad78e13fe2.jpg) |
|:--:|
| *Our Syscall fuzzing cycle* |

| ![](https://user-images.githubusercontent.com/22745058/161466396-366b6790-0282-4919-b0db-54ab381f187b.png) |
|:--:|
| *AFL fuzzing socket syscalls* |

 