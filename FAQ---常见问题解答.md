这里罗列了一些可能遇到的常见问题。

1. **`sudo: command not found` 错误**

    以下两种方法任选其一即可：

    - 切换到root用户执行
    - 自行安装`sudo`参见 [sudo: command not found 的解决方法](https://blog.csdn.net/hello_1995/article/details/109222650)

2. **`curl: command not found` 错误**

    对于`CentOS7`，使用`yum install curl -y`

    对于`CentOS8 / AlamaLinux`，使用`dnf install curl -y`

    对于`Debian / Ubuntu`，使用`apt update && apt install curl -y`
    
    如果你不知道用了什么发行版，可以一个个命令试过去，直到不提醒 `command not found`

3. **为什么我的路由跟踪时，只有IP，没有地理位置信息**

   请检查你是否输入了正确的地理位置API参数，

   其中 `ipinfo` 需要 `Token`，如有需要可以 `pull` 一份自行添加并编译

   `IP.SB`是IP.SB维护的免费服务，滥用较为严重，经常出现无法查询的问题，这属于正常现象，出现问题时更换API即可

4. **为什么我的路由跟踪等了很久，也没有出现结果**

   请检查目前的IP地理位置提供者，如果为 `LeoMoeAPI`，新建 `issue` 等待处理就好。

5. **`xxxxxxx :cannot execute binary file: Exec format error`**
   
   请检查你的系统版本，这大概率是你下载的release文件与你的系统版本不匹配。

   通过`uanme -a`可以帮你查看你自己的系统版本。

6. **`bash: XXXXX nexttrace: Permission denied`**

   - 请检查是否已赋予`nexttrace`可执行权限。

   - 请在命令前加`sudo`或切换到root用户执行。

7. 对于部分精简系统（如部分OpenWRT）因为缺乏以来环境可能有兼容性问题，除非更换系统否则很难解决。

