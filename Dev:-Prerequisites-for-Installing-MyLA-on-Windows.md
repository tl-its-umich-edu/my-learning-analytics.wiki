# Prerequisites for Installing MyLA on Windows
## Windows Subsystem for Linux 2 (WSL 2 + Hyper-V)
Requirements: Windows 10 after May 2020 update, any version **other** than Windows 10 Home

1. [Follow these instructions](https://code.visualstudio.com/blogs/2020/03/02/docker-in-wsl2) to setup WSL2, VSCode, Ubuntu and Docker. 
1. [Follow these tips for best practice](https://www.docker.com/blog/docker-desktop-wsl-2-best-practices/). These include, placing the files within WSL2 (rather than on a local drive), using VSCode WSL extension.
1. [This also was a good reference](https://blog.nillsf.com/index.php/2020/02/17/setting-up-wsl2-windows-terminal-and-oh-my-zsh/) to adding in a nice terminal and ZSH. 
1. Watch this video here for creating a [Linux Dev environment on Windows](https://nickjanetakis.com/blog/a-linux-dev-environment-on-windows-with-wsl-2-docker-desktop-and-more). This video basically goes over steps 1 and 2 in the first 10 minutes. The rest is just useful tools. Especially the tips on Ditto (14:24) and .wslconfig (25:14) 
1. [This page from Microsoft](https://docs.microsoft.com/en-us/windows/wsl/wsl-config) talks about managing configurations and .wslconfig which is useful if you don't want to look at the above video.
1. [This is also a good reference for building a python environment](https://pbpython.com/wsl-python.html) (Though you've probably already got this by now)
1. TODO: Clean up these steps and remove outdated guides ;)  
1. Follow the rest of the steps in the README for installation and setup instructions.

## VirtualBox without Hyper-V (For Windows 10 Home or older versions of Windows) 

1. Disable [Hyper-V on Windows](https://www.poweronplatforms.com/enable-disable-hyper-v-windows-10-8/).
1. Install [VirtualBox](https://www.virtualbox.org/wiki/Downloads).
1. Download [Ubuntu](https://ubuntu.com/download/desktop). <br>
   a. Use Ubuntu 18.04.3 LTS. Ubuntu 12.04 LTS does not work properly with Docker.
1. Create and Run a [Linux Virtual Machine (VM) using VirtualBox](https://itsfoss.com/install-linux-in-virtualbox/).
1. Log in on your Linux VM.
1. Install Docker. sudo apt install docker.io
1. Start and enable Docker. sudo systemctl start docker && sudo systemctl enable docker
1. Install docker-compose. <br>
   a. Remove previous installation (if needed). sudo apt-get remove docker-compose <br>
   b. sudo curl -L "ht<span>tps://</span>github.com/docker/compose/releases/download/1.25.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose <br>
   c. sudo chmod +x /usr/local/bin/docker-compose <br>
   d. sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose <br>
1. Install [Git](https://git-scm.com/downloads).