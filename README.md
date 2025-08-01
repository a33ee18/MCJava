## Minecraft Java服务端搭建教程

> 这个教程的服务端为Fabric。（可安装Mod）
>
> 运行环境为Windows 7 （Server 2008）及更新版本（64-bit）。

##### 1.安装 Java

​      1.7-    推荐 Java8

​      1.8+   推荐 Java8或 Java11

​      1.16+ 推荐 Java11或 Java16

​      1.18+ 推荐 [Java17](https://download.oracle.com/java/17/archive/jdk-17.0.11_windows-x64_bin.exe)

> 点击彩色字体可直接跳转至下载页面。

##### 2.配置服务器核心

> 这里将以1.18.2为例。这也是我们最常用的版本。

Fabric核心：[点击下载](https://meta.fabricmc.net/v2/versions/loader/1.18.2/0.16.14/1.0.3/server/jar)

下载完成后，你会得到一个名为

**fabric-server-mc.1.18.2-loader.0.16.14-launcher.1.0.3.jar**的文件。

这个名字太长了。我们直接将它重命名为**server.jar**。

​    新建一个空的文件夹,名字随便起,**不是中文就行**

​    然后把下载的**server.jar**丢进去

​    在这个文件夹里，右键新建一个文本文档，

​    双击打开，里面像这样编辑

`java -Xmx2G -Xms1G -jar server.jar nogui`

​    其中，-Xmx指服务端分配的最大内存，-Xms指最小内存。

​    这两个参数按照你服务器端内存大小来调整。（通常不用调）

​    最后保存(Ctrl+S)然后**把.txt文件修改为.bat文件**就完成了。

> 为了方便，将.bat文件名称修改为**Run.bat**。

**3.初次启动服务器修改配置**

​    运行之前已创建好的**Run.bat**文件。

​    初次运行，cmd窗口显示**正在下载服务端**，下载完成后闪退。

​    这时候找到这个目录里的**eula.txt**文件。双击编辑。

​    将最后一段的**false**改为**true**。保存(Ctrl+S)。

​    再找到这个目录里的**server.properties**。右键记事本打开。

​    将文件里的**online-mode**后的**true**改为**false**。保存(Ctrl+S)。

​    重新运行**Run.bat**。等待生成世界。

​    等待cmd窗口出现**Done (xx.xxxs)! For help, type "help"**字样。

​    此时服务器已创建完成。

##### 4.内网穿透

> 现在运营商已不会为家庭宽带提供公网IP。
>
> 所以其他人访问你的服务器时，就需要通过内网穿透来获取公网IP。
>
> 这里以SakuraFrp为例。
>
> 注册SakuraFrp需要成年实名认证。若你无法认证，请联系我获得访问密钥。

​    SakuraFrp软件安装包：[点击下载](https://nya.globalslb.net/natfrp/client/launcher-windows/3.1.3.2/SakuraLauncher.exe)

​    打开SakuraFrp，点击隧道右方加号（+）创建隧道。

​    节点选择离你所在地较近的地区。

***隧道类型：TCP隧道***

***隧道名：MCL***

***本地IP：本地主机（127.0.0.1）***

***本地端口：25565***

***其他设置留空***

​    创建成功后，开启隧道。

​    点击左侧栏**日志**，找到隧道节点的IP地址。

​    客户端就通过这个地址来连接到你的服务器。

​    **至此，创建服务器所有步骤圆满完成。**

##### 5.注意事项

​    再次启动服务器时，只需**运行Run.bat**和**开启SakuraFrp隧道**即可。

​    在cmd命令中输入**stop**以关闭服务器。最好不要直接关掉cmd窗口。

##### 作者：Alex-YG
