> ⚠️ Work in progress

This guide is for the non-technicals who find it difficult to download and install the tool.

## Windows

Open the `Start Menu` then type in the search bar for `command prompt`.

<img src="https://github.com/XternA/income-generator/assets/9136075/e8338695-3c89-4049-a9e7-325883438036" width=60% lenght=60%>


Right-click and select `Run as administrator`. A window should pop up.

> You only need to run as administrator this one time as the tool is downloaded into the `C:\Windows` directory. By placing the tool bootstrap script here it automatically becomes available to access without needing to configure anything more.

Now type into the command line the following command and run it:
```
curl -o C:\Windows\igm.bat -L https://raw.githubusercontent.com/XternA/income-generator/main/start.bat
```
This would now download the script and install it.

If all goes accordingly, you should be able to launch the tool. Type in the command line:
```
igm
```