In lab 2.2 Syslog Organization, I had to install tree to complete a deliverable. Unfortunately I couldn't because the repository domain name was out of date. I would like to thank Dylan Pallatroni for providing the following bash script in the class g-chat. Without it I would have not been able to solve this problem. 
````
repo_file=/etc/yum.repos.d/CentOS-Base.repo
cp ${repo_file} ~/CentOS-Base.repo.backup
sudo sed -i s/#baseurl/baseurl/ ${repo_file}
sudo sed -i s/[mirrorlist.centos.org/vault.centos.org/](http://mirrorlist.centos.org/vault.centos.org/) ${repo_file}
sudo sed -i s/[mirror.centos.org/vault.centos.org/](http://mirror.centos.org/vault.centos.org/) ${repo_file}
sudo yum clean all
````