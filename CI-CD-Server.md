1. Update Windows
2. Install [MSSQL](https://www.microsoft.com/en-us/sql-server/sql-server-downloads)
    * Download `Express` version
    * Select `Custom` as installation type
    * Use `Default instance`
    * Change startup type of SQL Server Browser to `Automatic`
    * Mixed Mode (SQL Server authentication and Windows authentication)
    * Delete folder `C:\SQLServer2017Media` (optional to free up some space)
    * Open `Sql Server Configuration Manager` -> `SQL Server Network configuration` -> `Protocols for MSSQLSERVER`
        * Make sure that `TCP/IP` is `Enabled`
    * Restart `SQL Server Browser` and `SQL Server` services
3. Run the following script in PowerShell ISE
```
Set-ExecutionPolicy Bypass -Scope Process -Force;
iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'));
choco feature enable -n allowGlobalConfirmation;
choco install chocolateygui;
choco install googlechrome;
choco install notepadplusplus.install;
choco install dotnetcore-sdk;
choco install git;
choco install putty.install;
choco install tortoisegit;
choco install visualstudio2017buildtools;
choco install sql-server-management-studio;
choco install nssm;
choco install winrar;
choco install javaruntime;
```
4. Install [TeamCity](https://www.jetbrains.com/teamcity/download/)
    * TeamCity Setup [Reference ](https://confluence.jetbrains.com/display/TCD18/Setting+up+TeamCity+with+MS+SQL+Server)
    * Create database `teamcity`
    * Create user `teamcity`
        * Default database `teamcity`
        * User Mapping select `db_owner` on teamcity database
    * Specify server port to 8080
    * Run TeamCity Server under the SYSTEM account
    * Run TeamCity Agent under the SYSTEM account
    * Specify data directory `C:\TeamCity\data`
    * Download JDBC driver
        * Database name: teamcity
        * Authentication method: SQL authentication (by login and password)
        * Use the created user/password credential
    * Install Octopus Deploy's [TeamCity Plugin](https://octopus.com/downloads)
        * Browse to [Plugin List](http://localhost:8080/admin/admin.html?item=plugins)
        * Upload plugin zip
5. Install [Octopus Deploy](https://octopus.com/downloads)
    * Create database `octopus`
    * Create user `octopus`
        * Default database `octopus`
        * User Mapping select `db_owner` on octopus database
    * Database
        * Server name: .
        * Authentication: Windows Authentication
        * Database: octopus
    * Web Portal
        * HTTP listen port: 8081
6. Generate key ssh key pair using `C:\Program Files\PuTTY\puttygen.exe`
   * Use at least 2048 bits in generated key (I'm using 8192)
   * Always use passphrase