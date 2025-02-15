[English](#developing-new-dimensions-with-dependency-on-this-plugin) | [Chinese](#依赖本插件开发新维度)

## 依赖本插件开发新维度

依赖本插件开发新维度，我建议使用xmake来构建项目

### xmake

在你的项目里添加以下内容来导入本插件
```lua
add_requires("more-dimensions")
```
以上默认导入的是最新版本，如果你需要导入某一版本：
```lua
add_requires("more-dimensions x.x.x")
```
其中`x.x.x`为版本号，然后在你需要使用的文件导入
```cpp
#include "more_dimensions/api/dimension/CustomDimensionManager.h"
```
即可

### 其他（比如cmake）

请在Code页面，绿色按钮下拉菜单`Download ZIP`下载本项目，然后放在你的cmake项目某个位置中，导入
```cpp
#include "src/more_dimensions/api/dimension/CustomDimensionManager.h" // 根据你放的位置与cmake配置更改
```
头文件即可

### 使用

根据`src/test`内的示例文件查看调用即可

## Developing New Dimensions with Dependency on This Plugin

When developing new dimensions that depend on this plugin, I recommend using xmake for project construction.

### xmake

In your project, add the following content to import this plugin:
```lua
add_requires("more-dimensions")
```
By default, this imports the latest version. If you need to import a specific version:
```lua
add_requires("more-dimensions x.x.x")
```
Replace `x.x.x` with the desired version. Then, in the files where you need to use it, include:
```cpp
#include "more_dimensions/api/dimension/CustomDimensionManager.h"
```

### Other (e.g., CMake)

On the Code page, click the green button dropdown menu "Download ZIP" to download this project. Place it in a suitable location within your CMake project, and then include:
```cpp
#include "src/more_dimensions/api/dimension/CustomDimensionManager.h" // Adjust based on your location and CMake configuration
```
This includes the necessary header file.

### Usage

Refer to the example files in `src/test` to see how to call the plugin.