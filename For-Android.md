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
