## 安装

### 手动安装

安装之前，请保证已安装[levilamina(ll3)](https://github.com/LiteLDev/LeviLamina)，然后从[Release](https://github.com/LiteLDev/MoreDimensions/releases)下载对应版本的文件，其文件名应该是类似这样的`more-dimensions-windows-x64-vx.x.x.zip`，解压里面的`more-dimension`文件夹到BDS目录下`plugins`文件夹内，其文件视图应该是这样的
```
--plugins
----more-dimensions
------more-dimensions.dll
```
启动BDS是看到有more-dimensions 的版本信息就是说明成功加载

### lipUI或lip安装

在lipUI里面可以查找到本插件安装

对于使用的是lip的可以使用以下指令安装

`lip install github.com/LiteLDev/MoreDimensions`

## 注意

More dimensions还会在你的存档目录里生成一个`dimension_config.json`的文件，此文件是记录创建的维度信息，方便重启时读取到维度，请不要做任何修改，出现问题概不负责