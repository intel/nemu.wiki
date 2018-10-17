# Testing VFIO passthrough with NEMU

This document shows how to test it manually using a net card as example.

## Need for host
1. Edit grub to enable ```intel_iommu=on```
2. Host kernel need setup following config.
```
CONFIG_VFIO_IOMMU_TYPE1=m 
CONFIG_VFIO=m 
CONFIG_VFIO_PCI=m
```
3. ```sudo modprobe vfio-pci```