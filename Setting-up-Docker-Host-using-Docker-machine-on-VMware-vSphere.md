Run the below command on Windows PowerShell:

PS C:\Users\Ajeet_Raina> docker-machine create --driver vmwarevsphere --vmwarevsphere-username=root --vmwarevsphere-pass
word=dell123 --vmwarevsphere-network "VM Network" --vmwarevsphere-cpu-count 2 --vmwarevsphere-memory-size 8024 --vmwarev
sphere-disk-size 40000 --vmwarevsphere-datastore datastore1 --vmwarevsphere-vcenter <10.94.214.191> --vmwarevsphere-vcente
r-port 443  sci1

In case you want to install CentOS 6.5 LiveDVD ISO

PS C:\Users\Ajeet_Raina> docker-machine create --driver vmwarevsphere --vmwarevsphere-username=root --vmwarevsphere-pass
word=dell123 --vmwarevsphere-network "VM Network" --vmwarevsphere-boot2loader <URL> --vmwarevsphere-cpu-count 2 --vmwarevsphere-memory-size 8024 --vmwarevsphere-disk-size 40000 --vmwarevsphere-datastore datastore1 --vmwarevsphere-vcenter <10.94.214.191> --vmwarevsphere-vcenter-port 443  test2