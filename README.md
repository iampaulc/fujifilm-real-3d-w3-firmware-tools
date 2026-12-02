# Fujifilm FinePix REAL 3D W3 - Firmware Tools & Ghidra Decompilation

Companion repository for **Fujifilm FinePix REAL 3D W3** firmware (v1.33, FPUPDATE.DAT, Type 3 XOR 0xFF).

## Repository Structure

- FPUPDATE.DAT - Original Fujifilm firmware update container
- unpacked/payload_decrypted.bin - Decrypted firmware payload (ARM:LE:32:v7)
- ghidra_decompiled_c/ - Full Ghidra headless C decompilation (20,756 functions decompiled, 95 failed)
  - program_all.c - Decompiled C source
  - functions_index.txt - Function address & name index
- ghidra_scripts/ - Ghidra headless export scripts (ExportAllC.java)

## Toolkit

Unpacked and analyzed using [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware).
