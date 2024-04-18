## 依赖本插件开发新维度

依赖本插件开发新维度，我建议使用xmake来构建项目

### xmake

在你的项目里添加以下内容来导入本插件
```
add_requires("moredimension")
```
以上默认导入的是最新版本，如果你需要导入某一版本：
```
add_requires("moredimension x.x.x")
```
其中`x.x.x`为版本号，然后在你需要使用的文件导入
```
#include more_dimensions/api/dimension/CustomDimensionManager.h
```
即可

### 其他（比如cmake）

请在Code页面，绿色按钮下拉菜单`Download ZIP`下载本项目，然后放在你的cmake项目某个位置中，导入
```
#include src/more_dimensions/api/dimension/CustomDimensionManager.h // 根据你放的位置与cmake配置更改
```
头文件即可

### 使用

根据`src/test`内的示例文件查看调用即可
