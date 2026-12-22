# PCI/PCIe

## 1. PCI/PCIe Device Information

|Command|Administration Usage|Troubleshooting Usage|
|:-|:-|:-|
|`lspci`|List PCI/PCIe devices|Check if a pci device missing or drive abnormal bind|

`lspci` Options:

|Option|Description|
|:-|:-|
|-A|Define the method to access the PCI information|
|-b|Display connection information from the card point-of-view|
|-k|Display the kernel driver modules for each installed PCI card|
|-m|Display information in machine-readable format|
|-n|Display vendor and device information as numbers instead of text|
|-q|Query the centralized PCI database for information about the installed PCI cards|
|-t|Display a tree diagram that shows the connections between cards and buses|
|-v|Display additional information (verbose) about the cards|
|-x|Display a hexadecimal output dump of the card information|