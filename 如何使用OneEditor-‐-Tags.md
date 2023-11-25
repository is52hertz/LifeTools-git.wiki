# `OneEditor` - 命名标签`Tags`
> [!NOTE]\
> **译自 [`OneLife`官方文档 - `EditorTextTags.txt`](https://github.com/jasonrohrer/OneLife/blob/master/documentation/EditorTextTags.txt) | 参考 [**`OneLife`** _`#lssues975`_](https://github.com/jasonrohrer/OneLife/issues/975) | 有改动**

在 **`Object`** 描述中会出现各种特殊用途的文本标记，如作为 **`Object`** 描述中 `#` 注释的一部分（在游戏中鼠标移动到 **`Object`** 上时，不会显示 `#` 后面的所有内容。在游戏中鼠标移动到 **`Object`** 上时不会显示）。

# `Tags`
## `+alcoholD`
饮用后会增加 _`D`_ 级酒精的醉酒程度。  
Consuming adds D alcohol to consumer's drunkenness.  

**`+alcohol`** _`Data`_  
**Example:** `+alcohol1`

## `+autoDefaultTrans`
当玩家路径穿过该对象时，会触发默认转换。  
比如自动开启的弹簧门。  
Default transition is triggered when player path will cross that object.  
For spring-loaded doors that auto-open.

## `+badgePosX,Y`
由领导者和追随者拥有/控制的对象的彩色徽章位置。  
Position of colored badge for an object owned/controlled by a leader and followers.  

**`+badgePos`** _`Xpos` , `Ypos`_  
**Example:** `+badgePos-101,-20`

## `+becomeUseD`
对于非使用对象，在转换后应在新目标中变成特定的使用计数。  
举例来说，这样就可以让同一个废料箱从不同的废料中产生不同数量的废金属。  
一个喷嘴是 +becomeUse2，而一个完整的活塞头是 +becomeUse6  
For non-use objects that should turn into a specific use count in the newTarget after a transition.  
This allows (for example), the same scrap box to result from scrapping different objects with differing amounts of resulting scrap metal.  
A nozzle is +becomeUse2, while a full piston head is +becomeUse6

**`+becomeUse`** _`Data`_  
**Example:** `+becomeUse2` | `+becomeUse6`  

## `+biomeBlockD`
防止在生物群落 _`D`_ 中制作此 `Object` 。  
Prevents object from being constructed in biome D.  

**`+biomeBlock`** _`D`_  
**Example:** `+biomeBlock4`

## `+biomeReqD`
此 `Object` 只能在生物群落 _`D`_ 中制作。  
Object can only be constructed in biome D.  

**`+biomeReq`** _`D`_  
**Example:** `+biomeReq1`

## `+biomeSetD`
将生物群落 _`D`_ 强制置于 `Object` 下方。  
用于将中立生物群系强行置于专家路石之下，使每个人都可以接触到它们。  
Forces biome D under object.  
Used to force a neutral biome under expert waystones to make them touchable by everyone.  

**`+biomeSet`** _`D`_  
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

**`+containOffsetBottom`** _`X/Y`_ _ _`Data(pos,number)`_  
**Example:** `+containOffsetBottomX_4` | `+containOffsetBottomY_-15`

## `+containOffsetX/Y_D`
+containOffsetX_70
+containOffsetY_-14
设置容器中包含的 `Object` 的 `X` 和 `Y` 偏移量，该容器在所包含的 `Object` 前面有一个或多个 `sprite` 。 
例如， `Object` 在篮子中的位置。  
Sets X and Y offset for objects that are contained in a container that has one or more sprites in front of the contained objects.  
For example, position of the object in a basket.

**`+containOffset`** _`X/Y`_ _ _`Data(pos,number)`_  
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

**`+cont`** _`V`_  
**Examples:**  `+contAnyTable` | `+contFoodDish` | `+contLabDish`

## `+cornerV`
带标签 V 的自动定向 `Object` 集的角形状。  
Corner shape for auto-orienting object set with label V.  

**`+corner`** _`V`_
**Examples:**  `+cornerA` | `+cornerAdobe`

## `+default`
将此 `Object` 设置为默认 `Object` ，如果从服务器收到未知 `Object`  `ID`，则显示该 `Object` 。
Sets this object as the default object, to be displayed if an unknown object ID is received from the server.

## `+drink`
修改可饮用物体的工具提示和食物栏状态信息文本。 (即将此标记为喝的，而不是吃的)  
（因此工具提示显示`"DRINK GLASS OF WINE"`而不是`"EAT GLASS OF WINE"`）。  
Modifies tool tips and food-bar status info text for drinkable edible objects.  
(So the tool tip says DRINK GLASS OF WINE and not EAT GLASS OF WINE).


**_next to `140`_**