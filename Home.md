# 怎么使用 BGmi？

## 获取当季动漫信息
命令：`bgmi cal all`  
![](https://raw.githubusercontent.com/RicterZ/BGmi/gh-pages/images/1.png)  

## 添加、删除订阅
当您在所有当季动漫中挑选好您要追的动漫的时候，请用以下命令进行订阅。  
**注意，如果动漫名称中有特殊字符、空格等，记得用单引号包裹。**  
命令：`bgmi add 'Re：從零開始的異世界生活'  '線上遊戲的老婆不可能是女生？' '在下坂本，有何貴幹？' 'JoJo的奇妙冒險 不滅鑽
石' '超時空要塞Δ'`  
当您不想追某个番时，请用如下命令**删除订阅**：  
命令：`bgmi delete --name '超時空要塞Δ'`  
抑或**删除所有订阅**：  
命令：`bgmi delete --clear-all`  
![](https://raw.githubusercontent.com/RicterZ/BGmi/gh-pages/images/2.png)  

## 添加、删除字幕组过滤器
当您想指定下载某几个字幕组的番时，请用以下命令进行过滤。  

**得到字幕组列表**：
命令：`bgmi filter 'Re：從零開始的異世界生活'`  
**请注意，如果字幕组的分隔符为`.`而不是','，说明这个是联合发布的番，只需要订阅`.`分割的最开始的字幕组**  
![](https://raw.githubusercontent.com/RicterZ/BGmi/gh-pages/images/3.png)  
**另外，有的字幕组名称和获取的列表不同，具体请参考 [http://share.dmhy.org](http://share.dmhy.org)**  
**添加过滤器**：   
命令：`bgmi filter 'Re：從零開始的異世界生活' 'DHR,惡魔島'`  
**移除过滤器**：  
命令：`bgmi filter 'Re：從零開始的異世界生活' 'DHR' --remove`  
同时你也可以用`--remove-all`选项移除所有过滤器。  
![](https://raw.githubusercontent.com/RicterZ/BGmi/gh-pages/images/4.png)  
最后，用如下命令查看过滤器效果：  
命令：`bgmi fetch 'Re：從零開始的異世界生活'`  
![](https://raw.githubusercontent.com/RicterZ/BGmi/gh-pages/images/5.png)  

## 安装 xunlei-lixian
默认 BGmi 依赖于 xunlei-lixian 脚本进行下载。
当然如果您有时间精力，欢迎提供新的下载方法。请查阅 [DownloadService](https://github.com/RicterZ/BGmi/wiki/DownloadService)。  

如下命令**安装 xunlei-lixian**。
命令：`bgmi install`  
接着按照下图方式进行配置。  
![](https://raw.githubusercontent.com/RicterZ/BGmi/gh-pages/images/7.png)  

## 下载更新
当动漫更新时，就可以下载了。  
命令：`bgmi update --download`  
![](https://raw.githubusercontent.com/RicterZ/BGmi/gh-pages/images/6.png)  

推荐将此命令加入到 crontab 里，事实上，在安装的时候默认已经添加到 crontab 了，每两个小时执行一次更新。  
![](https://raw.githubusercontent.com/RicterZ/BGmi/gh-pages/images/8.png)  

那么，最终更新的番在哪里找到呢？在您的个人目录下的 .bgmi/bangumi 文件下。  

    >>> ~ tree .bgmi/                                                                                                  
    .bgmi/
    └── bangumi
        └── JoJo的奇妙冒險 不滅鑽石
            └── 6
                └── [Haretahoo.sub][JoJo's Bizarre Adventure - Diamond is Unbreakable][06][BIG5][720P]
                    └── [Haretahoo.sub][JoJo's Bizarre Adventure - Diamond is Unbreakable][06][BIG5][720P].MP4

