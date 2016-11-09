java为了不重新造轮子,用JNI协议调用C语言.这是时代的产物.

#什么是JNI
java native interface（java本地接口）
ABI: application binary interface (应用程序二进制接口)

#为什么要使用JNI
* 复用很多优秀的c/c++代码
	- ffmpeg 多媒体播放器 
	- opencv 图形识别引擎
	- 7-zip  压缩
	- opencore 视频播放
* 效率问题
	- java代码跨平台，不直接操作硬件，虚拟机解释执行。垃圾回收机制。
	- art 在安装apk应用程序的时候，把apk里面的dex翻译成机器码（apk的体积会变大）
	- c代码直接操作硬件，程序员可以手工的释放内存
* 应用场景问题
	- c代码可以直接操作硬件。
	- java代码只能操作虚拟机(一次编译到处执行)
	- 智能家居操作硬件
	- 车载电脑（obd: onboard debug system)
* 特殊业务逻辑
	- c代码反编译困难，调试困难。
	- java代码反编译容易，很容易看懂。

#怎么使用JNI
* 看懂c代码（ 有c语言基础）
* 懂流程 （熟悉jni的规范）
* 熟练（NDK 工具 native develop kits）

#开发工具
dev-cpp.exe 
1. 轻量级开发工具
2. 编译器gcc c99标准

##c语言helloworld
1.声明头文件，相当于java的导包。
		#include <stdio.h> 
2.写main()方法 
			
		main(){
	
		}

3.为了观察程序执行的结果，需要调用windows系统的一个指令
		
		system("pause"); 


##C语言的基本数据类型
* java语言的8大基本类型 
	- int   4byte  32位
	- byte  1byte  8位
	- short 2byte  16位
	- long  8byte   64位
	- float 4byte   32位
	- double 8byte  64位
	- boolean 1byte 8位
	- char   2byte 16位

* c语言的基本数据类型
		sizeof();获取一个数据类型的长度 
	- char 1byte 8位 和java不同
	- long 4byte 32位和java不同
	- int  4byte 32位 和java一致
	- float 4byte 32位 和java一致
	- double 8byte  64位和java一致
	- short 2byte  16位 还可以表示java里面的char
	- 在c语言里面没有boolean类型，0假 非0真
	- 在c语言里面没有byte类型 可以用char表示byte类型。

* 修饰符的作用
	- signed 有符号
	- unsigned 无符号
> 1000 0000(负0)   ->  0111 1111+1(取反加1 ) = 1000 0000(负128)

> 缓冲区溢出漏洞。本质原因就是c语言不检查数组下标。不检查内存空间的越界。


##指针
指针就是 一块内存空间（内存地址）

* window 32位系统 寻址空间32位
	最多能表示出来4G内存地址的组合。
	计算机有一些硬件设备需要占用一些内存地址。
	留给用户的可用空间	不足3个G
* window 64位系统 寻址空间是64位


##*号的含义
* 如果跟着一种数据类型的后面int*  代表是一种指针变量， 存放的是一个内存地址。
* 如果\*号放在一个指针变量的前面， 代表的是取地址里面数据的操作 \*p 把p地址里面存放的数据取出来
* x*y  相乘


##指针变量和指针的概念
看世面上书的时候 指针变量和指针没什么区别
指针变量： 一个变量 int* p; p是指针变量
指针： 一块内存空间的地址


##值传递和引用传递
* 准确讲只有值传递。调用子函数所有的操作，都是值传递。
引用传递，还是值传递，传递是对象的地址

##所有程序执行的内存分配的特点。
子函数一旦执行完毕后，内存空间会被系统回收。



##指针和数组之间的关系
* 数组名就是数组元素的首地址
* 数组是一块连续的内存空间，每个元素之间的距离跟数据的类型有关
* 数组名字取地址，得到的还是数组的首地址
* arr[i]  ==  *(arr+i)


##指针的运算
只能计算连续的内存空间


##动态内存和静态内存
* 动态内存 
	- new 对象这就是动态申请内存
* 静态内存
	- 方法体 int i； 静态内存
##结构体
	*跟java里面的class非常类似
	*编译器，把结构体进行一个对齐操作。 提高内存寻址的效率
##联合体
	*联合体中只能存储一种数据类型的数据
	*如果有多个数据类型，那么联合体的长度是联合体中最长类型的长度
##宏定义
	*就是定义别名，关键字是type of
	

#JNI开发的流程
规范，中间人，中间件 c/c++ <---> java
NDK： native develop kits 谷歌给安卓程序员提供的一个做jni开发的工具


##NDK开发工具的目录结构
- doc 开发帮助文档
- build c语言编译的工具链 cygwin 
- platform 平台： 指定了编译针对的Android平台
	- arm  处理器架构  手机平板电脑 三星 摩托 
	- mips 处理器架构  开源的处理器架构（龙芯）
	- x86  处理器架构  台式机 笔记本（intel，AMD）
>交叉编译： 使用交叉编译工具链在一个平台下编译出来另外一个平台可以运行的二进制代码
>c词法分析 语法分析 编译原理
- prebuild 预编译工具目录
	.java -->.class --->jvm -->解释执行（java翻译机器语言）
	.c --> .o --->根据机器类型链接 -->机器代码

- sample 示例代码
- source 工具链的源码
- tool chains 工具链
- ndk-build.cmd 编译c代码的工具脚本

## 开发流程
* JAVA程序员 搞Android开发
* c程序员 搞c开发，实现业务功能（例如用c实现一个加密算法）
* JNI工程师（胶水）
	- 定义java的接口
	- 定义c的接口

##cdt Eclipse的插件
c/c++ develop tools,可以让c/c++的语法高亮显示。
编译c代码。ndk交叉编译的工具链。



##JNI开发的流程
1. 现在java代码里面声明一个native的方法
	 	public native String helloFromC();
2. 在Eclipse的工程目录下创建一个文件夹 名称jni
3. 编写c代码，按照规范编写
		jstring Java_com_itheima_hellojni_MainActivity_helloFromC(JNIEnv* env,jobject obj){
			char* str = "hello from c !!";
			//在jni规范里面 在jni环境的结构体里面
			//jstring     (*NewStringUTF)(JNIEnv*, const char*);
			//转化成了java的字符串
			return (*(*env)).NewStringUTF(env,str);
		}
		Java_包名_类型_方法名（jvm虚拟机的指针，调用者对象）
4. ndk-build.cmd指令编译c代码
5. 配置Android.mk文件
		#指定编译的文件夹  指定当前文件目录
		LOCAL_PATH := $(call my-dir)
		#编译器会定义很多的临时变量，中间变量，最好清空所有的中间变量。
		include $(CLEAR_VARS)
		#编译出来模块的名称
		LOCAL_MODULE    := hello
		# 编译的源代码的名称
		LOCAL_SRC_FILES := hello.c
		
		#编译一个动态库，静态库
		#静态库 文件名.a   包含所有的函数并且函数运行的依赖，体积大，包含所有的API
		#动态库 文件名.so  包含函数，不包含函数运行的依赖，体积小，运行的时候，去操作系统寻找需要的API
		include $(BUILD_SHARED_LIBRARY)
6. 生成一个.so的动态链接库
7. 在java代码里面，把动态链接库加载到jvm虚拟机
		static{
			System.loadLibrary("库文件名称不带前缀，后缀名");
		}
8. 像调用一般java代码一样调用native的方法



##JNI应用场景
银行手机客户端应用。钱。
JAVA 非常容易反编译。

* c代码已经写好了（）
* java代码和c代码同时开工



##JNI开发的常见错误
1. 写错了load的library 
		java.lang.UnsatisfiedLinkError: Couldn't load hell0: findLibrary returned null

2. Android.mk文件编写错误
		/jni/Android.mk:4: *** missing separator.  Stop.

3. LOCAL_MODULE配置不能有扩展名
		//jni/Android.mk:hello.so: LOCAL_MODULE_FILENAME must not contain a file extension
4. c或者c++的源文件名称配置错误
		objs/hello/helo.o'.  Stop.
5. 如果使用了错误的cpu平台
		java.lang.UnsatisfiedLinkError: Couldn't load hello: findLibrary returned null
		添加多cpu平台的支持 APP_ABI := armeabi armeabi-v7a x86

6. c语言方法名称错误，导致java代码无法寻找到c代码
		Caused by: java.lang.UnsatisfiedLinkError: Native method not found: com.itheima.hellojni.MainActivity.helloFromC:()Ljava/lang/String;
	
7. 应用程序闪退
		06-25 07:31:46.698: I/dalvikvm(1871):   #00  pc 0008ee6d  /system/lib/libdvm.so
		06-25 07:31:46.698: I/dalvikvm(1871):   #01  pc 000738ca  /system/lib/libdvm.so
		06-25 07:31:46.698: I/dalvikvm(1871):   #02  pc 000739f4  /system/lib/libdvm.so
		06-25 07:31:46.698: I/dalvikvm(1871):   #03  pc 00038f5b  /system/lib/libdvm.so
		06-25 07:31:46.698: I/dalvikvm(1871):   #04  pc 0003bdbd  /system/lib/libdvm.so
	要么就是c代码有逻辑错误
	要么编码问题，中文或者空格路径



##KISS
Keep it simple stupid

1：JNI开发的常见错误
1. 写错了load的library 
		java.lang.UnsatisfiedLinkError: Couldn't load hell0: findLibrary returned null

2. Android.mk文件编写错误
		/jni/Android.mk:4: *** missing separator.  Stop.

3. LOCAL_MODULE配置不能有扩展名
		//jni/Android.mk:hello.so: LOCAL_MODULE_FILENAME must not contain a file extension
4. c或者c++的源文件名称配置错误
		objs/hello/helo.o'.  Stop.
5. 如果使用了错误的cpu平台
		java.lang.UnsatisfiedLinkError: Couldn't load hello: findLibrary returned null
		添加多cpu平台的支持 APP_ABI := armeabi armeabi-v7a x86

6. c语言方法名称错误，导致java代码无法寻找到c代码
		Caused by: java.lang.UnsatisfiedLinkError: Native method not found: com.itheima.hellojni.MainActivity.helloFromC:()Ljava/lang/String;
	
7. 应用程序闪退
		06-25 07:31:46.698: I/dalvikvm(1871):   #00  pc 0008ee6d  /system/lib/libdvm.so
		06-25 07:31:46.698: I/dalvikvm(1871):   #01  pc 000738ca  /system/lib/libdvm.so
		06-25 07:31:46.698: I/dalvikvm(1871):   #02  pc 000739f4  /system/lib/libdvm.so
		06-25 07:31:46.698: I/dalvikvm(1871):   #03  pc 00038f5b  /system/lib/libdvm.so
		06-25 07:31:46.698: I/dalvikvm(1871):   #04  pc 0003bdbd  /system/lib/libdvm.so
	要么就是c代码有逻辑错误
	要么编码问题，中文或者空格路径
2：JNI自动生成头文件
	使用javah命令
3：c语言里面打印log的用法怎么做
	宏定义
	Android.mk中可以添加一段文字 LOCAL_LDLIBS+=-llog，引入一个.so的动态库文件
4:C代码调用java代码的步骤
	a)	找到java里面的一个Class。(必须使用全路径，使用”/”)
	b)	找到Class里面的一个方法
	c)	调用clazz里面的那个方法
5:c代码和cpp代码的区别
	1、	C和C++的主要区别在于，C++引入了面向对象的一些新特性，因此在编译的时候，会生成中间代码，并引入静态的函数库然后再编译.so文件.
	2、	如果是C++代码，一定要引入生成的头文件，否则运行的时候，会报错
	