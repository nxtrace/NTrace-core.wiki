这里罗列了一些可能遇到的常见问题。

0. **`sudo: command not found` 错误**

    参见[sudo: command not found 的解决方法](https://blog.csdn.net/hello_1995/article/details/109222650)

1. **`curl: command not found` 错误**

    对于`CentOS7`，使用`yum install curl -y`

    对于`CentOS8 / AlamaLinux`，使用`dnf install curl -y`

    对于`Debian / Ubuntu`，使用`apt update && apt install curl -y`
    
    如果你不知道用了什么发行版，可以一个个命令试过去，直到不提醒 `command not found`

2. **为什么我的路由跟踪时，只有IP，没有地理位置信息**

   请检查你是否输入了正确的地理位置API参数，其中 `ipinfo` 需要 `Token`，如有需要可以 `pull` 一份自行添加并编译

3. **为什么我的路由跟踪等了很久，也没有出现结果**

   请检查目前的IP地理位置提供者，如果为 `LeoMoeAPI`，新建 `issue` 等待处理就好。