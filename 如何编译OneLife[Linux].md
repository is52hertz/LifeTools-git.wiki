## 准备工作
### 安装编译环境
> [!NOTE]\
> [OHOL所需编译环境](http://onehouronelife.com/compileNotes.php?nocounter=1)  
 
<details>
<summary>在 <code>Ubuntu</code> 上，我们需要这些软件包</summary>

* git
* g++
* make
* imagemagick
* xclip
* libsdl1.2-dev
* libglu1-mesa-dev
* libgl1-mesa-dev
</details>

<details>
<summary>运行这些命令以安装编译环境</summary>

```bash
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
</details>

_上述某些附加包不是必须的，为了方便，我们可以都安装它们。_  
**官网提供的版本**
```shell
sudo apt-get install git g++ imagemagick xclip libsdl1.2-dev libglu1-mesa-dev libgl1-mesa-dev
```
> [!NOTE]\
> `sudo` 获取root权限  
> `apt-get` 自动从网上的软件仓库中搜索、安装、升级、卸载软件或操作系统  
>> `apt-get install` 安装软件包  
>> `apt-get updata` 更新软件源  

### [选]获取 `OneLife` 编译文件
新建一个空文件夹，在文件夹内打开终端，执行以下命令以获取 `OneLife` 文件:  
```bash
git clone https://github.com/jasonrohrer/minorGems.git	
git clone https://github.com/jasonrohrer/OneLife.git
git clone https://github.com/jasonrohrer/OneLifeData7.git	
```
> [!NOTE]\
> _这将依次获取`minorGems`、`OneLife`、`OneLifeData7`_  
> `git` 得到
>> `git clone` 克隆从远程仓库。

## 编译 `OneLife`
### 脚本编译
我们可以用一个 `shell` 脚本方便地执行以下命令（当然你也可以直接在终端粘贴这些）：
1. 新建一个后缀为 `.sh` 的文件。
> [!NOTE]\
> 请将下文的 `ShellName.sh` 中的 `ShellName` 替换为你自己的所创建的文件名。
2. 粘贴以下命令至文件内。
<details>
<summary>命令 <code>ShellName.sh</code> </summary>

```bash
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
echo "Type ./runToBuild"
```
</details>

3. 将文件剪切至存放 `OneLife` 数据的文件夹内
正确的目录及文件名称
> [!NOTE]\
> _OneLife_  
> _minorGems_  
> _OneLifeData7_  
> _ShellName.sh_  

4. 给予可执行权限 `chmod` 。
```bash
chmod +x ShellName.sh
```

5. 执行文件`./`。
```bash
./ShellName.sh
```
_它将准备 `OneLife` 所有需要的链接和编译文件。_  

6. 在同级目录下执行编译。
```bash
chmod +x runToBuild
./runToBuild
```

7. 等待，直至编译完成。
> [!WARNING]\
> 如果报错，  
> 请检查：  
>> 1. 软件包是否都安装。
>> 2. `OneLife` 数据文件是否下载。
>> 3. 是否位于正确的目录。
>> 4. 是否是 `jasonrohrer/...` 的仓库文件。
### 开始游戏
```bash
./OneLife
```

## 编译 `OneServer`
### 脚本编译
> [!NOTE]\
> [官方编译脚本](https://github.com/jasonrohrer/OneLife/blob/master/server/installYourOwnServer/serverPullAndBuildLinux.sh)  
可以使用 `wget` 命令下载:
```bash
wget https://raw.githubusercontent.com/jasonrohrer/OneLife/master/server/installYourOwnServer/serverPullAndBuildLinux.sh
```
下载编译脚本后，放置于存放 `OneLife` 编译文件的**同级目录**。  
```bash
chmod +x serverPullAndBuildLinux.sh
./serverPullAndBuildLinux.sh
```
等待**编译完成**，执行:
```bash
./OneLifeSever
```

## 编译 `OneEditor`
### 脚本编译
1. 编译文件
```bash
cd OneLife/gameSource
./makeEditor.sh
cp EditOneLife ../..
cd ../..
```
2. 运行
```bash
./EditOneLife
```
## 编译所有
> [!NOTE]\
> 在执行了上方[安装编译环境](https://github.com/is52hertz/LifeTools-git/wiki/%E5%A6%82%E4%BD%95%E7%BC%96%E8%AF%91OneLife%5BLinux%5D/_edit#%E5%AE%89%E8%A3%85%E7%BC%96%E8%AF%91%E7%8E%AF%E5%A2%83)后。

> [!NOTE]\
> [官方编译脚本](https://github.com/jasonrohrer/OneLife/blob/master/scripts/pullAndBuildTestSystem.sh)

可以使用 `wget` 命令下载。  
```bash
wget https://raw.githubusercontent.com/jasonrohrer/OneLife/master/scripts/pullAndBuildTestSystem.sh
```
执行 `./`  。
```bash
chmod +x pullAndBuildTestSystem.sh
./pullAndBuildTestSystem.sh
```