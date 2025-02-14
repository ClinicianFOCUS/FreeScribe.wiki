Note: There's no point in installing stt/llm container in a CPU-only machine, these containers are designed for a beefy server. So you may skip toolbox if you don't have GPU.

https://github.com/ClinicianFOCUS/clinicianfocus-installer/tree/main

1. 
`install.nsi` used extra plugins, you need to copy `https://github.com/ClinicianFOCUS/clinicianfocus-installer/tree/main/nsis-plugins` to your NSIS Plugins folder.

For example, https://nsis.sourceforge.io/Inetc_plug-in, `INetC.dll`
![image](https://github.com/user-attachments/assets/d61f8a11-fa6d-4d32-a097-20a25545448c)

2. clone `local-llm-container`, `speech2text-container`, download `freescribe/FreeScribeInstaller_windows.exe`

follow the pipeline
https://github.com/ClinicianFOCUS/clinicianfocus-installer/blob/main/.github/workflows/release_installer.yml

3. NSIS compile