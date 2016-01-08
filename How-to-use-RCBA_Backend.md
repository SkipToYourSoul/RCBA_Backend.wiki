### 使用准备：

**1.编辑config文件夹中的RC.conf.template配置文件：**

maxTokenCount:在token更换策略中每个token使用的最大次数。

tokenFile:存放token文件的位置，程序中token以本地文件的格式存放，文件每一行为一个token，如（2.00ZTR92BmNsuODd4d45e0a4duSHzeC）。
（在这里，所有的token需要用户自己提供）

uidFile:大V用户的id，在该文件中你可以加入你所关注的用户。

其余文件:其中结果文件存放于（statusDir）中，其余文件皆为程序的中间控制文件。
（注：运行之前将RC.conf.template文件的后缀名.template去掉）

**2.Token的获取**

token为获取数据的授权吗，具体获取的策略可参考：http://open.weibo.com。

**3.Weibo4j的使用**

src/main/java/Weibo4j包为新浪提供的接口，在Weibo.java文件中可自定义需要使用的接口。

### 实时爬虫使用方法：