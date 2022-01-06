## Open files without file extension with a double click
![2021-02-17 15_32_36-Registrierungs-Editor](https://user-images.githubusercontent.com/10463138/108219253-d5da7000-7135-11eb-84fe-f6a10bf8a1b0.png)

## Open Command Prompt  in the same place as the opened folder
simply enter **cmd** in the address line and confirm with [Enter]

![2021-02-17 15_39_45-](https://user-images.githubusercontent.com/10463138/108220464-0a9af700-7137-11eb-92bf-f0653dab21d0.png)

## something has changed
(e.g. .url files have no icon anymore)

open Command Prompt as Administrator and run this command

`sfc /scannow`

The SFC scan will scan for corrupt system files and try to repair it. 

## telemetry
[how to deactivate telemery in german from BSI](https://www.bsi.bund.de/SharedDocs/Downloads/DE/BSI/Cyber-Sicherheit/SiSyPHus/Analyse_Telemetriekomponente_1_2.html)

## useful registry settings
Disable WPBT Execution

`"HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Session Manager" /v "DisableWpbtExecution" /t REG_DWORD /d "1" /f`

## disable Windows 11 upgrade
``
[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate]
"TargetReleaseVersion"=dword:00000001
"ProductVersion"="Windows 10"
"TargetReleaseVersionInfo"="21H2"
``