# 获取设备ID运行参数

由于目前有新设备短信验证，所以在不知道手机设备ID的情况下，需要验证码登录一下服务。  
主要是配置`DEVICE_ID`和`DEVICE_SEED`参数。

`DEVICE_ID`是传递到服务器的设备ID，服务器通过它判断是不是新设备。  
`DEVICE_SEED`是用于自动生成`DEVICE_ID`的生成种子，可以避免手动输入一大串`DEVICE_ID`。

需要把代码下载到电脑才能进行下面的步骤。

## 操作步骤

如果此前已经下载过代码，可以直接跳到运行批处理步骤

### 1.下载代码

在项目主页依次点击按钮：Code=>Download ZIP，下载代码包。  
或使用git命令：

```shell
git clone --depth=1  https://github.com/System233/time-helper.git
cd time-helper
```

### 2.安装NodeJS

网站：https://nodejs.org/zh-cn/  
打开NodeJS官网，下载Node 14并安装。

### 3.安装运行依赖

解压第一步下载的代码，并打开解压后的目录，在资源管理器的空白位置按下shift+右键，选择`在此处打开cmd/powershell`  
然后输入命令：`npm install`

如果安装很慢，可以先跑一句，这个命令，更换下载源。  
`npm config set registry http://registry.npm.taobao.org/`

### 4.配置运行参数

在代码文件夹跟readme.md文件同级的位置新建一个批处理文件，名字随意，例如test.cmd，输入如下代码并保存

```cmd
@echo off
set TYPE=sms
set USERNAME=用户名
set PASSWORD=密码
set DEVICE_SEED=随便数字,保持相同即可
npm run appId
```

如果你想手动指定设备ID，而不是用`DEVICE_SEED`自动生成，可以把`DEVICE_SEED`参数换成`DEVICE_ID`（谨慎）。

在第三步打开的cmd窗口中输入你刚刚建立的批处理文件名,例如test.cmd；powershell窗口要在文件名前面加.\，表示在当前位置，例如.\test.cmd。  
运行之后，脚本会提示输入验证码，手机上也应该收到一条验证码，将此验证码填入并回车  

若登录成功，应该会输出打卡项目列表

### 5.测试密码登录

用记事本打开第四步中建立的批处理文件，将TYPE=sms更改为TYPE=password，保存并再次运行。

如果没有问题，应该会输出打卡项目列表。

### 6.完成配置

前几步配置的设备ID已经登录过服务，不会再提示验证码登录，刚刚在脚本里写的`DEVICE_SEED`或`DEVICE_ID`就是你的运行参数。  

至此，参数获取完成。


## Linux系统说明

对于linux系统，脚本代码大致相同

```
export TYPE=sms
export USERNAME=用户名
export PASSWORD=密码
export DEVICE_SEED=随便数字,保持相同即可
npm run appId
```