## 前言

安卓版爬塔mod的项目结构与pc版相比几乎没有太大区别，因此只要你会开发pc版的mod，安卓版的mod开发也能很快上手！

## 开始制作

### 几点需要注意的点

1. 安卓版mod与pc版mod相比的一大特性：modId更重要了。
ModbileTheSpire需要通过modId来拿到对应jar包内的资源，因为安卓加载资源的方式跟Windows不一样。
ModbileTheSpire只能通过这种方式加载到jar包内的资源。

2. 跟pc版的mod一样，安卓版mod也可以使用maven来进行项目依赖的管理。
以下就假定你使用maven来进行项目的依赖管理。

### 项目结构

遵循如下约定：

src目录下需要有一个以你modId为名的包(首字母小写)

在这个包下，需要有一个以你modId为名的类，作为主类。
这个类中需要有一个名为initialize的无参静态方法，在游戏启动时ModbileTheSpire会去调用它。

在工程的resources文件夹下需要有一个名为ModTheSpire.json的文件，内容格式如下：

    {
      "modId": "AndroidTestMod",
      "modName": "Android Test Mod",
      "modVersion": "1.0",
      "descriptions": {
        "zhs": ["安卓爬塔测试mod"],
        "eng": ["STS android test mod."]
      },
      "authorList": ["Temple9"],
      "dependencies": []
    }
    
### 项目依赖

需要引用我提供的[SlayTheSpire-android.jar](https://github.com/tldyl/ModbileTheSpire/releases/tag/1.1)，以及libGDX1.9.5

pom.xml模板：

    <?xml version="1.0" encoding="UTF-8"?>
    <project xmlns="http://maven.apache.org/POM/4.0.0"
             xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
             xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
        <modelVersion>4.0.0</modelVersion>
    
        <groupId>demoMod</groupId>
        <artifactId>android-test-mod</artifactId>
        <version>1.0</version>
    
        <dependencies>
            <dependency>
                <groupId>com.megacrit.cardcrawl</groupId>
                <artifactId>slay-the-spire-android</artifactId>
                <version>2.2</version>
                <scope>system</scope>
                <systemPath>${basedir}/lib/SlayTheSpire-android.jar</systemPath>
            </dependency>
            <dependency>
                <groupId>com.badlogicgames.gdx</groupId>
                <artifactId>gdx</artifactId>
                <version>1.9.5</version>
            </dependency>
        </dependencies>
    
        <build>
            <finalName>AndroidTestMod</finalName>
            <plugins>
                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-compiler-plugin</artifactId>
                    <version>3.7.0</version>
                    <configuration>
                        <source>1.8</source>
                        <target>1.8</target>
                    </configuration>
                </plugin>
            </plugins>
            <resources>
                <resource>
                    <directory>src/main/resources</directory>
                    <excludes>
                        <exclude>**/*.psd</exclude>
                    </excludes>
                </resource>
            </resources>
        </build>
    </project>
至此，开发的准备工作完成！

## 使用接口
跟pc版的basemod相似，ModbileTheSpire也采用了Subscriber的模式，目前可用的接口如下(后续会不断更新新接口)：

    EditCardsSubscriber
    EditCharactersSubscriber
    EditKeywordsSubscriber
    EditRelicsSubscriber
    EditStringsSubscriber
    ModelRenderSubscriber
    OnCardUseSubscriber
    PostBattleSubscriber
    PostCreateStartingDeckSubscriber
    PostEnergyRechargeSubscriber
    PostInitializeSubscriber
    PostRenderSubscriber
    PostUpdateSubscriber
    PreRenderSubscriber
    PreUpdateSubscriber
    RenderSubscriber
    SetUnlocksSubscriber
    StartGameSubscriber
    StartActSubscriber
与pc版相比，这些接口会显得更为重要，因为在安卓的运行环境下，patch是不被允许的，因此mod的局限性会更大，而提供尽可能多的接口可以对这种局限性进行一些补偿。

## 加载图片(Texture)和文本

安卓版mod加载图片的方式跟在pc版有所区别，`Texture t = new Texture("图片路径");`这种写法在安卓下是行不通的，需要改写为：`Texture t = AssetLoader.getTexture(modId, "图片路径");`加载jar包中的文本也是同理，用`AssetLoader.getString(modId, "文本路径");`方法即可。

## 项目调试(有安卓开发经验的可以忽略此部分，直接在logcat里看就可以了)

与pc版不同，安卓爬塔闪退后没法查看报错信息，这给调试带来了很大困难。我在游戏主循环的try...catch块中加入了一段代码，用来将游戏闪退时报出的异常信息写入文件供开发者查看。

错误日志文件位于手机内部存储(或sd卡)根目录下的SpireCrashLog.txt文件中。

## 将打好的jar包转换为安卓可识别的格式(有安卓开发经验的可以忽略此部分，d8工具不香吗)
需要使用一个工具：dex2jar

请自行搜索并下载

转换步骤：

1. 将jar包拖放至`d2j-jar2dex.bat`上，稍等片刻就会生成转换完成的dex文件，将这个dex文件重命名为classes.dex后放入原来的jar包中，并删除jar包中存放class文件的包。
2. 进入jar包中的META-INF文件夹中，在MANIFEST.MF中加上这么一行：

    Dex-Location: classes.dex

转换完成。

## 样例工程

更多使用样例可以查看我的样例工程[AndroidTestMod](https://github.com/tldyl/AndroidTestMod)
