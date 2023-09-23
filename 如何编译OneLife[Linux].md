## 准备工作
### 安装编译环境
> [OHOL所需编译环境](http://onehouronelife.com/compileNotes.php?nocounter=1)  

在 `Ubuntu` 上，我们需要这些软件包：  
* git
* g++
* make
* imagemagick
* xclip
* libsdl1.2-dev
* libglu1-mesa-dev
* libgl1-mesa-dev

你也可以运行以下命令：  
```shell
sudo apt-get update
sudo apt-get install git
sudo apt install build-essential
sudo apt install imagemagick
sudo apt-get install xclip
sudo apt-get install libsdl1.2-dev
sudo apt-get install libsdl-image1.2-dev
sudo apt-get install libsdl-mixer1.2-dev
sudo apt-get install libsdl-ttf2.0-dev
sudo apt-get install libsdl-gfx1.2-dev
sudo apt-get install libgl1-mesa-dev*
sudo apt-get install build-essential
sudo apt-get install libglu1-mesa-dev
sudo apt-get install libegl1-mesa-dev
sudo apt-get install libglut-dev
```
_上述某些附加包不是必须的，为了方便，我们可以都安装它们。_  
** 官网提供的残缺版本 **
```shell
sudo apt-get install git g++ imagemagick xclip libsdl1.2-dev libglu1-mesa-dev libgl1-mesa-dev
```
> `sudo` 获取root权限  
> `apt-get` 自动从网上的软件仓库中搜索、安装、升级、卸载软件或操作系统  
>> `apt-get install` 安装软件包  
>> `apt-get updata` 更新软件源  

### 获取OneLife文件
新建一个空文件夹，在文件夹内打开终端，执行以下命令以获取OneLife文件：
```shell
git clone https://github.com/jasonrohrer/minorGems.git	
git clone https://github.com/jasonrohrer/OneLife.git
git clone https://github.com/jasonrohrer/OneLifeData7.git	
```
> _这将依次获取`minorGems`、`OneLife`、`OneLifeData7`_  
> `git` 得到
>> `git clone` 克隆从远程仓库。

## 编译客户端
### 脚本编译
我们可以用一个`shell`脚本方便地执行以下命令（当然你也可以直接在终端粘贴这些）：
1. 新建一个后缀为`.sh`的文件。
2. 粘贴以下命令至文件内。
```shell
#!/bin/sh

cd minorGems
git fetch --tags
latestTaggedVersion=`git for-each-ref --sort=-creatordate --format '%(refname:short)' --count=1 refs/tags/OneLife_v* | sed -e 's/OneLife_v//'`
git checkout -q OneLife_v$latestTaggedVersion

cd OneLife
git fetch --tags
latestTaggedVersionA=`git for-each-ref --sort=-creatordate --format '%(refname:short)' --count=1 refs/tags/OneLife_v* | sed -e 's/OneLife_v//'`
git checkout -q OneLife_v$latestTaggedVersionA

cd OneLifeData7
git fetch --tags
# remove translated objects
git checkout .
latestTaggedVersionB=`git for-each-ref --sort=-creatordate --format '%(refname:short)' --count=1 refs/tags/OneLife_v* | sed -e 's/OneLife_v//'`
git checkout -q OneLife_v$latestTaggedVersionB

rm */cache.fcz

latestVersion=$latestTaggedVersionB

# if [ "$latestTaggedVersionA" -gt "$latestTaggedVersionB" ]
# then
# 	latestVersion=$latestTaggedVersionA
# fi

cd ..

if [ ! -h animations ]
then
	ln -s OneLifeData7/animations .	
fi


if [ ! -h categories ]
then
	ln -s OneLifeData7/categories .	
fi

if [ ! -h ground ]
then
	ln -s OneLifeData7/ground .	
fi

if [ ! -h music ]
then
	ln -s OneLifeData7/music .	
fi

if [ ! -h objects ]
then
	ln -s OneLifeData7/objects .	
fi

if [ ! -h sounds ]
then
	ln -s OneLifeData7/sounds .	
fi

if [ ! -h sprites ]
then
	ln -s OneLifeData7/sprites .	
fi


if [ ! -h transitions ]
then
	ln -s OneLifeData7/transitions .	
fi

if [ ! -h dataVersionNumber.txt ]
then
	ln -s OneLifeData7/dataVersionNumber.txt .	
fi

cp OneLife/build/source/runToBuild .

echo
echo
echo "Done building v$latestVersion"
```
3. 将文件剪切至存放`OneLife`数据的文件夹内
正确的目录及文件名称
> OneLife  
> minorGems  
> OneLifeData7  
> 文件名.sh  

4. 给予可执行权限（chmod）。
```shell
chmod +x 文件名.sh
```

5. 执行文件（./）。
```shell
./文件名.sh
```
_它将准备OneLife所有需要的链接和编译文件。_  

6. 在同级目录下执行编译。
```shell
chmod +x RunToBuild
./RunToBuild
```

7. 等待，直至编译完成。
> 如果报错，
> 请检查：
>> 1. 软件包是否都安装。
>> 2. `OneLife`数据文件是否下载
>> 3. 是否位于正确的目录。
>> 4. 是否是`jasonrohrer/...`的仓库文件
### 开始游戏
```shell
./OneLife.app
```

## 编译服务端
### 脚本编译
> [官方编译脚本](https://github.com/jasonrohrer/OneLife/blob/master/server/installYourOwnServer/serverPullAndBuildLinux.sh)  

下载编译脚本后，放置于存放OneLife数据的文件夹。  
```shell
chmod +x serverPullAndBuildLinux.sh
./serverPullAndBuildLinux.sh
```
等待编译完成，执行
```shell
./OneLifeSever
```

## 编译OHOLeditor
### 脚本编译
```shell
cd OneLife/gameSource
./makeEditor.sh
cp EditOneLife ../..
cd ../..
```