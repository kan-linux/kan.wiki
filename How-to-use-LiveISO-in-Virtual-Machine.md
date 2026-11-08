## How to use LiveISO in Virtual Machine

### Launch LiveISO

You can try the LiveISO on your favorite Linux OS (make sure [QEMU](https://www.qemu.org/docs/master/) is installed).

```bash

qemu-system-x86_64 -enable-kvm -cpu host -m 4G -smp 2  -cdrom kan-linux-0.3.0-x86_64.iso -device virtio-vga-gl,xres=1920,yres=1080 -display gtk,gl=on  -smbios type=1,manufacturer="kan-linux",product="kan-linux 0.3.0",version="0.3.0" -usb -device usb-tablet -audiodev pa,id=audio0,out.buffer-length=100000,in.buffer-length=100000,timer-period=1000 -device intel-hda -device hda-duplex,audiodev=audio0 -netdev user,id=net0,hostfwd=tcp::2222-:22 -device virtio-net-pci,netdev=net0

```

### Install Kan-Linux to virtual disk

- Create virtual disk

```bash
qemu-img create -f qcow2 kanlinux.qcow2 20G
```

- Launch LiveISO with the virtual disk

```bash
qemu-system-x86_64 -enable-kvm -cpu host -m 4G -smp 2 -drive file=kanlinux.qcow2,format=qcow2,if=virtio -cdrom kan-linux-0.3.0-x86_64.iso -boot d -device virtio-vga-gl,xres=1920,yres=1080 -display gtk,gl=on -smbios type=1,manufacturer=Kan-Linux,product=Kan-Linux 0.3.0,version=0.3.0 -usb -device usb-tablet -audiodev pa,id=audio0,out.buffer-length=100000,in.buffer-length=100000,timer-period=1000 -device intel-hda -device hda-duplex,audiodev=audio0 -netdev user,id=net0,hostfwd=tcp::2222-:22 -device virtio-net-pci,netdev=net0
```

- Install Kan-Linux to the virtual disk from LiveISO

<img width="641" height="482" alt="Screenshot From 2026-10-31 09-28-43" src="https://github.com/user-attachments/assets/f4a3a4d1-1618-4646-911f-ecb29390a188" />


- Launch the installed Kan-Linux from the virtual disk

```bash

qemu-system-x86_64 -enable-kvm -cpu host -m 4G -smp 2 -drive file=kanlinux.qcow2,format=qcow2,if=virtio -device virtio-vga-gl,xres=1920,yres=1080 -display gtk,gl=on -smbios type=1,manufacturer=Kan-Linux,product=Kan-Linux 0.3.0,version=0.3.0 -usb -device usb-tablet -audiodev pa,id=audio0,out.buffer-length=100000,in.buffer-length=100000,timer-period=1000 -device intel-hda -device hda-duplex,audiodev=audio0 -netdev user,id=net0,hostfwd=tcp::2222-:22 -device virtio-net-pci,netdev=net0
```



## Screenshots

### During installation (behaving the same in virtual machines and on physical x86‑64 laptops and PCs)

<img width="641" height="482" alt="Screenshot From 2026-10-31 09-20-42" src="https://github.com/user-attachments/assets/b3f7249e-6005-4a99-9b47-b34edffe96e8" />
<img width="641" height="482" alt="Screenshot From 2026-10-31 09-20-58" src="https://github.com/user-attachments/assets/ed72cd14-95c8-4c7f-ae50-79de795b614d" />
<img width="641" height="482" alt="Screenshot From 2026-10-31 09-21-12" src="https://github.com/user-attachments/assets/5b7f3837-eed3-44aa-ac09-1c187921674e" />
<img width="641" height="482" alt="Screenshot From 2026-10-31 09-22-32" src="https://github.com/user-attachments/assets/eb12d4c3-2dc1-43ee-9483-0b66308bfb2b" />