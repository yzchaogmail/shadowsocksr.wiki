### 试用aws-ec2  
* aws新加坡region，免费试用720小时ec2
* 参考地址：[新加坡ec2实例](https://ap-southeast-1.console.aws.amazon.com/ec2/v2/home?region=ap-southeast-1#Instances:sort=instanceId)

### 安装pip和shadowsocks  
* sudo apt-get purge --auto-remove python-pip
* sudo apt-get update                           //此步骤可能时间无结果，可直接CTRL+C取消。
* sudo apt-get -y install python-pip
* sudo pip install shadowsocks

### 启动和配置shadowsocks  
* ulimit -n 51200
* echo 3 > /proc/sys/net/ipv4/tcp_fastopen
* ssserver -p [PORT] -k [PASSWORD] -m rc4-md5 --user nobody -d start
* 防火墙放行[PORT]   //20190914 16:16 新建azure-ecs-east-japan添加

### 配置shadowsocks自动启动：  
    - 配置/etc/shadowsocks.json  
    - 配置/etc/init.d/shadowsocks  
    - 配置/etc/init/  

### 错误解决办法undefined symbol: EVP_CIPHER_CTX_cleanup：

**现象：**
AttributeError: /usr/local/ssl/lib/libcrypto.so.1.1: undefined symbol: EVP_CIPHER_CTX_cleanup
shadowsocks start failed

**解决方法 ：**
1. vim /usr/local/lib/python2.7/dist-packages/shadowsocks/crypto/openssl.py
1. :%s/cleanup/reset/
1. :x
* openssl.py路径不同根据报错路径而定

**概要说明**  
替换文中libcrypto.EVP_CIPHER_CTX_cleanup.argtypes 为libcrypto.EVP_CIPHER_CTX_reset.argtypes 共两处，并保存  
详细参考链接：[解决cleanup没有定义错误](https://kionf.com/2016/12/15/errornote-ss/)


**5. 其他掉坑记录：**
1. 默认选择aws爱尔兰region，速度慢的像蜗牛；
2. 再次选择香港region，aws-console页面基本上无法打开，放弃；
3. 再选择日本region，创建ec2后，无法ssh、无法ping；
4. mate20pro/emui 9.0默认将杀死后台进程，shadowsocks进程很快就被杀死。


### 20191002 16:15认为速度过慢-价格过高-删除实例-使用azure-ecs-japan-2替代