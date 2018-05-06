## Camtd是什么
Camtd是一款Chrome多线程下载管理器扩展，可以接管Chrome的默认下载行为，成为Chrome的默认下载器。

Camtd依赖于Aria2，这就意味着安装Camtd这个插件后，你的Chrome就拥有了：自由调节下载线程数，自定义下载速度限制，设置下载代理，自定义下载的Http头，可下载FTP/SFTP文件，支持磁力链接下载，支持BT种子下载，支持Matelink下载等等强大下载功能。

## 如何安装Camtd
### 1. 安装Aria2
因为Camtd依赖于Aria2，所以电脑上首先要安装Aria2软件，Aria2官网：[https://aria2.github.io](https://aria2.github.io)，Aria2是全平台支持的，也就说Windows、Linux、MacOs都可以安装，这里不对安装过程做详细描述，请自行百度`Aria2安装教程`，网上有很多优秀的教程教你如何一步步安装Aria2。

### 2. 启动Aria2
安装好Aria2后，还需要启动Aria2服务，最简单的方式是在命令行执行命令:

`aria2c --enable-rpc --rpc-listen-all=true --rpc-allow-origin-all`

验证是否启动成功的方法是访问链接：[http://localhost:6800/jsonrpc?jsoncallback=1](http://localhost:6800/jsonrpc?jsoncallback=1) ,如果可以正常访问，说明Aria2服务启动成功了。

这种方式启动Aria2后，每次电脑开机都不要重新执行启动命令，有点麻烦，Aria2是可以设置成开机启动的，具体方法也请自行百度。

### 3. 安装Camtd
有2种获取Camtd的方式：
1. 从Chrome Webstore获取：[https://chrome.google.com/webstore/detail/camtd-aria2-download-mana/lcfobgbcebdnnppciffalfndpdfeence?utm_source=chrome-ntp-icon](https://chrome.google.com/webstore/detail/camtd-aria2-download-mana/lcfobgbcebdnnppciffalfndpdfeence?utm_source=chrome-ntp-icon)

2. 从Github releases 获取crx文件: [https://github.com/jae-jae/Camtd/releases](https://github.com/jae-jae/Camtd/releases)

## 如何配置Camtd
一切准备就绪后，就可以使用Camtd了，Camtd默认的配置应该就可以正常工作了，如果工作不正常，请检查2个地方的配置，看下图演示,主要是要正确配置Aria2的RPC链接地址：
![setting.gif](https://cdn.rawgit.com/jae-jae/_resources/master/setting.gif)
第一处配置：
![dfasdfdf232.png](https://cdn.rawgit.com/jae-jae/_resources/master/dfasdfdf232.png)
第二处配置：
![xxxe3333.png](https://cdn.rawgit.com/jae-jae/_resources/master/xxxe3333.png)

