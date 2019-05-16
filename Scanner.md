&nbsp;

In this post I will describe how to install and configure a Brother printer/scanner on Arch Linux. The described method should be applicable for most of Brother devices. 

&nbsp;

1. [Installation](#installation)
1. [Configuration](#configuration)
1. [Enable printing](#enable-printing)
1. [Enable scanning](#enable-scanning)


&nbsp;


Installation
--

Install Cups libraries

```bash
pacman -S cups
```

Enable cups so it starts with system boot
```bash
systemctl enable org.cups.cupsd.service
systemctl daemon-reload
```

Start CUPS
```bash
systemctl start org.cups.cupsd.service
```

Open the CUPS interface from this URL (http://localhost:631/admin) and log in as ```root``` with your root password.


&nbsp;


Enable printing
--
- Go to System **Settings** --> **Devices** --> **Printers**
- Click **Unlock** on top-right-corner and enter your password
- Click **Add**  
- Enter the IP address in the search field: ```192.168.1.27```
- The system should now have found your printer.
- Select the printer: ```XXX-Printer```
- Click **Apply** to finish.

You should now see the new printer in your list of available printers.


&nbsp;


Enable scanning
--

### Install sane
```
pacman -Syu sane
```

### Verify sane
Now you can try to see if sane recognizes your scanner
```
$ scanimage -L
```

If it doesn't recognizes your scanner, see [SANE/Scanner-specific problems](https://wiki.archlinux.org/index.php/SANE/Scanner-specific_problems#Brother) for further instructions.

&nbsp;

It didn't work for me. So I had to install [**`brscan4`**](https://aur.archlinux.org/packages/brscan4/) driver. To find the right driver for your scanner, search for your model at the [Brother Linux scanner page](http://support.brother.com/g/s/id/linux/en/download_scn.html)
```
yay -S brscan4
```

Now, the scanner should be recognized by SANE.


&nbsp;


Network Scanners
--

For network scanners, Brother provides a different configuration tool for each [brscan version](https://wiki.archlinux.org/index.php/SANE/Scanner-specific_problems#Brother):
```
sudo brsaneconfig4 -a name=MFC-J470DW model=MFC-J470DW ip=192.168.1.27
```

Now your network scanner should be working. You can verify it by opening **Simple Scan** application. if you have not installed any scanning applications, you can test your scanner with this command:
```
scanimage -L
```
