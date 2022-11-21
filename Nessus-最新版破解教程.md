# 一、前言概述
最近在驻场运维，一直在熟悉客户的一款主流扫描器Nessus，然后就想找个破解版的来练练手，虽然感觉不太能跟客户花钱买的企业版相比，但是用起来也还是不错的。
Nessus是目前全世界最多人使用的系统漏洞扫描与分析软件。总共有超过75,000个机构使用Nessus作为扫描该机构电脑系统的软件。Nessus号称是世界上最流行的漏洞扫描程序,通常包括成千上万的最新的漏洞，各种各样的扫描选项，及易于使用的图形界面和有效的报告。
# 二、Nessus 下载
进入官网下载地址，根据自己的操作操作系统选择下载的版本。本文以windows系统为例。（kali安装也是不错的选择，和Acunetix安装在同一台设备上可以节省资源）
<img width="920" alt="image" src="https://user-images.githubusercontent.com/56382203/202959920-1649e729-99ef-4a3d-918d-0e8cc94aedc5.png">
# 三、Nessus 安装
下载好安装包Nessus-8.8.0-x64.msi后，windows系统直接双击安装即可。
<img width="714" alt="image" src="https://user-images.githubusercontent.com/56382203/202959966-8fe24cfb-7f46-450d-9618-8910dc807e68.png">

安装完成后进行系统设置，打开访问网址 https://127.0.0.1:8834，初始化扫描器。

根据提示步骤，选择 Managed Scanner
<img width="685" alt="image" src="https://user-images.githubusercontent.com/56382203/202959992-5c81dffc-aae0-4bc6-abde-f9206e2938f0.png">

再选择 Tenable.sc
<img width="533" alt="image" src="https://user-images.githubusercontent.com/56382203/202960017-7d01918b-c63f-4869-9c06-2aa543d14fa9.png">

最后，点击继续，创建账号密码即可登录。

<img width="625" alt="image" src="https://user-images.githubusercontent.com/56382203/202960038-c295adfd-80d5-49c0-b7a8-841d0910b6d6.png">

# 四、更新漏洞库
首先注册Nessus账号
注册地址：https://zh-cn.tenable.com/products/nessus/nessus-essentials
<img width="840" alt="image" src="https://user-images.githubusercontent.com/56382203/202960076-6cbd84b3-fb83-4c24-96e3-1138b657339d.png">

之后会收到一封邮箱邮件，复制邮件里的 Activation Code 值

<img width="800" alt="image" src="https://user-images.githubusercontent.com/56382203/202960108-ef2d6d73-dccf-4559-87fd-52c0a8ae13c6.png">

再打开 Nessus 本地安装目录，执行CDM命令获取 Challenge Code 值

<img width="788" alt="image" src="https://user-images.githubusercontent.com/56382203/202960133-c615fe20-e34d-40fc-8174-372d93f74d87.png">

访问更新包链地址，填写 Challenge Code 和 Activation Code 获取 all-2.0.tar.gz 文件。
更新包地址：https://plugins.nessus.org/v2/offline.php

<img width="672" alt="image" src="https://user-images.githubusercontent.com/56382203/202960170-2fd6371f-8b9c-4d12-a916-d1b386aeb50b.png">

将下载好的 all-2.0.tar.gz 文件放到 Nessus 的安装目录下，然后执行如下更新命令：

<img width="774" alt="image" src="https://user-images.githubusercontent.com/56382203/202960211-2a06a618-89a2-49aa-8d75-6b7958ae1117.png">

注意：更新完漏洞库后，记住version版本号，如上述中的version版本号为202003232053，之后破解时会用到这个。

# 五、Nessus 破解
修改安装目录下的配置文件 plugin_feed_info.inc，可以用 Everything 工具快速查找到该文件。
C:\ProgramData\Tenable\Nessus\nessus\plugin_feed_info.inc
C:\ProgramData\Tenable\Nessus\nessus\plugins\plugin_feed_info.inc

<img width="862" alt="image" src="https://user-images.githubusercontent.com/56382203/202960293-099949c0-bc31-411c-9621-ce62f87dab88.png">

注意：如果没有找到plugin_feed_info.inc文件，那就在相应目录下自己手动新建下就好了。

同时修改这两个目录下的配置文件内容如下，其中PLUGIN_SET的值就是之前更新漏洞库时的版本号 202003232053 ：
PLUGIN_SET = "202003232053";
PLUGIN_FEED = "ProfessionalFeed (Direct)";
PLUGIN_FEED_TRANSPORT = "Tenable Network Security Lightning";

最后，打开系统任务管理器，点击服务栏，找到 Tenable Nessus，鼠标右击点击重新启动即可，由于要加载漏洞库，所以需要耐心等待。
<img width="762" alt="image" src="https://user-images.githubusercontent.com/56382203/202960350-9cdf2420-d269-4531-9362-5e33e4c5865e.png">

此时，再访问 https://127.0.0.1:8834/ 登录账号后，查看漏洞库已更新至最新版，而且是无限制IP。
<img width="803" alt="image" src="https://user-images.githubusercontent.com/56382203/202960398-cef2c068-31b8-4cbd-9652-df7c421b135e.png">

# 六、Nessus 使用
新建扫描，填写扫描配置信息，然后保存
<img width="767" alt="image" src="https://user-images.githubusercontent.com/56382203/202960438-f28825a3-30fe-4e4f-8c58-60f7a4942974.png">

# 七、注意事项
如果你在破解完后使用工具扫描网站，发现每个目标扫描时间都是几秒钟就立刻结束，扫描不到任何漏洞。那么很有可能是你在破解重启Nessus服务环节的时候，软件自动把Nessus的漏洞库插件全清除了，也就是在安装目录下（C:\ProgramData\Tenable\Nessus\nessus\plugins\）没有任何漏洞插件文件了。
如果真碰到这种情况，那就按照之前的步骤重新更新下漏洞库，然后再破解一遍。或者是在更新完漏洞库后，将nessus\plugins\目录拷贝一份，等破解完重启服务，重进Nessus加载完后退出，再将事先拷贝的文件复制回去。
