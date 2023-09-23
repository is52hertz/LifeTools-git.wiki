## 准备工作  
### 安装编译环境  
> [OneTeach所需编译环境](https://github.com/is52hertz/onetech#readme)

在 `Ubuntu` 上，我们需要这些软件包：  
* node.js
* npm
* g++
* make
* git
* [ImageMagick](https://www.imagemagick.org/script/index.php)
* [Canvas 依赖项](https://github.com/Automattic/node-canvas/blob/v1.x/Readme.md#installation)

```shell
sudo apt-get update
sudo apt-get install git
sudo apt install build-essential
sudo apt install gdb
sudo apt install cmake
sudo apt-get install nodejs
sudo apt-get install npm
sudo apt-get install -y imagemagick
sudo apt-get install -y libcairo2 libcairo2-dev libcairomm-1.0-dev libjpeg-turbo8-dev libpango1.0-dev libpangomm-1.4-dev libgif-dev
```
> `sudo` 获取root权限  
> `apt-get` 自动从网上的软件仓库中搜索、安装、升级、卸载软件或操作系统  
>> `apt-get install` 安装软件包  
>> `apt-get updata` 更新软件源

### 获取OneTeach文件
新建一个空文件夹，在文件夹内打开终端，执行以下命令以获取OneLife文件(OneLifeData7会在后面下载，现在不是必须的)：
```shell
git clone https://github.com/is52hertz/onetech.git  
```
> _这将获取`oneteach`_  
> `git` 得到
>> `git clone` 克隆从远程仓库。

## 开始编译
