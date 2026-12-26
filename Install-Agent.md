# Update packages
sudo apt install -y wget ca-certificates

# Install Zabbix 7.0 LTS repository
wget https://repo.zabbix.com/zabbix/7.0/debian/pool/main/z/zabbix-release/zabbix-release_latest_7.0+debian12_all.deb

sudo dpkg -i zabbix-release_latest_7.0+debian12_all.deb

# Update repository
sudo apt update

# Install Agent 2
sudo apt install -y zabbix-agent2

# Configure Agent

nano /etc/zabbix/zabbix_agent2.conf



Server=172.27.17.71
ServerActive=172.27.17.71:10051
Hostname=<ชื่อเครื่องนั้นๆ>
ListenPort=10050

# Start service
sudo systemctl enable --now zabbix-agent2

# Restart
sudo systemctl restart zabbix-agent2

# Verify
sudo systemctl status zabbix-agent2

zabbix_agent2 -t agent.pings

zabbix_agent2 -t agent.ping
