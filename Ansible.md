## Install via apt 

` sudo apt update`

 `sudo apt install software-properties-common`

 `sudo add-apt-repository --yes --update ppa:ansible/ansible`

 `sudo apt install ansible`

## Install via pip (alternative way)

`sudo apt-get install python3-pip`


`sudo pip3 install ansible`


`ansible --version`

## Getting started with simple Ping!

<details>

### Create inventory

`sudo mkdir /etc/ansible`


`sudo nano /etc/ansible/hosts`

```
[appServers]

192.168.0.114 ansible_user=ubuntu
192.168.0.121 ansible_user=admin



```

`ansible-inventory --list -y`

### set ssh in controller and remote worker

`ssh-keygen -t rsa -b 4096 -C "your_email@example.com"`


> Leave all empty and press enter

`ssh-copy-id ubuntu@192.168.0.114`

`ssh-copy-id admin@192.168.0.121`

`ansible all -m ping`

```
buntu@worker01:~$ ansible all -m ping 
/usr/lib/python3/dist-packages/paramiko/transport.py:219: CryptographyDeprecationWarning: Blowfish has been deprecated
  "class": algorithms.Blowfish,
192.168.0.114 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
192.168.0.121 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}


```

</details>


## References

[official documentation](https://docs.ansible.com/ansible/latest/installation_guide/installation_distros.html#installing-ansible-on-ubuntu)




