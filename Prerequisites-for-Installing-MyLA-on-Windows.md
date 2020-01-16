
# Prerequisites for Installing MyLA on Windows
1. Disable [Hyper-V on Windows](https://www.poweronplatforms.com/enable-disable-hyper-v-windows-10-8/).
2. Install [VirtualBox](https://www.virtualbox.org/wiki/Downloads).
3. Download [Ubuntu](https://ubuntu.com/download/desktop). <br>
   a. Use Ubuntu 18.04.3 LTS. Ubuntu 12.04 LTS does not work properly with Docker.
4. Create and Run a [Linux Virtual Machine (VM) using VirtualBox](https://itsfoss.com/install-linux-in-virtualbox/).
5. Log in on your Linux VM.
6. Install Docker. sudo apt install docker.io
7. Start and enable Docker. sudo systemctl start docker && sudo systemctl enable docker
8. Install docker-compose. <br>
   a. Remove previous installation (if needed). sudo apt-get remove docker-compose <br>
   b. sudo curl -L "ht<span>tps://</span>github.com/docker/compose/releases/download/1.25.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose <br>
   c. sudo chmod +x /usr/local/bin/docker-compose <br>
   d. sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose <br>
9. Install [Git](https://git-scm.com/downloads).



