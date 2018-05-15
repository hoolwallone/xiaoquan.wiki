## 通过rpm 安装 yum
### 1、查看原有的 yum
~~~
# rpm -qa |grep yum
~~~
### 2、删除原有的yum
~~~
# rpm -aq|grep yum|xargs rpm -e --nodeps
# rpm -qa |grep yum
最后一个命令的查询结果为空
~~~
### 3、查询原有yum配置并删除这些目录
~~~
# whereis yum
# rm -fr /etc/yum（yum配置目录）
~~~