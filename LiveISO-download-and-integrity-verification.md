### LiveISO download and integrity verification

```bash

wget https://github.com/kan-linux/kan/releases/download/v0.3.1/kan-linux-0.3.1-x86_64.iso
wget https://github.com/kan-linux/kan/releases/download/v0.3.1/kan-linux-0.3.1-x86_64.iso.sha256

```

You can verify the downloaded LiveISO image with the SHA256 checksum.

```bash
sha256sum -c kan-linux-0.3.1-x86_64.iso.sha256
```

If the output shows `OK`, the file is intact.
```bash
$ sha256sum -c kan-linux-0.3.1-x86_64.iso.sha256 
kan-linux-0.3.1-x86_64.iso: OK
```