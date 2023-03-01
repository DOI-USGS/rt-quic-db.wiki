### Create project directory and set permissions

```
sudo mkdir /opt/quake
sudo groupadd QuakeAdmins
sudo chgrp -R QuakeAdmins /opt/quake
sudo chmod -R 2775 /opt/quake
sudo usermod -a -G QuakeAdmins nbollig
```
Need to log out and back in after changing group permissions

### Python, virtual environment, repo clone
Assume Python 3.7 is already installed.

```
cd /opt/quake
sudo apt-get install python3-venv
sudo python3.7 -m venv quake_env
source /opt/quake/quake_env/bin/activate
sudo chmod -R 2775 /opt/quake
git clone https://github.com/DOI-USGS/rt-quic-db.git
pip install --trusted-host pypi.org --trusted-host pypi.python.org --trusted-host files.pythonhosted.org -r /opt/quake/rt-quic-db/requirements.txt
```

### Install MySQL
```
cd ~/downloads
wget https://dev.mysql.com/get/mysql-apt-config_0.8.24-1_all.deb
sudo dpkg -i mysql-apt-config_0.8.24-1_all.deb
```
Select 8.0, no utilities
```
sudo apt-get update
sudo debconf-set-selections <<< "mysql-server mysql-server/lowercase-table-names select Enabled"
sudo apt-get install mysql-server
```
The above uses these [[instructions for setting lowercase_table_names|https://dev.mysql.com/doc/refman/8.0/en/server-system-variables.html#sysvar_lower_case_table_names]]

It is good to check if any ports were opened:
```
sudo apt install net-tools
sudo netstat --tcp --udp --listening --program --numeric
```
Under "local address", 3306 should not have been opened to anything other than localhost.

### Create log directory
```
mkdir /opt/quake/logs
sudo chmod -R 2775 /opt/quake
```

### Supply environmental variables
move `vars.env` to `/opt/quake`

### Connection from local machine to Linux workstation with port forwarding
Port forwarding in PuTTY
1. Select Local
2. Source port: 55555
3. Destination: 127.0.0.1:55555
4. Click Add
5. Select Local
6. Source port: 6446
7. Destination: 127.0.0.1:3306
8. Click Add
9. Connect via SSH

![image](https://user-images.githubusercontent.com/124929789/219470458-3a14d451-c584-4c30-88ae-017b489709cb.png)

### Updating codebase
```
cd /opt/quake/rt-quic-db
git pull
```
Then, stop and re-run the application for the changes to take effect.

### Running application
```
# Activate virtual environment
source /opt/quake/quake_env/bin/activate
# To run in foreground:
python /opt/quake/rt-quic-db/main/app_server.py
# To run in background:
nohup python /opt/quake/rt-quic-db/main/app_server.py &> /opt/quake/logs/app_server.out &
```

### Connecting to application
* **MySQL Workbench:** Use standard TCP/IP to 127.0.0.1:6446
* **Application:** (After running the app) Enter 127.0.0.1:55555 into web browser
