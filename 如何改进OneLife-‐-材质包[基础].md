# G包/材质包 _（OHOLwiki新定义词汇）_
## 概要
> 定义：材质包（OHOLwiki），`OneHourOneLife`用于显示游戏内的，格式为`.tga`，原格式为`.png`的文件。  

它是很容易修改的，你只需要使用`Adobe PhotoShop`或其它图片编辑软件就可以轻松修改，并在游戏重启后立马显示。

## 文件位置
它们通常处于OneHourOneLife的主目录下：
> `graphics/` 主材质  
> `ground/` 地块图片  
> `groundTileCache/` 地块图片  
> `sprites/` 图元  

## graphics - 主材质
它包含了`OneHourOneLife`与`OneEditor`**显示界面**、**状态栏**、**教程提示**的图片。  
<img src="https://i.postimg.cc/RZHDQw5n/instructions.png" alt="快捷键提示图片-instructions.tga" width="200" height="200">
## ground 与 groundTileCache - 地块图片
它用于显示**游戏内地块**图片。  
<img src="https://github.com/is52hertz/LifeTools-git/assets/144510573/4edd2219-fe53-497d-96c0-17eae36b3178" alt="地块显示图片-ground-0.tga" width="200" height="200">

## sprites - 图元
<img src="https://github.com/is52hertz/LifeTools-git/assets/144510573/02cac6e5-8ddb-4b92-b944-fcab523a2bee" alt="醋栗树-143.tga" width="100" height="100">

### 什么是图元？
图元是组成物品图片的零件。  
一个图元由**一个图片**与**一个线层**组成。
> 图片和线层的区别：图片是彩色的，线层是纯黑的，且白色部分会被羽化透明；线层图层高于图片图层。  

一个物品由**多个图元**组成。  
### 如何修改？
像上两个一样修改，但是图元不等于物品图片，而物品图片是由**一个或多个**图元组成。  
所以修改一个图元会使所有关联词此图元的物品图片更改。  
### 物品图片？
物品图片包括游戏内**物品**、**人物**、**物体**的图片，由**一个或多个**图元组成，其关联图元和位置在文件中记录。  