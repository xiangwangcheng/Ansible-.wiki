Welcome to the Ansible- wiki!

因为Ansible是基于SSH的，没有安装SSH是不能使用的。
没有安装python 也是不能和节点间建立连接的。
安装ansible的时候就会自动安装python。

但是.hosts 配置文件中写IP可以，写主机名就不行。
原因：在master节点的/etc/hosts中没有配置nodes节点的主机名和iP的映射关系。

10.212.52.14 | FAILED => Using a SSH password instead of a key is not possible because Host Key checking is enabled and sshpass does not support this.  Please add this host's fingerprint to your known_hosts file to manage this host.
这个主要是首次连接时在本机的~/.ssh/known_hosts文件中并没有fingerprint key串，ssh第一次连接的时候一般会提示输入yes 进行确认为将key字符串加入到  ~/.ssh/known_hosts 文件中。
可以通过将/etc/ansible/ansible.cfg 中的配置项 host_key_checking = False  打开。