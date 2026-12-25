# Example iPXE Menu Entry

This example adds an Ubuntu 26.04 flashing option to an existing iPXE menu. The
ellipsis lines represent menu entries omitted from the example.

```ipxe
...

:main_menu
item ubuntu-26.04-flash     Ubuntu 26.04 (flash)

...

:ubuntu-26.04-flash
set base http://10.0.0.6/ubuntu-26.04-flash
kernel ${base}/ubuntu-26.04.vmlinuz \
    img=${base}/ubuntu-26.04.raw.gz \
    init=/init console=ttyS0,115200n8 console=tty0 \
    net.ifnames=0 biosdevname=0
initrd ${base}/ubuntu-26.04.initrd
boot
```
