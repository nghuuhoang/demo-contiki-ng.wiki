![](https://upload.wikimedia.org/wikipedia/vi/c/cd/Logo-hcmut.svg)
# Welcome to the demo-contiki-ng wiki by nghuu.hoang@outlook.com !
## USB on cc2538
By default, everything is configured to use the UART (stdio, border router's SLIP, sniffer's output stream). If you want to change this, these are the relevant lines in contiki-conf.h (0: UART, 1: USB)

`#define USB_SERIAL_CONF_ENABLE	       1 /* enable USB */`

`#define SLIP_ARCH_CONF_USB            1 /** SLIP over UART by default */`

`#define DBG_CONF_USB                  1 /** All debugging over UART by default */`


