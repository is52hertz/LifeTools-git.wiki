- TestMap
[Ubuntu]
我运行了 [`scripts/pullAndBuildTestSystem.sh`](https://github.com/jasonrohrer/OneLife/blob/63382887ccb5736c785f9bfbef11a766845c11db/scripts/pullAndBuildTestSystem.sh)
并且成功编译出 `OneLife` `OneLifeEditor` `OneLifeServer`
_没有额外报错_
重要的代码字段
```bash
echo 0 > settings/requireTicketServerCheck.ini
echo 1 > settings/forceEveLocation.ini
```
然后我将 `useTestMap.ini` 更改为 `1`
我再打开 `OneLifeEditor`
创建了一个测试的 `Scene`
在 `OneLife/server`目录下执行 `./runServerTestMap.sh`
服务器成功启动，并显示这些：
```
Loading testMap.txt
Reading map rand seed from file: 1608606333 523117534
```