### Linux介绍
    Linux是基于文件的操作系统，硬件驱动以及配置全部以文件形式描述。独有权限验证识别系统。
### Linux文件类型
    d  目录文件。
    l  符号链接(指向另一个文件,类似于windows下的快捷方式，也称软地址)。
    s  套接字文件。
    b  块设备文件,二进制文件。
    c  字符设备文件。
    p  命名管道文件。
    -  普通文件，或更准确地说，不属于以上几种类型的文件。
### Linux分类
##### 主流的就是安装包管理体系进行分类:
   
-   deb体系：debian、ubuntu
-   rpm体系：redhat、fedora、opensuse、redflag、centos

### Android 使用linux版本
   
    内核版本 2.6.x

### Android操作系统的目录结构
##### /data目录： 保存应用程序的数据
	 *  /data/app目录 用户安装的应用程序的apk
	 *  /data/anr目录 开发人员使用定位anr异常
	 *  /data/system目录 系统配置信息，注册表

### dev 目录
    devices 英文单词的缩写 设备描述
### mnt 目录
     外置的挂载上来的设备 
### sdcard 目录
    u盘

### proc 目录
     配置，状态信息

### sbin 目录
    adbd 通讯客户端

### system 系统目录文件夹（重要） Android系统标准目录结构
	* /system/app目录 系统应用程序目录 默认卸载不掉
	* /system/bin目录 可执行的二进制程序
	* /system/exc 扩展目录
	* /system/fonts 字体目录
	* /system/framework 框架平台中间件
	* /system/lib 类库 c/c++代码
	* /system/media 媒体资源 
	* /system/tts 语音发声引擎 不支持中文
	* /system/usr 用户设备的配置信息 按键编码映射
	* /system/xbin 二进制文件，为开发人员提供的二进制文件

## 问题揭晓

####  1、程序安装以后把程序的包名等信息记录在哪里?
         /data/system/packages.list
         /data/system/packages.xml

####  2、用户安装的应用程序 apk 在哪个目录?
         /data/app

####  3、应用程序私有数据放在哪个目录下面?
        /data/data/包名

####  4、Android 应用程序 anr 出错信息放在什么位置？
        /data/anr

####  5. 增加或者删除系统预置应用去哪个目录？
	    /system

####  6. 修改系统字体应该去哪个目录下面查找？
        /system/conf

####  7. 学完 android 操作系统目录结构有什么作用？
