Install Brother HL-2360DW series driver

```bash
yay -S brother-hll2360d
```
Install Brother MFC-J470DW driver
```bash
yay -S brother-mfc-j470dw
```

Install Cups libraries

```bash
yay -S libcups
pacman -S cups cups-filters ghostscript gsfonts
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

Open the CUPS interface from this URL (http://localhost:631/admin) and log in as root. Here you can add and configure your printer.