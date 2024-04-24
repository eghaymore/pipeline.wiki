First, install docker desktop.


WSL is needed to run docker desktop. You may also need to enable virtualization. 
```
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```
Read more here: https://learn.microsoft.com/en-us/windows/wsl/troubleshooting#error-0x80370102-the-virtual-machine-could-not-be-started-because-a-required-feature-is-not-installed

To install WSL in Powershell, simply run: 
```
wsl --install
```
https://learn.microsoft.com/en-us/windows/wsl/install