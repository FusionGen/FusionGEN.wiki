# Setting up Windows HTTP Server (using WSL)
Installing httpd servers on windows is not as straight-forward as the process is on Linux based distributions. There are identifiable security issues with some of the all-in-one software bundles. Microsoft Windows 10 has added a Linux Subsystem (WSL) and allows a user to install an integrated linux (sub)system. 

The FusionGen Team is providing this "how-to" as a recommendation of how to set-up a development environment on Windows using WSL. **Caution should be used if this environment is used as a production server** as it likely requires additional hardening.

##### What this guide covers
Activating WSL and;
- Installing
    - A Linux distribution
    - HTTP software (Apache2/Nginx)
    - SQL Software (Mariadb)
    - PHP (7.1)
- Setting up environment(s)

## Set Up Guide
#### Step-by-Step Directions
1. Using Windows Power Shell, run the following commands
    `Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux `
2. Using the Windows Store, search and install a Linux Distribution.
    [Jiinx] recommends Debian Linux as it's a minimal base install without unnecessary software added.
3. Launch Linux distribution & create user
    We will be using elevated permissions frequently during this session; this will set your *sudo* status to root for the entire session. `sudo -i`
4. Update & upgrade the distribution
    `apt update`
    `apt upgrade`
5. Install HTTP Server and start
    - if Apache2
        `apt install -y apache2 apache2-utils`
        `service apache2 start`
        *You may see a warning `APR_TCP_DEFER_ACCEPT`; this can be ignored*
    - if Nginx
        `apt install -y nginx`
        `service nginx start`
6. Installing MySQL Server (Mariadb), start, and secure
    `apt install -y mariadb-server mariadb-client`
    `service mysql start`
    `mysql_secure_installation`
    `mysql -u root -p` // to create user
7. Obtaining & Installing PHP7.1
    `apt install -y curl wget gnupg2 ca-certificates lsb-release apt-transport-https`
    `wget https://packages.sury.org/php/apt.gpg`
    `apt-key add apt.gpg`
    `echo "deb https://packages.sury.org/php/ $(lsb_release -sc) main" | sudo tee /etc/apt/sources.list.d/php7.list`
    `apt install -y php7.1 php7.1-curl php7.1-soap php7.1-gd php7.1-mcrypt php7.1-mysql php7.1`

#### That's all folks!

[//]: #

   [Jiinx]: <https://gitlab.com/jiinx>
   [FusionGen]: <https://gitlab.com/omghixd/fusiongen>