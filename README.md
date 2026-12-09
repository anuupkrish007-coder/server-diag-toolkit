# Server Hardware & Network Diagnostic Toolkit

Read-only bare-metal hardware auditing and network throughput diagnostic scripts for Linux and Windows Server.

## Linux (`hw_diag.sh` v2.2)

Standard read-only check (run as root):
~~~bash
curl -sL https://raw.githubusercontent.com/anuupkrish007-coder/server-diag-toolkit/main/hw_diag.sh | bash
~~~

Rescue Mode / pre-delivery only (auto-installs missing diagnostic packages):
~~~bash
curl -sL https://raw.githubusercontent.com/anuupkrish007-coder/server-diag-toolkit/main/hw_diag.sh | bash -s -- --install
~~~

## Windows (`win_setup.ps1` v3.0)

Windows Server 2016 / 2019 / 2022 (Admin PowerShell):
~~~powershell
irm "https://raw.githubusercontent.com/anuupkrish007-coder/server-diag-toolkit/main/win_setup.ps1" | iex
~~~

Windows Server 2012 R2 (Admin PowerShell — in-memory TLS 1.2):
~~~powershell
[Net.ServicePointManager]::SecurityProtocol = 3072; irm "https://raw.githubusercontent.com/anuupkrish007-coder/server-diag-toolkit/main/win_setup.ps1" | iex
~~~
