apt-get install ssh

ps -e |grep ssh

/etc/init.d/ssh start

apt-get --purge remove openssh-client

apt-get --purge remove openssh-server

apt-get install openssh-client

apt-get install openssh-server

sudo vi /etc/ssh/sshd_config

PermitRootLogin yes

sudo service ssh restart

如果不成功可以将openssh卸载重新安装

