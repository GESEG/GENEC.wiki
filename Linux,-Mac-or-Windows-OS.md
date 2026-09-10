Most users run GENEC on Linux servers or Mac laptops.

If you are new to Linux, it is worth learning about it and things like Bash/shell. Here are some resources:

[https://learn.microsoft.com/en-us/windows/wsl/tutorials/linux](https://learn.microsoft.com/en-us/windows/wsl/tutorials/linux) 

If you want to learn more about git, bash and high-performance computing (HPC), DiRAC has great courses and tutorials that people everyone can take: [https://training-academy.dirac.ac.uk/](https://training-academy.dirac.ac.uk/).

While we maintain the code on Linux (and Mac) OS, it is also possible to run the code on a Windows device by installing and using "Windows Subsystem for Linux" (WSL). [gs]

You can find WSL installation instructions here: [https://learn.microsoft.com/en-us/windows/wsl/install](https://learn.microsoft.com/en-us/windows/wsl/install).

For the Windows setup described here, we use Ubuntu within WSL. To check which Linux distributions are installed, run `wsl --list --verbose` in Windows PowerShell. If only `docker-desktop` appears, you still need to install Ubuntu. [gs]

If Ubuntu is not installed, open PowerShell as administrator and run `wsl --install -d Ubuntu`. Restart Windows if requested, then open Ubuntu and follow the prompts to create a Linux username and password. [gs]

To start Ubuntu, open Windows PowerShell and run `wsl -d Ubuntu`. Run the remaining GENEC setup commands in the Ubuntu terminal that opens. [gs] You can open windows from WSL. More info on GUI and X11 forwarding here: [https://learn.microsoft.com/en-us/windows/wsl/tutorials/gui-apps](https://learn.microsoft.com/en-us/windows/wsl/tutorials/gui-apps).

On Ubuntu, including Ubuntu running through WSL, install the basic GENEC prerequisites by running the following commands in the Ubuntu terminal: [gs]

```bash
sudo apt update
sudo apt install git gfortran make python3 python3-six
```

These install Git, the GNU Fortran compiler, Make, Python 3 and the six module required by the GENEC launcher. [gs]

Once WSL is installed, you can save the relevant environment variables (see GENEC manual) in your `~/.bashrc` file like you would do on Linux and carry on with the main manual and the main Wiki page: [https://github.com/GESEG/GENEC/wiki](https://github.com/GESEG/GENEC/wiki).

After saving changes to `~/.bashrc`, run `source ~/.bashrc` in your terminal to apply the environment variables to the current session. [gs]