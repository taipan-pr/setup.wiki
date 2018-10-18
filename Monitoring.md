1. Download [Grafana](https://grafana.com/grafana/download?platform=windows)
2. Unzip to "C:\grafana"
3. Create configuration file
    * `C:\grafana\conf\custom.ini` by make a copy of `C:\grafana\conf\sample.ini`
    * Update file `http_port = 8082`
4. Run the following script in PowerShell
    * `nssm install Grafana C:\grafana\bin\grafana-server.exe --config C:\grafana\conf\custom.ini`
    * `nssm start Grafana`