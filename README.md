# 2.5-Inch SATA SSD: Compatibility, Speed & Buying Guide

![2.5-inch SATA SSD](ssd-github-social-1280x640.png)

A quick reference for upgrading a laptop or desktop with a 2.5-inch SATA SSD.
Full guide: https://ssdguides.com/2-5-inch-sata-ssd/

## Quick specs

| Spec | Typical value |
|---|---|
| Form factor | 2.5-inch, about 100 x 70 mm, usually 7 mm thick |
| Interface | SATA III (6 Gb/s), works with SATA II and I |
| Speed | About 500 to 560 MB/s sequential at best |
| Common capacities | 250 GB, 500 GB, 1 TB, 2 TB |
| Connectors | 7-pin data + 15-pin power |

## Five-minute compatibility check

1. Find your exact model number.
2. Open the service manual or a teardown guide for that model.
3. Confirm there is a 2.5-inch bay and note the maximum height.
4. Check your current drive's label. If it says 7 mm, a 7 mm SSD fits.
5. Optionally run the SSD maker's compatibility tool.

## SATA SSD vs NVMe

- Choose SATA if you have a 2.5-inch bay or SATA port and no usable NVMe slot.
- Choose NVMe if you have a compatible M.2 slot and similar pricing.
- Watch out: some M.2 drives use SATA, not NVMe.

## After installing

- Confirm the drive appears in BIOS/UEFI and Windows Disk Management.
- Check SATA mode is AHCI.
- Check TRIM: `fsutil behavior query DisableDeleteNotify` (0 means enabled).
- Do not manually defragment an SSD.

## Read the full guide

https://ssdguides.com/2-5-inch-sata-ssd/
