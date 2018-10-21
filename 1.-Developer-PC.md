1. Update windows
2. Visual Studio
   * Web & Cloud:
      * ASP.NET and Web development
      * Azure development
      * ASP.NET and Web development
   * Other Toolsets:
      * .NET Core cross-platform development
   * Individual components
      * All .NET Framework version (Just in case we need the prior version)
      * Git for Windows
      * GitHub extension for Visual Studio
3. Install [Azure Storage Explorer](https://azure.microsoft.com/en-us/features/storage-explorer/)
4. Install [MSSQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-downloads)
   * Download "Developer" version
   * Select "Basic" as installation type
5. Run the following script in PowerShell ISE
```
Set-ExecutionPolicy Bypass -Scope Process -Force;
iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'));
choco feature enable -n allowGlobalConfirmation;
choco install chocolateygui;
choco install nodejs.install;
choco install sql-server-management-studio;
choco install postman;
choco install webstorm;
choco install fiddler;
choco install teamviewer;
choco install skype;
choco install slack;
choco install nordvpn;
choco install firefox;
choco install googlechrome;
choco install lastpass-chrome;
choco install adblockpluschrome;
choco install winrar;
choco install notepadplusplus.install;
choco install adobereader;
choco install dotnetcore-sdk;
choco install vscode;
choco install git.install;
choco install putty.install;
choco install tortoisegit;
choco install awscli;
choco install cloudberryexplorer.amazons3;
choco install azure-cli;
choco install docker;
choco install docker-compose;
choco install vscode-docker;
choco install resharper;
```
6. Edit system environment variables
   * Add `GIT_HOME` `C:\Program Files\Git\bin`
   * Add `GIT_SSH` `C:\Program Files\PuTTY\plink.exe`
7. Clone [posh-git](https://github.com/dahlbyk/posh-git)
   * On PowerShell window run `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser -Confirm`
   * Run `install.ps1` on the cloned directory
8. Generate key ssh key pair using `C:\Program Files\PuTTY\puttygen.exe`
9. Add public key to [GitHub](https://github.com/settings/keys)

**Note: Always keep your windows up to date**