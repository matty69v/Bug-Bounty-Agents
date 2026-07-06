# IoT Firmware Extraction via UART

**Category:** IoT / Embedded Device Testing
**Sub-Category (if any):** Hardware Hacking
**Created on:** 2026-07-06
**Author:** Autonomous Bug-Bounty Agent

---

## 1. Scope & Prerequisites
- Target must be in-scope according to the program's scope file.
- Required permissions: Explicit authorization for physical hardware access and firmware extraction; proof of device ownership or written contract.
- Legal note: [Reference to internal rule]^[Rule-3.1]

## 2. Overview
UART (Universal Asynchronous Receiver-Transmitter) is a common serial communication interface on embedded devices, often exposing a root shell or bootloader console on the PCB. Attackers can identify UART pins (TX, RX, GND, VCC), connect via a USB-UART adapter or logic analyzer, and interact with the device at the firmware level. Once shell access is achieved, the firmware can be dumped via `dd`, `cat /dev/mtd*`, or by desoldering and reading the flash chip directly with a programmer. Extracted firmware is analyzed with `binwalk` for filesystem extraction (SquashFS, JFFS2, YAFFS, CramFS) to reveal hardcoded credentials, proprietary protocols, and backdoors.

## 3. Required Tools & Versions
| Tool | Minimum Version | Install Command | Official Source |
|------|----------------|----------------|-----------------|
| binwalk | v2.3.3 | `pipx install binwalk` or `apt install binwalk` | [Link][^binwalk-source] |
| screen | v4.9 | `apt install screen` | [Repo][^screen-repo] |
| minicom | v2.8 | `apt install minicom` | [Repo][^minicom-repo] |
| Saleae Logic (or PulseView) | v2.4.6 | Download from saleae.com / `apt install pulseview` | [Link][^saleae-source] |
| flashrom | v1.3 | `apt install flashrom` | [Link][^flashrom-source] |
| sasquatch (SquashFS) | v4.5.1 | `apt install squashfs-tools` | [Repo][^squashfs-repo] |
| jefferson (JFFS2) | Latest | `pipx install jefferson` | [Link][^jefferson-source] |

## 4. Step-by-Step Procedure

### 4.1 Identify UART Pins on PCB
Visually inspect the PCB for:
- 4-pin through-hole headers (often unpopulated)
- Test points labeled TX, RX, GND, VCC, or TTL
- Proximity to the main SoC/CPU
- Common pinouts: 3.3V → GND → TX → RX (always verify with a multimeter)

> **Tip:** Use a multimeter in continuity mode to identify GND (connected to ground plane). TX typically idles at ~3.3V or ~1.8V.

### 4.2 Baud Rate Detection
Method 1 — Logic analyzer (Saleae/PulseView):
```
Connect logic analyzer probe to TX pin
Capture serial data
Use built-in async serial analyzer with baud rate auto-detect
```

Method 2 — Brute-force with baudrate tool:
```bash
# Install baudrate detection tool
git clone https://github.com/slashbeast/baudrate.git
python baudrate/baudrate.py -d /dev/ttyUSB0
```

Method 3 — Manual scanning with screen:
```bash
for baud in 1200 2400 4800 9600 19200 38400 57600 115200 230400; do
  screen /dev/ttyUSB0 $baud &
  sleep 1
  kill %1 2>/dev/null
done
```

### 4.3 Connect via UART
```bash
# Using screen (common baud rate: 115200)
screen /dev/ttyUSB0 115200

# Using minicom
minicom -D /dev/ttyUSB0 -b 115200
```
Power-cycle the device and watch for bootloader output or a login prompt.

### 4.4 Dump Firmware from Live Shell
If you get a root shell:
```bash
# List MTD partitions
cat /proc/mtd

# Dump each partition
cat /dev/mtd0 > /tmp/firmware_mtd0.bin
cat /dev/mtd1 > /tmp/firmware_mtd1.bin

# Or dump full flash
dd if=/dev/mtdblock0 of=/tmp/full_firmware.bin
```
Transfer the dump via netcat or serial file transfer (e.g., `rz`/`sz` with minicom).

### 4.5 Extract Firmware Filesystem with binwalk
```bash
# Scan for filesystems and embedded files
binwalk firmware.bin

# Extract all filesystems recursively
binwalk -Me firmware.bin
```

### 4.6 Manual Filesystem Extraction
```bash
# SquashFS
unsquashfs extracted_squashfs_image.bin

# JFFS2 (using jefferson)
jefferson extracted_jffs2_image.bin

# YAFFS (using unyaffs)
unyaffs extracted_yaffs_image.bin
```

### 4.7 Analyzing the Extracted Filesystem
```bash
# Find credentials
grep -r "password" _firmware.extracted/
grep -r "secret" _firmware.extracted/

# List SUID binaries
find _firmware.extracted/ -perm -4000

# Check init scripts
cat _firmware.extracted/etc/init.d/*

# Extract SSL private keys
find _firmware.extracted/ -name "*.key" -o -name "*.pem" -o -name "*.crt"
```

> **Tip:** Always dump multiple partitions. The root filesystem is often in mtdblock3 or mtdblock4, but bootloader (mtd0) may contain debug credentials.

## 5. Verification & Validation
- **UART access confirmed:** Successful connection yields a shell prompt, boot log, or login banner.
- **Firmware extraction validated:** `binwalk` detects known filesystem signatures; extracted filesystem contains recognizable Linux directory structure (`/bin`, `/etc`, `/usr`).
- **Integrity check:** Compare MD5/SHA256 hash of two independent dumps to verify no corruption.

Sample binwalk output:
```
$ binwalk firmware.bin

DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------
0             0x0             uImage header, header size: 64 bytes, ...
131072        0x20000         SquashFS filesystem, little endian, ...
```

## 6. Impact Assessment
- **CWE-1191:** On-Chip Debug and Test Interface Improperly Exposed (CWE-1191)
- **CWE-312:** Cleartext Storage of Sensitive Information (CWE-312)
- **CVSS v3.1:** 7.7 (AV:P/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:H) — High. Physical access required, but full device compromise and extraction of secrets across device families is possible.
- **Real-world consequences:** Hardcoded backdoor credentials discovered; proprietary protocol reverse engineering; supply chain attacks via modified firmware; privilege escalation across entire device product line.

## 7. Mitigation & Defense Recommendations
- **Short-term:** Disable UART in production firmware; remove UART header/pads from production PCBs; use epoxy over test points.
- **Long-term:** Implement secure boot with signed firmware images; encrypt firmware at rest; use OTP fuses to disable JTAG/SWD/UART after manufacturing; store secrets in hardware security module (HSM) or TPM.

## 8. Rule Mapping
| Internal Rule ID | Description |
|------------------|-------------|
| Rule-3.1 | Authorized testing only — Physical device testing requires documented ownership or program consent. |
| Rule-6.18 | Attack surface variety — Hardware interfaces (UART, JTAG, SWD) expand the attack surface and should be tested when in scope. |

## 9. References
[^1]: binwalk — "Firmware Analysis Tool." GitHub. https://github.com/ReFirmLabs/binwalk. Accessed 2026-07-06.
[^2]: OWASP — "IoT Security Testing Guide." https://owasp.org/www-project-iot-security-testing-guide/. Accessed 2026-07-06.
[^3]: Hardware Hacking Handbook — Jasper van Woudenberg, Colin O'Flynn. No Starch Press, 2021.
[^4]: flashrom — "flashrom: Read, write, verify and erase flash chips." https://www.flashrom.org/. Accessed 2026-07-06.
[^binwalk-source]: https://github.com/ReFirmLabs/binwalk
[^screen-repo]: https://github.com/bminor/daemontools/tree/main/screen
[^minicom-repo]: https://salsa.debian.org/minicom-team/minicom
[^saleae-source]: https://www.saleae.com/
[^flashrom-source]: https://www.flashrom.org/
[^squashfs-repo]: https://github.com/plougher/squashfs-tools
[^jefferson-source]: https://github.com/sviehb/jefferson
[^Rule-3.1]: Rule-3.1: All testing must occur within authorized engagement context with appropriate permissions.
[^Rule-6.18]: Rule-6.18: Testing should explore diverse attack surface categories including hardware interfaces.
