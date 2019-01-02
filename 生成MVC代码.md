## 第一步
在`src/main/resources/template`目录下创建模版文件，如下图所示，我们在template下有一个演示模版`test.vm`

![启用MVC生成插件](./img/mvcg-create-template.png)

## 第二步
接着，我们启动程序，在`MVC*代码生成`选项卡中启用MVC层代码生成插件：

![启用MVC生成插件](./img/mvcg-enable.png)

## 第三步
然后，我们在如下图绿框所示的位置输入如下配置，图中

![启用MVC生成插件](./img/mvcg-config.png)
```yml

templateConfig:

  # 使用测试模版
  - template: test.vm        # 这一行代表使用哪个模版进行渲染
    destDir: src/main/java   # 这一行代表生成的文件保存到哪个目录
    destPackage: ${basePackage}.controller      # 这一行代表生成的文件所在的包名
    destFileName: ${entityName}Controller.java  # 这一行代表生成的文件名

```

