1. Create
  - `jni/usb/`
  - `jni/usb/Android.mk`
  - `jni/usb/copied_from_libusb_c.h`
  - `jni/usb/demo-libusb.cpp`
1. Download libusb-1.0 to `jni/usb/libusb`
1. `cd jni/usb/libusb && ./configure`
1. Copy macros from Linux `sys/time.h` (Linux, not Android) to `jni/usb/libusb/config.h`
  - `TIMEVAL_TO_TIMESPEC`
  - `TIMESPEC_TO_TIMEVAL`
1. In Android.mk `LOCAL_CFLAGS += -DHAVE_PTHREADS`
1. In Android.mk `LOCAL_CFLAGS += -DLIBUSB_DESCRIBE=\"1.0.9-28-g7634714\"`
1. In `jni/usb/libusb/libusb/os/linux_usbfs.c`, return early from `op_init` fn.