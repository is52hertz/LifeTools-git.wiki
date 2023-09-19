## 额外软件库 - freetype
> [官方下载源](https://download.savannah.gnu.org/releases/freetype/)
```shell
wget https://download.savannah.gnu.org/releases/freetype/freetype-2.13.2.tar.gz
tar xjf freetype-2.13.2.tar.gz
chmod +x configure
./configure
make
sudo make install
```

## 如何执行translator.py
准备：
```shell
sudo apt-get pipx
pipx install requests
```
在OneLife目录下：
```shell
./translator.py
```