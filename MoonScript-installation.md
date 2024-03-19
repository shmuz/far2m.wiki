far2m supports 2 scripting languages: **Lua 5.1** and **MoonScript**.<br>
MoonScript is optional but if it is needed it should be installed as described below.

On recent Linuxes it is usually sufficient to do:
```sh
sudo apt install luarocks
sudo luarocks install moonscript --lua-version 5.1
```
On older Linuxes it may not work due to old luarocks version. Then try the following shell script:
```sh
wget https://luarocks.org/releases/luarocks-3.9.2.tar.gz
tar zxpf luarocks-3.9.2.tar.gz
cd luarocks-3.9.2
./configure --lua-version=5.1 && make && sudo make install
sudo luarocks install moonscript --lua-version=5.1
```

Alternatively, you can use the [MoonScript to Lua](https://moonscript.org/compiler/) online converter.