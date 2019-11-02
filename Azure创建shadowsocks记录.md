### 1. 基本信息
* 时间：20190914 15:15  
* ECS规格：ecs-east-japan/Linux (ubuntu 18.04)/标准 B1ls (1 vcpu，0.5 GiB 内存)/临时 OS 磁盘  
* 单价估计*：$0.0068/小时  
* 实例概况*：[ecs-east-japan](https://portal.azure.com/?quickstart=true#@yzchaohotmail.onmicrosoft.com/resource/subscriptions/5c615dda-84da-43b4-8ed9-c85814990351/resourcegroups/%E9%BB%98%E8%AE%A4%E8%B5%84%E6%BA%90%E7%BB%84/providers/Microsoft.Compute/virtualMachines/ecs-east-japan/overview)  
* 步骤： 参考 [第一次创建shadowsocks记录](https://github.com/yzchaogmail/shadowsocksr/wiki/%E7%AC%AC%E4%B8%80%E6%AC%A1%E5%88%9B%E5%BB%BAshadowsocks%E8%AE%B0%E5%BD%95)  
### 2. 补充步骤：需要将shadowsocks监听的端口号放通防火墙。
### 3. 基本体验：实际测试比aws-ec2的速度快多了。pornhub浏览毫无压力

### 4. 运维、调整、体验记录
* 【20190919】 22:30-23:30，发现原ip被墙，更换IP解决。不知道为什么一定要通过Wi-Fi引流一下才可以
* 【20191102】 cpu-mem-disk占用率很高，嫌疑被人攻击，删除azure。
  * azure服务相对aws服务，除了速度、没有提供更多有效服务；
  * 作为测试、实验，azure已经完成历史使命；
  * azure可以作为aws的备选；