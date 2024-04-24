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

You will need a web server if you want to host the site locally. I used apache2.  
https://httpd.apache.org/docs/2.4/platform/windows.html

Next, you need PHP and the PDO driver  
https://www.php.net/manual/en/install.windows.php  
https://www.php.net/manual/en/pdo.installation.php