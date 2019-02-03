# Overview
必要なパッケージインストール、ファイル配置等を行う

# Install Packages
## command
```
pip install ansible
apt install pip
pip install --upgrade pip
pip install ansible
pip2 list
ansible --verison
```
## result

```
root@118-27-21-54:~# pip2 list
DEPRECATION: Python 2.7 will reach the end of its life on January 1st, 2020. Please upgrade your Python as Python 2.7 won't be maintained after that date. A future version of pip will drop support for Python 2.7.
Package      Version
------------ ----------------------
ansible      2.7.6
asn1crypto   0.24.0
bcrypt       3.1.6
cffi         1.11.5
cryptography 2.5
enum34       1.1.6
ipaddress    1.0.22
Jinja2       2.10
MarkupSafe   1.1.0
paramiko     2.4.2
pip          19.0.1
pyasn1       0.4.5
pycparser    2.19
PyNaCl       1.3.0
python-apt   1.1.0b1+ubuntu0.16.4.2
PyYAML       3.13
setuptools   20.7.0
six          1.12.0
wheel        0.29.0
root@118-27-21-54:~# ansible --version
ansible 2.7.6
  config file = None
  configured module search path = [u'/root/.ansible/plugins/modules', u'/usr/share/ansible/plugins/modules']
  ansible python module location = /usr/local/lib/python2.7/dist-packages/ansible
  executable location = /usr/local/bin/ansible
  python version = 2.7.12 (default, Nov 12 2018, 14:36:49) [GCC 5.4.0 20160609]
root@118-27-21-54:~#
```

# Settiing systemd
## Create Unit File for systemd
```
root@118-27-21-54:~# cat /etc/systemd/system/auto-deploy.service
[Unit]
Description = Auto Deploy using Ansible.
After = ssh.service

[Service]
EnvironmentFile = /etc/default/auto-deploy
ExecStart = /opt/hello.sh ${INVENTORY} ${EXTRA_VARS}
Type = oneshot

[Install]
WantedBy = multi-user.target
root@118-27-21-54:~#
```
## enable service for auto start
```
systemctl enable auto-deploy.service
```
