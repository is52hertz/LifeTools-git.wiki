# `OneEditor` - 命名标签`Tags`
> [!NOTE]\
> **译自 [`OneLife`官方文档 - `EditorTextTags.txt`](https://github.com/jasonrohrer/OneLife/blob/master/documentation/EditorTextTags.txt) | 参考 [**`OneLife`** _`#Issues975`_](https://github.com/jasonrohrer/OneLife/issues/975) | 有改动**

在 **`Object`** 描述中会出现各种特殊用途的文本标记，如作为 **`Object`** 描述中 `#` 注释的一部分（在游戏中鼠标移动到 **`Object`** 上时，不会显示 `#` 后面的所有内容。在游戏中鼠标移动到 **`Object`** 上时不会显示）。

## 目录
[**`Tags`**](https://github.com/is52hertz/LifeTools-git/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8OneEditor-%E2%80%90-Tags/_edit#tags) \  
[使用频率表 - `Used List`](https://github.com/is52hertz/LifeTools-git/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8OneEditor-%E2%80%90-Tags/_edit#%E4%BD%BF%E7%94%A8%E9%A2%91%E7%8E%87%E8%A1%A8---used-list) \  
[字符顺序表 - `Alphabetized List`](https://github.com/is52hertz/LifeTools-git/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8OneEditor-%E2%80%90-Tags/_edit#%E5%AD%97%E7%AC%A6%E9%A1%BA%E5%BA%8F%E8%A1%A8---alphabetized-list) \  


# `Tags`
## `+alcoholD`
饮用后会增加 _`D`_ 级酒精的醉酒程度。  
Consuming adds D alcohol to consumer's drunkenness.  

**`+alcohol`** _`Digits`_  
**Example:** `+alcohol1`

## `+autoDefaultTrans`
当玩家路径穿过该 `Object` 时，会触发默认转换。  
比如自动开启的弹簧门。  
Default transition is triggered when player path will cross that object.  
For spring-loaded doors that auto-open.

## `+badgePosX,Y`
由领导者和追随者拥有/控制的 `Object` 的彩色徽章位置。  
Position of colored badge for an object owned/controlled by a leader and followers.  

**`+badgePos`** _`Xpos` , `Ypos`_  
**Example:** `+badgePos-101,-20`

## `+becomeUseD`
对于非使用 `Object` ，在转换后应在新目标中变成特定的使用计数。  
举例来说，这样就可以让同一个废料箱从不同的废料中产生不同数量的废金属。  
一个喷嘴是 `+becomeUse2` ，而一个完整的活塞头是 `+becomeUse6`  
For non-use objects that should turn into a specific use count in the newTarget after a transition.  
This allows (for example), the same scrap box to result from scrapping different objects with differing amounts of resulting scrap metal.  
A nozzle is +becomeUse2, while a full piston head is +becomeUse6

**`+becomeUse`** _`Digits`_  
**Example:** `+becomeUse2` | `+becomeUse6`  

## `+biomeBlockD`
防止在生物群落 `D` 中制作此 `Object` 。  
Prevents object from being constructed in biome D.  

**`+biomeBlock`** _`Digits`_  
**Example:** `+biomeBlock4`

## `+biomeReqD`
此 `Object` 只能在生物群落 `D` 中制作。  
Object can only be constructed in biome D.  

**`+biomeReq`** _`Digits`_  
**Example:** `+biomeReq1`

## `+biomeSetD`
将生物群落 `D` 强制置于 `Object` 下方。  
用于将中立生物群系强行置于专家路石之下，使每个人都可以接触到它们。  
Forces biome D under object.  
Used to force a neutral biome under expert waystones to make them touchable by everyone.  

**`+biomeSet`** _`Digits`_  
**Example:** `+biomeSet3`

## `+blocksMoving`
防止移动物体穿过非阻挡 `Object` 。  
例如，自动开门可以让玩家通过，但仍然会阻挡动物。  
Prevent moving objects from moving through non-blocking objects.  
For example, auto-open doors let players pass through, but they still block animals.

## `+blocksNonFollower`
防止非跟随者穿过其他非阻挡 `Object` 。  
例如，自动开启的大门，只允许追随者通过。  
Prevents non-followers from passing through an otherwise non-blocking object.  
For example, an auto-opening gate that only allows followers to pass.

## `+causeAutoOrient`
触发附近自动定向 `Object` 的自动定向（其中该 `Object` 没有定义多个方向）。  
例如，壁架只能是水平墙壁，但会影响附近的其他自动定向墙壁。  
Triggers auto-orientation of nearby auto-orienting objects (where this object doesn't have multiple orientations defined).  
For example, wall shelves that can only be horizontal walls, but affect other nearby auto-orienting walls.

## `+causeAutoOrientH`
仅在**东**与**西** (横向) 的 " 邻 `Object` " 上触发自动定向。  
Triggers auto-orientation only on the east and west neighbor.

## `+causeAutoOrientV`
仅在**南**与**北** " 邻 `Object` " 上触发自动定向。  
Triggers auto-orientation only on the north and south neighbor.

## `+containOffsetBottomX/Y_D`
为容器中包含的 `Object` 设置 `X` 和 `Y` 偏移量，该容器在所包含的 `Object` 前面没有 `sprite` (因此它们的包含位置由其最低 `sprite` 定义，就像它们位于容器顶部一样) 。  
例如， `Object` 在桌子上的位置。  
Sets X and Y offset for objects that are contained in a container that has no sprite in front of the contained objects (so their contained position is defined by their lowest sprite, like they're sitting on top of the container).  
For example, position of the object on a table.

**`+containOffsetBottom`** _`X/Y`_ _ _`Digits(pos,number)`_  
**Example:** `+containOffsetBottomX_4` | `+containOffsetBottomY_-15`

## `+containOffsetX/Y_D`
+containOffsetX_70
+containOffsetY_-14
设置容器中包含的 `Object` 的 `X` 和 `Y` 偏移量，该容器在所包含的 `Object` 前面有一个或多个 `sprite` 。  
例如， `Object` 在篮子中的位置。  
Sets X and Y offset for objects that are contained in a container that has one or more sprites in front of the contained objects.  
For example, position of the object in a basket.

**`+containOffset`** _`X/Y`_ _ _`Digits(pos,number)`_  
**Example:** `+containOffsetX_70` | `+containOffsetY_-14`

## `+contV`
对于容器，定义一类带有标签 `V` 的容器。  
对于可放入容器的 `Object` ，对其进行标记，以便它们只能放入具有匹配标签 `V` 的容器中。  
这允许我们将某些 `Object` 限制在某些类型的容器中。  
例如，您只能将一杯酒放在餐桌上。  
你不能把它塞进背包里。  
For containers, define a class of containers with label V.  
For containable objects, mark them so that they an only go in containers with a matching label V.  
This allows us to limit certain objects to certain kinds of containers.  
For example, you can only set a glass of wine down on a food table.  
You can't stuff it in a backpack.

**`+cont`** _`Value`_  
**Examples:**  `+contAnyTable` | `+contFoodDish` | `+contLabDish`

## `+cornerV`
带标签 V 的自动定向 `Object` 集的角形状。  
Corner shape for auto-orienting object set with label V.  

**`+corner`** _`Value`_  
**Examples:**  `+cornerA` | `+cornerAdobe`

## `+default`
将此 `Object` 设置为默认 `Object` ，如果从服务器收到未知 `Object`  `ID`，则显示该 `Object` 。  
Sets this object as the default object, to be displayed if an unknown object ID is received from the server.

## `+drink`
修改可饮用物体的工具提示和食物栏状态信息文本。 (即将此标记为喝的，而不是吃的)  
（因此工具提示显示`"DRINK GLASS OF WINE"`而不是`"EAT GLASS OF WINE"`）。  
Modifies tool tips and food-bar status info text for drinkable edible objects.  
(So the tool tip says DRINK GLASS OF WINE and not EAT GLASS OF WINE).

## `+emotEat_D_T`
吃完 `Object` 后，显示索引号为 `D` 的表情 `T` 秒。  
Show emote with index number D for T seconds after eating an object.

**`+emotEat`** _ _`Digits`_ _ _`Time`_  
**Example:**  `+emotEat_29_10`  



## `+expertFind`
触摸这个 `Object` 会给玩家一个指向该物体生物群落专家的箭头。  
Touching this object gives the player an arrow to the expert for this object's biome.



## `+famUseR`
使用此 `Object` ，如果不存在某个家庭的家园，则会在该 `Object` 周围创建一个半径为 `R` 的家园。  
Using this object, if no homeland for a family exists, creates a homeland of radius R around the object.  

**`+famUse`** _`Radius`_  
**Example:**  `+famUse100`



## `+fly`
该物体是一个飞行 `Object` ，如果它在直路上行驶足够远，则可以起飞并降落在起飞方向上标记为 `+land` 的最近 `Object` 上。  
This object is a flying object that can take off if it travels far enough on a straight road and land at the closest object in the take-off direction tagged with `+land`



## `+followerOwned`
该 `Object` 由所有者当前的所有追随者共同拥有。  
This object is co-owned by all of the owner's current followers.



## `+frontWall`
该墙壁 `Object` 绘制在其水平行中所有其他 `Object` 的前面。  
通常，类似墙的 `Object` 是按从左到右的顺序绘制的。  
此标签适用于那些在默认重叠下看起来很糟糕的向右突出的 `Object` 。  
This wall object is drawn in front of all other objects in its horizontal row.  
Normally, wall-like objects are drawn in order left to right.  
This tag is for objects that stick out to the right in a way that looks bad with the default overlap.



## `+giveClue`
拿着这个 `Object` 可以在无头狩猎比赛中提供线索。  
Holding this object gives a clue in the Headless Hunt contest.



## `+hellArrow`
该 `Object` 的纪念碑呼叫箭头指向 `HELL` 而不是 `BELL` 。  
This object's monumentCall arrow points to HELL instead of BELL.



## `+hideBody`
对于隐藏整个身体的表情 `Object` 。  
For an emote object that hides the entire body.



## `+hideHead`
对于隐藏头部的表情 `Object` 。  
For an emote object that hides the head.



## `+hideRider`
用于完全隐藏骑手的可骑乘 `Object` 。  
For a rideable object that hides the rider completely.



## `+horizontalV`
带标签 `V` 的自动定向 `Object` 集的水平形状。  
Horizontal shape for auto-orienting object set with label V

**`+horizontal`** _`Value`_  
**Examples:**  `+horizontalA` | `+horizontalAdobe`



## `+hungryWorkD`
该 `Object` 使用时会消耗饥饿值 `D` 。  
This `Object` consumes the hunger value `D` when used.

**`+hungryWork`** _`Digits`_  
**Examples:**  `+hungryWork10`

[From Issues#975](https://github.com/jasonrohrer/OneLife/issues/975)
```
And in fact, some of these properties are NOT processed during loading in objectBank.cpp.

+hungryWork, as an example, is checked directly in the server code, by looking for that text in the object's description, and the value of the food consumed is scanned and processed directly in the server code.
```


## `+land`
该 `Object` 是带有 `+fly` 标记的 `Object` 的着陆位置。  
This object is a landing location for objects tagged with +fly.



## `+leaderInherit`
该 `Object` 由已故玩家的领导继承人而不是已故玩家的孩子继承。  
This object is inherited by a deceased player's leadership heir instead of the deceased player's children.



## `+map`
该写入 `Object` 存储其创建位置。 每当读取写入的 `Object` 时，它们也会读取该位置并收到指向该位置的箭头。  
This written object stores its creation location.  Whenever the written object is read, they will also read the location and receive an arrow pointing to the location.



## `+nearPop_%_D`
仅当至少 `XX%` 的活着玩家位于距离创建位置 `D` 格以内时，才能创建此 `Object` 。  
This object can only be created if at least 50% of living players are within 10,000 tiles from the creation location.

**`+nearPop`** _`%Percent`_ _ _`Digits`_  
**Examples:**  _`none`_



## `+negativePhotoFixed`
该 `Object` 包含可见的负面照片信息。  
This object contains viewable negative photo information.



## `+negativePhotoUnfixed`
该 `Object` 包含未固定形式的负面照片信息。  
This object contains negative photo information in unfixed form.



## `+neverDrop`
物体被卡在手中并且永远不会掉落，即使在进入恶劣的生物群系时也是如此。  
Object is stuck in hand and never droppable, not even when entering a bad biome.



## `+noBackAccess`
站在北侧的玩家无法操纵的物体。  
例如，壁架只能从墙壁的前侧操作。  
Objects that can't be manipulated by a player standing on the north side.
For example, a wall shelf can only be manipulated from the front side of the wall.



## `+noCover`
适用于未完全覆盖底层生物群系的地板。  
因此，我们不能跳过在该位置绘制底层生物群落的过程。  
例如，弯曲的道路。  
For floors that don't completely cover the underlying biome.  
Thus, we cannot skip drawing the underling biome in that spot.  
For example, curved roads.



## `+noHighlight`
当玩家将鼠标悬停在该 `Object` 上时，不要突出显示该 `Object` 。  
Don't highlight this object when player mouses over it.



## `+normalOnly`
教程玩家和 Donkeytown 玩家无法构造此 `Object` 。  
Tutorial players and Donkeytown players cannot construct this object.



## `+noWait`
某些物体从技术上讲是武器，因为它们用于玩家并可能造成伤口，但它们在被处决之前没有等待期。  
例如雪球和纹身针。  
Certain objects are technically weapons, in that they are used on players and may inflict a wound, but they don't have a waiting period before being executed.
For example, snowballs and tattoo needles.



## `+offScreenSound_V`
当该 `Object` 的创建声音发生在屏幕外时，在屏幕边缘创建一个带有标签 `V` 的屏幕外声音图标。  
When this object's creation sound happens off-screen, create an off-screen sound icon at the edge of the screen with label V.

**`+offScreenSound`** _ _`Value`_  
**Example:**  `+offScreenSound_H`   以获取带有 `H` 图标的饥饿音。 | for the hunger sound with the "H" icon.



## `+owned`
对于创建时拥有的 `Object` ，只能由所有者操作，并且可以与其他所有者共享。  
For objects that are owned upon creation, can only be manipulated by owners, and can be shared with other owners.


## `+photo`
该 `Object` 创建 `Object` 前面区域的照片，并将其以正片和负片形式发布到照片服务器，将生成的照片 `ID` 附加到其写入数据中的 `Object` 。  
This object creates a photo of the area in front of the object and posts it to the photo server in both positive and negative form, attaching the resulting photo ID to the object in its &written data.



## `+positivePhotoFixed`
该 `Object` 包含可见的正面照片信息。  
This object contains viewable positive photo information.



## `+positivePhotoUnfixed`
该物体包含未固定形式的正面照片信息。  
This object contains positive photo information in unfixed form.



## `+primaryHomeland`
当通过 `tapoutTrigger`(?点击触发器) 创建时，该 `Object` 仅限于家庭的主要家园。  
This object, when created through a tapoutTrigger, is limited to a family's primary homeland.



## `+roadD`
该道路是道路类别的一部分，由 `ID` 为 `D` 的父道路 `Object` 定义。  
This road is part of a class of roads, defined by parent road object with ID D.

**`+road`** _`Digits`_  
**Example:**  `+road4426`



## `+slotsInvis`
此容器中的 `Object` 不可见。  
Objects in this container are not visible.



## `+tapoutTrigger,XS,YS,XR,YR`
创建此 `Object` 时，它会在 `X` 方向上的每个 `XS` 平铺、`Y` 方向上的每个 `YS` 平铺执行一次敲击触发过渡，总 `X,Y` 半径为 `XR,YR`。  
即，该 `Object` 触发该 `Object` 附近的 `Object` 网格上的转换。  
敲击触发操作被定义为该 `Object` 作为参与者、以目标网格 `Object` 作为目标的转换。  
When this object is created, it executes a tapout-trigger transition every XS tiles in the X direction, every YS tiles in the Y direction, for a total X,Y radius of XR,YR.  
I.e., this object triggers a transition on a grid of objects near this object.  
A tapout-trigger operation is defined as a transition of this object as actor with the target grid object as the target. 

**`+tapoutTrigger`**,_`XS`_,_`YS`_,_`XR`_,_`YR`_  
**Examples:**  `+tapoutTrigger,1,1,1,1` | `+tapoutTrigger,40,40,160,0`



## `+tempOwned`
虽然 `+owned`  `Object` 只能由其所有者操作，但 `+tempOwned`  `Object` 仍然跟踪所有权，但非所有者可以推动它们进行转换。  
例如，尚未成为永久状态的摇摇欲坠的大门可能会被不同意大门位置的非所有者摧毁。  
While +owned objects can only be manipulated by their owners, +tempOwned objects still track ownership, but they can be pushed through transitions by non-owners.  
For example, a shaky gate that hasn't become permanent yet can be destroyed by a non-owner who doesn't approve of the gate's location.  



## `+tool`
该 `Object` 是一个可以学习的工具（不再使用，是旧技能系统的一部分，您可以选择一生中学习的工具子集）。  
This object is a tool that can be learned (no longer used, part of the old skill system where you could chose a subset of tools to learn in a lifetime).



## `+toolV`
该 `Object` 是一个工具，可以作为带有标签 V 的一组工具的一部分进行学习（不再使用，是旧技能系统的一部分，您可以在其中选择一生中学习的工具子集）。  
This object is a tool that can be learned as part of a group of tools with label V (no longer used, part of the old skill system where you could chose a subset of tools to learn in a lifetime).

**`+tool`** _`Value`_  
**Examples:**  `+toolBow_Drill` | `+toolChopping` | `+toolHoe`



## `+useOnContained`
该容器允许在所包含的 `Object` 上发生转换。  
例如，您可以将酒倒入桌子上的空玻璃杯中。  
This container allows transitions to occur on contained objects.  
For example, you can pour wine into an empty glass that is sitting on a table.



## `+varNumeral`
这是一个变量 `Object` （参见下面的 `$D`），它通过有选择地显示其一些 `Numeral#D`  `Sprite` 来直观地显示其变量编号。  
这些数字 `Sprite` 按列排列（1 的列、10 的列等）  
This is a variable object (see $D below) that displays its variable number visually by selectively displaying some of its Numeral#D sprites.  
These digit sprites are arranged in columns (1's column, 10's column, etc.)



## `+varSerialNumberD`
当创建该 `Object` 的实例时，该变量 `Object` 在服务器范围内进行计数，为每个实例提供一个递增的变量值。  
`D` 是该序列的 `ID`，因此服务器可以跟踪不同类别 `Object` 的多个单独序列。  
This variable object counts up, server-wide, as instances of the object are created, giving each one an incremented variable value.  
D is the ID of this sequence, so the server can track multiple separate sequences for different classes of objects.

**`+varSerialNumber`** _`Digits`_  
**Example:**  `+varSerialNumber1`



## `+verticalV`
带标签 `V` 的自动定向 `Object` 集的垂直形状。  
Vertical shape for auto-orienting object set with label V

**`+vertical`** _`Value`_  
**Examples:**  `+verticalA` | `+verticalAdobe`



## `+wall`
通常， `Object` 是根据其 `Hug Floor` 复选框（`floorHugging` 属性）在墙壁图层中绘制的。  
可以使用 `+wall` 标签将不紧贴地板的 `Object` 强制放入墙壁绘图层中。  
Usually, objects are drawn in the wall layer based on their Hug Floor checkbox (floorHugging property).  
Non floor-hugging objects can be forced into the wall drawing layer with the +wall tag.



## `+yumD`
该 `Object` 与 `id` `D` 的父 `Object` 位于同一 `yum` 类中。  
例如，吃一个浆果和一碗浆果属于同一 `yum` 类别。  
This object is in the same yum class as parent object with id D.  
For example, eating a single berry and a bowl of berries is in the same yum class.

**`+yum`** _`Digits`_  
**Examples:**  `+yum1175` | `+yum1463`



___


这些是一些与 **`+`** 标签格式不匹配的奇怪的 `Tags` ：  



## `$D`
这是一个具有 `D` 个可能版本的可变编号 `Object` 。  
This is a variable-numbered object with D possible versions.

**`$`** _`Digits`_  
**Examples:**  `$10`



## `fromDeath`
这些物体会预先加载它们的 `Sprite` ，以避免有人死亡时部分 `Sprite` 弹出。  
其他 `Object` 的 `Sprite` 只有在出现在我们的地图部分或者距离当前 `Object` 有一个过渡时才会被加载。  
但死亡 `Object` 很特殊，因为它们不是转换的结果，因此它们不会通过正常机制预加载。  
These objects get their sprites pre-loaded to avoid partial-sprite pop-in when someone dies.  
Sprites for other object only get loaded if they are present on our section of the map or they are one transition away from what is present.  
But death objects are special in that they aren't the result of transitions, so they don't get pre-loaded through the normal mechanism.



## `monumentStep`
建造纪念碑的途中。  
Part way to a monument.



## `monumentDone`
纪念碑竣工。  
The completion of a monument.



## `monumentCall`
`Object` 创建声音在整个服务器范围内广播，玩家将获得指向纪念碑位置的 `BELL` 箭头。  
Object's creation sound is broadcast server-wide, and players get a BELL arrow to the monument's location.



## `The Apocalypse`
如果一个 `Object` 的描述直接匹配这些单词（区分大小写），那么它在创建时会触发服务器范围的灾难。  
If an object's description directly matches these words (case sensitive) then it triggers a server-wide apocalypse when it is created.



**_&written, etc_**

# 使用频率表 - `Used List`
```
      1 +alcohol1
      1 +badgePos50,39
      1 +becomeUse12
      1 +becomeUse13
      1 +becomeUse16
      1 +becomeUse3
      1 +becomeUse5
      1 +becomeUse6
      1 +biomeBlock4
      1 +biomeReq5
      1 +containOffsetBottomX_4
      1 +containOffsetBottomY_-25
      1 +containOffsetX_40
      1 +containOffsetX_70
      1 +cornerA
      1 +cornerAdobe
      1 +cornerB
      1 +cornerC
      1 +cornerD
      1 +cornerDoorOpenWood
      1 +cornerDoorPine
      1 +cornerDoorSnow
      1 +cornerDoorWood
      1 +cornerE
      1 +cornerFence
      1 +cornerG
      1 +cornerH
      1 +cornerJ
      1 +cornerK
      1 +cornerL
      1 +cornerM
      1 +cornerN
      1 +cornerO
      1 +cornerOpenDoorPine
      1 +cornerOpenSpringyDoor
      1 +cornerPartAdobe
      1 +cornerPine
      1 +cornerSnow
      1 +cornerSpringyDoor
      1 +cornerStone
      1 +default
      1 +emotEat_29_10
      1 +emotEat_6_10
      1 +fly
      1 +giveClue
      1 +hellArrow
      1 +hideBody
      1 +hideHead
      1 +horizontalA
      1 +horizontalAdobe
      1 +horizontalB
      1 +horizontalC
      1 +horizontalD
      1 +horizontalDoorOpenWood
      1 +horizontalDoorPine
      1 +horizontalDoorSnow
      1 +horizontalDoorWood
      1 +horizontalE
      1 +horizontalFence
      1 +horizontalG
      1 +horizontalH
      1 +horizontalJ
      1 +horizontalK
      1 +horizontalL
      1 +horizontalM
      1 +horizontalN
      1 +horizontalO
      1 +horizontalOpenDoorPine
      1 +horizontalOpenSpringyDoor
      1 +horizontalPartAdobe
      1 +horizontalPine
      1 +horizontalSnow
      1 +horizontalSpringyDoor
      1 +horizontalStone
      1 +land
      1 +nearPop_50_10000
      1 +offScreenSound_H
      1 +photo
      1 +positivePhotoUnfixed
      1 +primaryHomeland
      1 +tapoutTrigger,1,1,1,2
      1 +tapoutTrigger,1,1,2,0
      1 +tapoutTrigger,40,40,160,0
      1 +toolThe_Loom
      1 +verticalA
      1 +verticalAdobe
      1 +verticalB
      1 +verticalC
      1 +verticalD
      1 +verticalDoorOpenWood
      1 +verticalDoorPine
      1 +verticalDoorSnow
      1 +verticalDoorWood
      1 +verticalE
      1 +verticalFence
      1 +verticalG
      1 +verticalH
      1 +verticalJ
      1 +verticalK
      1 +verticalL
      1 +verticalM
      1 +verticalN
      1 +verticalO
      1 +verticalOpenDoorPine
      1 +verticalOpenSpringyDoor
      1 +verticalPartAdobe
      1 +verticalPine
      1 +verticalSnow
      1 +verticalSpringyDoor
      1 +verticalStone
      1 +yum1121
      1 +yum1175
      1 +yum2855
      1 +yum31
      1 +yum4233
      1 +yum4258
      1 +yum4259
      2 +badgePos-101,-20
      2 +biomeReq1
      2 +blocksNonFollower
      2 +containOffsetBottomY_-36
      2 +hideRider
      2 +negativePhotoUnfixed
      2 +owned
      2 +positivePhotoFixed
      2 +tapoutTrigger,1,1,2,1
      2 +tempOwned
      2 +toolArchery
      2 +toolBow_Drill
      2 +toolChopping
      2 +toolHoe
      2 +toolSewing
      2 +toolSterile_Handling
      2 +toolThe_Airplane
      2 +toolThe_Newcomen_Hammer
      2 +toolThe_Newcomen_Lathe
      2 +toolThe_Newcomen_Roller
      2 +useOnContained
      2 +yum1463
      2 +yum1481
      2 +yum2198
      2 +yum2836
      3 +becomeUse2
      3 +biomeSet3
      3 +containOffsetBottomY_1
      3 +expertFind
      3 +followerOwned
      3 +leaderInherit
      3 +tapoutTrigger,40,40,160,160
      3 +toolMallet
      4 +biomeReq4
      4 +biomeReq6
      4 +negativePhotoFixed
      4 +toolMachined_Holes
      5 +neverDrop
      5 +normalOnly
      5 +tapoutTrigger,1,1,1,1
      6 +containOffsetBottomY_-20
      6 +containOffsetY_-14
      6 +varSerialNumber1
      7 +blocksMoving
      8 +frontWall
      8 +noCover
      8 +slotsInvis
      9 +autoDefaultTrans
      9 +noWait
     12 +drink
     12 +famUse100
     12 +noHighlight
     13 +containOffsetBottomY_-10
     13 +hungryWork10
     14 +containOffsetBottomY_-15
     15 +map
     16 +contAnyTable
     18 +wall
     20 +road4426
     21 +causeAutoOrientV
     24 +tool
     26 +noBackAccess
     37 +causeAutoOrientH
     42 +varNumeral
     88 +causeAutoOrient
     95 +contLabDish
    136 +contFoodDish
```

# 字符顺序表 - `Alphabetized List`
```
+alcohol1
+autoDefaultTrans
+badgePos-101,-20
+badgePos50,39
+becomeUse12
+becomeUse13
+becomeUse16
+becomeUse2
+becomeUse3
+becomeUse5
+becomeUse6
+biomeBlock4
+biomeReq1
+biomeReq4
+biomeReq5
+biomeReq6
+biomeSet3
+blocksMoving
+blocksNonFollower
+causeAutoOrient
+causeAutoOrientH
+causeAutoOrientV
+containOffsetBottomX_4
+containOffsetBottomY_1
+containOffsetBottomY_-10
+containOffsetBottomY_-15
+containOffsetBottomY_-20
+containOffsetBottomY_-25
+containOffsetBottomY_-36
+containOffsetX_40
+containOffsetX_70
+containOffsetY_-14
+contAnyTable
+contFoodDish
+contLabDish
+cornerA
+cornerAdobe
+cornerB
+cornerC
+cornerD
+cornerDoorOpenWood
+cornerDoorPine
+cornerDoorSnow
+cornerDoorWood
+cornerE
+cornerFence
+cornerG
+cornerH
+cornerJ
+cornerK
+cornerL
+cornerM
+cornerN
+cornerO
+cornerOpenDoorPine
+cornerOpenSpringyDoor
+cornerPartAdobe
+cornerPine
+cornerSnow
+cornerSpringyDoor
+cornerStone
+default
+drink
+emotEat_29_10
+emotEat_6_10
+expertFind
+famUse100
+fly
+followerOwned
+frontWall
+giveClue
+hellArrow
+hideBody
+hideHead
+hideRider
+horizontalA
+horizontalAdobe
+horizontalB
+horizontalC
+horizontalD
+horizontalDoorOpenWood
+horizontalDoorPine
+horizontalDoorSnow
+horizontalDoorWood
+horizontalE
+horizontalFence
+horizontalG
+horizontalH
+horizontalJ
+horizontalK
+horizontalL
+horizontalM
+horizontalN
+horizontalO
+horizontalOpenDoorPine
+horizontalOpenSpringyDoor
+horizontalPartAdobe
+horizontalPine
+horizontalSnow
+horizontalSpringyDoor
+horizontalStone
+hungryWork10
+land
+leaderInherit
+map
+nearPop_50_10000
+negativePhotoFixed
+negativePhotoUnfixed
+neverDrop
+noBackAccess
+noCover
+noHighlight
+normalOnly
+noWait
+offScreenSound_H
+owned
+photo
+positivePhotoFixed
+positivePhotoUnfixed
+primaryHomeland
+road4426
+slotsInvis
+tapoutTrigger,1,1,1,1
+tapoutTrigger,1,1,1,2
+tapoutTrigger,1,1,2,0
+tapoutTrigger,1,1,2,1
+tapoutTrigger,40,40,160,0
+tapoutTrigger,40,40,160,160
+tempOwned
+tool
+toolArchery
+toolBow_Drill
+toolChopping
+toolHoe
+toolMachined_Holes
+toolMallet
+toolSewing
+toolSterile_Handling
+toolThe_Airplane
+toolThe_Loom
+toolThe_Newcomen_Hammer
+toolThe_Newcomen_Lathe
+toolThe_Newcomen_Roller
+useOnContained
+varNumeral
+varSerialNumber1
+verticalA
+verticalAdobe
+verticalB
+verticalC
+verticalD
+verticalDoorOpenWood
+verticalDoorPine
+verticalDoorSnow
+verticalDoorWood
+verticalE
+verticalFence
+verticalG
+verticalH
+verticalJ
+verticalK
+verticalL
+verticalM
+verticalN
+verticalO
+verticalOpenDoorPine
+verticalOpenSpringyDoor
+verticalPartAdobe
+verticalPine
+verticalSnow
+verticalSpringyDoor
+verticalStone
+wall
+yum1121
+yum1175
+yum1463
+yum1481
+yum2198
+yum2836
+yum2855
+yum31
+yum4233
+yum4258
+yum4259
```