### 1、介绍
**KeTinyPlugin**是一款运行在IntelliJ ide中的，使用**TinyPng**服务对图片进行压缩的插件。

  TinyPng是一款图片压缩工具，压缩率能达到 50% 以上，图片在压缩之前和之后几乎看不出差别。
在设计师中比较流行。不了解的同学可以去官网了解一下。[TinyPng官网](https://tinypng.com)

### 2、功能介绍
* 对单张、多张图片进行压缩
鼠标右键点击图片和文件，点击compress按钮，便可以对图片进行压缩

![image.png](https://upload-images.jianshu.io/upload_images/1728184-a1af9a46315b8711.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

* 选择图片批量压缩
Tools -> Choose images to compress 选择图片，便可以进行压缩

* 添加api key
由于TinyPng服务一个key只能每个月压缩500张图片，如果每个月500张的压缩量还不能满足你的需求的话，你可以在设置中添加多个apiKey值
保证图片的正常压缩。

![image.png](https://upload-images.jianshu.io/upload_images/1728184-54a1a1965f6b1397.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### Fix bug
* **1.1.0** 完成图片压缩基本功能
* **1.2.0** 修复默认apiKey无效之后，无法压缩图片的问题
* **1.3.0** 修复设置项保存失败问题


