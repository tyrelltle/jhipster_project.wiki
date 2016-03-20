# Install MySQL
1. MySQL must be installed from the community repository.
2. Download and add the repository, then update.

* `wget http://repo.mysql.com/mysql-community-release-el7-5.noarch.rpm`
* `sudo rpm -ivh mysql-community-release-el7-5.noarch.rpm`
* `yum update`

3.Install MySQL as usual and start the service. During installation, you will be asked if you want to accept the results from the .rpm file’s GPG verification. If no error or mismatch occurs, enter y.

* `sudo yum install mysql-server`
* `sudo systemctl start mysqld`

4.MySQL will bind to localhost (127.0.0.1) by default. Please reference our MySQL remote access guide for information on connecting to your databases using SSH.

# Reference
https://www.linode.com/docs/databases/mysql/how-to-install-mysql-on-centos-7