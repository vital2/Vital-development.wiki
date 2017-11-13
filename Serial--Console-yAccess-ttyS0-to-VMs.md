Get a console connection to the VM directly on Xen (without noVNC).

1. Configure base image of the VM for console access by editing the ***/etc/default/grub*** file.

   -Ensure that the below configuration lines are in the file.
   
      `GRUB_TIMEOUT=1`

      `GRUB_CMDLINE_LINUX="console=tty1 console=ttyS0,115200"`

      `GRUB_TERMINAL="console serial"`

      `GRUB_SERIAL_COMMAND="serial --speed=115200 --unit=0 --word=8 --parity=no --stop=1"`

  -Update ***/boot/grub/grub.cfg*** with `sudo grub-mkconfig` and `sudo update-grub`.

  -Reboot Server.

2. Use command `xl console dom_id` or `xl create -c file.conf` to connect to VM.
   
