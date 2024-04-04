Windows users can use the tool under WSL (Windows Subsystem For Linux). Make sure it's under WSL2 for better compatibility.

As the tool is primarily written for Linux based as well as Docker in Windows also runs the underlying technology in the Linux subsystem. There is no need to rewrite or port the tool over to the Windows shell.

Windows users can directly benefit from running a full-fledged Linux environment from within Windows.

Provided you've gone through the [prerequisites](Windows-Guide) with WSL available and [Docker installation](Docker-Installation) completed, load the [Windows Terminal](https://apps.microsoft.com/detail/9n0dx20hk701?rtc=1&hl=en-gb&gl=GB), type and run:
```sh
wsl
```
You will now be in Linux userspace.

Then run these commands:
```sh
# Change to the home directory
cd ~/

# Clone the repository
git clone --depth=1 https://github.com/XternA/income-generator.git ~/.income-generator
```

Register the tool for global access:
```sh
echo "alias igm='(cd ~/.income-generator; sh start.sh)'" >> ~/.bashrc
source ~/.bashrc

# Unless you customise your shell to ZSH, it's mostly running bash.
# Register the following instead if you use ZSH.

echo "alias igm='(cd ~/.income-generator; sh start.sh)'" >> ~/.zshrc
source ~/.zshrc
```

If all goes accordingly, you should be able to just run the tool:
```sh
igm
```

⚠️ Remember, you have to be in Linux to use this. Therefore, when you load the terminal you need to launch `wsl` first.
