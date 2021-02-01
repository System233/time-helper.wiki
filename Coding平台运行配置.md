Coding平台类似Github，有自动构建服务，且白嫖不需要实名，可以作为Github Action失效后的备用方案。

# 配置方法

## 1.注册Coding账号

网址：https://coding.net/  
进入coding官网注册账号，并进入团队面板。

## 2.导入代码

Coding平台的项目跟代码仓库是两回事，你可以先新建一个项目然后再导入本仓库。  
在`代码仓库`=>`新建代码仓库`=>`导入外部仓库`页面中，粘贴本仓库地址：`https://github.com/System233/time-helper.git`，点击`确定`完成导入。

## 3.添加构建任务

点击左侧`持续集成`=>`构建计划`=>`创建构建计划`=>最下面`自定义构建过程`，构建名称随便取，代码仓库选刚刚导入的仓库，默认应该也叫`time-helper`，配置来源选`使用静态配置的 Jenkinsfile`。  
点击确定创建构建任务。

## 4.设置构建流程

打开刚刚新建的构建任务，切换到`流程配置`=>`文本编辑器`，设置构建流程的代码为

```jenkinsfile
pipeline {
  agent {
    docker {
      reuseNode true
      registryUrl 'https://coding-public-docker.pkg.coding.net'
      image 'public/docker/nodejs:14'
    }

  }
  stages {
    stage('运行脚本') {
      steps {
        checkout([
          $class: 'GitSCM',
          branches: [[name: GIT_BUILD_REF]],
          userRemoteConfigs: [[
            url: GIT_REPO_URL,
            credentialsId: CREDENTIALS_ID
          ]]])
          sh 'npm install'
          sh 'npm run main'
        }
      }
    }
  }
```

粘贴进去后点击保存。

## 5.设置环境变量

跟之前在Github中设置Secrets一样，点击右上角`环境变量`按钮，添加程序运行参数。

一下是最小运行参数

|名称|值|
|-|-|
|TYPE|password|
|USERNAME|打卡手机号|
|PASSWORD|账号密码|
|APP_ID|获取的打卡项目ID，若获取的ID为空，尝试此ID：`pneumonia`|
|DEVICE_SEED|获取的设备ID运行参数|
|DEVICE_ID|当你知道设备ID时，可以忽略`DEVICE_SEED`参数，直接填这个|

更多设置参数以及部分参数获取方法请看Wiki右侧目录。

设置完成后，点击保存。

## 5.测试程序

切换到`触发规则`选项卡，点击下面`手动触发`里的立即触发按钮，运行此任务。

如果最后构建成功，则表示配置完成，可以打卡。
如果失败，则看看错误日志，如果是提示新设备登录，请查看右侧的`获取运行参数`章节。

## 6.完成配置

来到`触发规则`选项卡页面，把`代码源触发`下面的勾全部去掉，在`定时触发`设置中设置你想打卡的时间，设置完成后点击下面的`保存修改`按钮。

### 可选优化

切换到`变量与缓存`页面，把下面`建议缓存目录`里的`npm`勾上，然后保存。  
也许可以减少依赖安装时间，从而提高每次打卡的速度。
