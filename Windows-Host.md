## General Guidance

Windows users can use the tool under WSL (Windows Subsystem For Linux). Make sure it's under WSL2 for better compatibility.

As the tool is primarily written for Linux, as well as Docker in Windows also runs using the underlying technology utilising the Linux subsystem, there is no need to rewrite or port the tool over to the Windows shell.

Windows users can simply take full advantage of directly running a full-fledged Linux environment within Windows.

Provided you've gone through the [prerequisites](Windows-Guide) with WSL enabled.

Open the command line (Run as administrator - Required just during this process), then run the following:
```markdown
curl -o %windir%\igm.bat --ssl-no-revoke -L https://raw.githubusercontent.com/XternA/income-generator/main/start.bat
```
This will get the initialiser script and configure everything including getting the tool. This script will essentially be registered as the alias `igm` for global accessibility. It will be placed in your relevant Windows system folder usually `C:\Windows` dir. (hence required elevated rights) it's already recognised without needing to define environment variables.

Everything will be running in the WSL environment. The tool is located in the home directory `~/` of the Linux structure.

From now on, you can run the tool without admin. Just type in the command line:
```
igm
```

After the initial setup and first run. Whether you are executing the tool from the Windows command line or in the WSL Linux subsystem's terminal, you can run the tool anywhere with `igm`. It's not required to switch to-or-from Windows/Linux shell.

## Daemon (Docker Engine)
You must ensure that the Docker engine daemon is running at all times, or started before interacting with the tool, this is also required as the containerized applications depend on the Docker Engine.

Refer to the [Docker Installation](Docker-Installation#windows) guide.

## Update The Windows Bootstrap Script
To get the latest updates to the Windows bootstrap script, open the command line (as administrator) and re-run the command to download and overwrite the old script:
```markdown
curl -o %windir%\igm.bat --ssl-no-revoke -L https://raw.githubusercontent.com/XternA/income-generator/main/start.bat
```
The bootstrap script is now the latest. This doesn't affect the underlying tool script at all.
