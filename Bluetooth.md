To connect the headphone:

1. Install required packages:
    ```sh
    $ sudo pacman -S bluez bluez-utils 
    ```
1. Start/enable **```bluetooth.service```**
   ```
   systemctl enable bluetooth.service
   systemctl start bluetooth.service
   ```

1. Reboot PC to apply changes