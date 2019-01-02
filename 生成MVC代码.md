## 第一步
在`src/main/resources/template`目录下创建模版文件，如下图所示。模版使用velocity模板引擎进行渲染，如果不知道该如何使用，可以参考在template下的演示模版。
在这里我们使用`test.vm`进行示范

![图片-创建模版](./img/mvcg-create-template.png)

## 第二步
接着，我们启动程序，在`MVC*代码生成`选项卡中启用MVC层代码生成插件：

![图片-启用插件](./img/mvcg-enable.png)

## 第三步
然后，我们在如下图绿框所示的位置输入如下配置（yml语法），templateConfig下可以有多个配置，这里我们先设置一个：

![图片-设置](./img/mvcg-config.png)

## 第四步
（假设已经连接好数据库并选好了要进行生成的表）  

点击生成按钮，即可在刚才指定的位置看到生成的文件



## 如何写mvc模版

在写mvc层代码的模版时，我们需要获取到表的信息，如各个字段的名称、Example中各个方法的名称等，在test.vm中演示了如何获取这些信息的遍历方式，可以参考test.vm进行mvc模版的编写
