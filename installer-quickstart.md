Note: all paths are relative to the project root folder

special program to mimic a zombie "freescribe-client.exe" process that will persist after closing, only visible in task manager: https://1drv.ms/u/c/7fec4a878c139df0/EZOj4E6482xIpz9TYGnOEqUBdELnZTphVMCsQnKu61nL7Q?e=fXZnsW

# 1. NSIS
NSIS (Nullsoft Scriptable Install System) is an open-source tool for creating installers.

Download and install:
https://nsis.sourceforge.io/Download

# 2. script file
Use NSIS to open 'scripts/install.nsi'

![image](https://github.com/user-attachments/assets/cf2459c9-a7d3-4c47-afde-b9f5f5116d7b)

# 3. Compile and test
![image](https://github.com/user-attachments/assets/555ca309-54e8-4a73-97e5-662b9676f0b4)

You may need to create a `dist` folder structure manually; you may place dummy files there for the sake of installer compilation test. Otherwise errors like this may occur:
![image](https://github.com/user-attachments/assets/1539d721-33f2-4925-99eb-674e0c0de74a)

dist folder tree:
```
+---freescribe-client-cpu
|       freescribe-client-cpu.exe
|       _internal
|
\---freescribe-client-nvidia
        freescribe-client-nvidia.exe
        _internal
```

4. follow release script to create full installer
https://github.com/ClinicianFOCUS/FreeScribe/blob/main/.github/workflows/release.yml

Note in the step `Run PyInstaller for NVIDIA`, you need to replace path `C:\hostedtoolcache\windows\Python\3.10.11\x64\lib\site-packages\nvidia:nvidia-drivers` with your own virtual environment.