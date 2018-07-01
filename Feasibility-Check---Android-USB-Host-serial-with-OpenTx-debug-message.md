##  Android App
* https://play.google.com/store/apps/details?id=co.com.USBHostCommunication
## Cable
* OTG cable is required
https://www.amazon.com/Micro-USB-OTG-Adapter-Cable/dp/B00D8YZ2SA
## How to
* Install App above
* OpenTx 2.2.x recompiled with USB serial & Debug out option
* Connect with OpenTx device with Android phone via OTG cable.
* Check connection

## Aditional information.
OpenTx device could detected as 3 different USB devices

`#define USBD_MSC_PID                        0x5720`
`#define USBD_MSC_CONFIGURATION_FS_STRING    "MSC Config"`
`#define USBD_MSC_INTERFACE_FS_STRING        "MSC Interface"`

`#define USBD_HID_PID                        0x5710`
`#define USBD_HID_PRODUCT_FS_STRING          USB_NAME " Joystick"`
`#define USBD_HID_CONFIGURATION_FS_STRING    "HID Config"`
`#define USBD_HID_INTERFACE_FS_STRING        "HID Interface"`

`#define USBD_CDC_PID                        0x5740      // do not change, this ID is used by the ST USB driver for Windows`
`#define USBD_CDC_PRODUCT_FS_STRING          USB_NAME " Serial Port"`
`#define USBD_CDC_CONFIGURATION_FS_STRING    "VSP Config"`
`#define USBD_CDC_INTERFACE_FS_STRING        "VSP Interface"`

## Additional information link
USB Host
http://eminentstar.tistory.com/29

Android UI
https://github.com/wasabeef/awesome-android-ui

