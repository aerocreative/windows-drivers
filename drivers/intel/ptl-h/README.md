# System76 machines with Intel Pather Lake-H CPUs

These drivers cover the following systems:

- Lemur Pro 14 (lemp14)

## Drivers

Install the WiFi driver first, from a USB drive. Windows Update needs a
connection.

- [Intel WiFi 7 BE211 driver](https://www.intel.com/content/www/us/en/download/19351/intel-wireless-wi-fi-drivers-for-windows-10-and-windows-11.html)
  - Download the EXE file from Intel and run it. Tested with `24.90.0.3`.
- [Intel Bluetooth driver](https://www.intel.com/content/www/us/en/download/18649/intel-wireless-bluetooth-drivers-for-windows-10-and-windows-11.html)
  - Download the EXE file from Intel and run it. Tested with `24.90.0.3`.
- [Intel LPSS driver](./2026-WW17/LPSS_PTL_30.100.2534.18_MUP3.0_25H2_V2.zip)
  - Download the ZIP file, extract, navigate to `LPSS_PTL_30.100.2534.18_MUP3.0_25H2_V2/`,
    and run `SetupSerialIO.exe`. The touchpad does not appear until this is installed.
- [Intel HID Event Filter driver](./2026-WW24/hid-2.2.2.18.zip)
  - Download the ZIP file, extract, navigate to `HIDEventFilterDriver-2.2.2.18/drivers/x64`,
    right click on the `.inf` file and click on Install.
- [Intel Chipset driver](./2026-WW24/chipset-10.1.20551.8850.zip)
  - Download the ZIP file, extract, navigate to `10.1.20551.8850-Public-Client/`,
    and run `SetupChipset.exe`.
- [Intel NPU driver](./2026-WW24/npudriver-32.0.100.4778.zip)
  - Download the ZIP file, extract, navigate to `drivers\x64`, right click on `npu.inf` and click on Install.
- [Intel Arc B390 Graphics driver](https://www.intel.com/content/www/us/en/download/785597/intel-arc-graphics-windows.html)
  - Download the EXE file from Intel and run it. Tested with `32.0.101.9261`.

## Microsoft Update Catalog drivers

These links search the catalog by hardware ID. For each one, download the CAB
file, extract, right click on the `.inf` file and click on Install.

- [Intel Management Engine Interface](https://www.catalog.update.microsoft.com/Search.aspx?q=PCI%5CVEN_8086%26DEV_E470)
  - Tested with `2406.5.5.0`
- [Intel Silicon Security Engine Interface](https://www.catalog.update.microsoft.com/Search.aspx?q=PCI%5CVEN_8086%26DEV_E45D)
  - Tested with `2622.10.2.0`
- [Intel Platform Monitoring Technology](https://www.catalog.update.microsoft.com/Search.aspx?q=PCI%5CVEN_8086%26DEV_B07D)
  - Tested with `7.3.12.3`
- Intel Innovation Platform Framework (thermal and fan management):
  [Processor](https://www.catalog.update.microsoft.com/Search.aspx?q=PCI%5CVEN_8086%26DEV_B01D),
  [Manager](https://www.catalog.update.microsoft.com/Search.aspx?q=ACPI%5CINTC10D4),
  [Sensors](https://www.catalog.update.microsoft.com/Search.aspx?q=ACPI%5CINTC10D5),
  [Fan](https://www.catalog.update.microsoft.com/Search.aspx?q=ACPI%5CINTC10D6)
  - Tested with `2.3.20306.4`
- [Insyde ACPI Bridge](https://www.catalog.update.microsoft.com/Search.aspx?q=ACPI%5CCLV0001)
  - Tested with `1.0.0.7`
- [CLEVO ACPI device](https://www.catalog.update.microsoft.com/Search.aspx?q=ACPI%5CCLV0002)
  - Not installed or tested yet. Newest version listed is `7.0.67.0`.
- [BayHubTech MicroSD card reader](https://www.catalog.update.microsoft.com/Search.aspx?q=PCI%5CVEN_1217%26DEV_8621)
  - Tested with `2.1.101.10700`
- [Realtek ALC245 Audio driver](https://www.catalog.update.microsoft.com/Search.aspx?q=HDAUDIO%5CFUNC_01%26VEN_10EC%26DEV_0245%26SUBSYS_15582A00) (optional)
  - Not tested. The speakers and microphone work on the generic Microsoft driver.
