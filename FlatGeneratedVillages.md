[English](#Generating-Villages-in-a-Superflat-Dimension) | [Chinese](#在超平坦生成村庄)

# 在超平坦生成村庄

本示例会一步步，从零开始写一个超平坦类型的维度里面，生成原版的村庄；以此来领略多维度的无限可能。

本教程涉及以下内容

* C++多态

所以本教程默认你懂得C++的多态设计

同时注意，构建本插件的依赖 [Levilamina](https://github.com/LiteLDev/LeviLamina) 

需要使用这个提交[aecd4b3](https://github.com/LiteLDev/LeviLamina/commit/aecd4b32cafa9b6b80e1344ecc79f9232db394b0)之后的版本

## 准备阶段

确保你有以下环境

* 安装了C++桌面开发的`msbuild(v143)`或者MS Studio
* 一个你熟悉的文件编辑器，本教程使用`vscode`
* `Git`（建议vscode里也安装对应插件）
* `xmake`（vscode需要安装对应插件，同名直接搜）
* `clangd`（vscode需要安装对应插件，同名直接搜）
* 一个已经安装了levilamina的BDS

本教程全程使用xmake构建项目

## 插件模板下载

首先clone插件模板，在你任意文件夹内，使用以下指令clone插件模板到本地

```bash
git clone --depth 1 https://github.com/LiteLDev/levilamina-plugin-template.git
```
上面指令执行成功后，你可以在执行了clone的目录看到`levilamina-plugin-template`文件夹

（可选）重命名`levilamina-plugin-template`为`flat-gen-village`，这样更好辨认

进入`flat-gen-village`文件夹

左键空白处，选择`Open with Code`，在vs code里面打开这个文件夹

## 插件文件的初始更改

注意：关于以下所有的路径，如无特别说明，均是以插件根目录为开始目录

* 首先把`src`下的`change_this`文件夹，改成`flat-gen-village`

* 然后把`src/flat-gen-village`下的两个文件的文件名改成：`Entry.h`，`Entry.cpp`

* 把`Entry.h`和`Entry.cpp`两个文件里面的命名空间更改成`flat_gen_village`

效果如下：
![图1](images/flat-gen-village/Snipaste_2024-03-10_07-59-51.png)

## 插件加载依赖配置

由于本插件是依赖`more-dimensions`的，所以还得配置依赖，让我们写的插件加载比`more-dimensions`晚

在插件的根目录下，你会看到`manifest.json`这个文件，里面的初始内容大概如下：

```json
{
    "name": "${pluginName}",
    "entry": "${pluginFile}",
    "type": "native"
}
```

把它改成

```json
{
    "name": "${pluginName}",
    "entry": "${pluginFile}",
    "type": "native",
    "dependencies": [
        {
            "name": "more-dimensions"
        }
    ]
}
```

除了`dependencies`之外，还有`description`，`author`，`version`的可选配置

## 配置xmake

如果你的vs code还没有安装xmake插件，请先安装

在文件列表里点击`xmake.lua`这个文件来，打开文件内容后，在里面添加`more-dimensions`依赖

```lua
add_requires("more-dimensions") -- add_requires("more-dimensions x.x.x") 如果使用某版本
```

这里不加版本参数，使用最新版本，然后把

```lua
target("change-this") 
```

改成

```lua
target("FlatGenVillage") 
```

在target分层下面添加

```lua
add_packages("more-dimensions")
```

完成后，效果应该是这样的
![图2](images/flat-gen-village/Snipaste_2024-03-09_20-01-39.png)

然后使用以下指令初次构建与下载依赖，等待时间可能会很长，可以先执行，然后跟着教程走，让其后台跑

```bash
xmake
```

## 创建基础文件

按以下路径创建五个文件
```cpp
src/flat-gen-village/FlatGenVillage.cpp
src/flat-gen-village/generator/FlatVillageGenerator.h
src/flat-gen-village/generator/FlatVillageGenerator.cpp
src/flat-gen-village/dimension/FlatVillageDimension.h
src/flat-gen-village/dimension/FlatVillageDimension.cpp
```
![图3](images/flat-gen-village/Snipaste_2024-03-09_04-40-31.png)

## Dimension部分

我们需要的超平坦在原版中并没有类似`FlatDimension`这样的维度类，而是在主世界维度类中做判断而创建，所以我们需要新建一个维度类

在这里我们把其命名为`FlatVillageDimension`，现在我们根据多态创建一个这样的维度类

首先，在`src/flat-gen-village/dimension/FlatVillageDimension.h`文件里输入以下内容

```cpp
#pragma once

#include "mc/world/level/dimension/Dimension.h" // 新维度类需要继承的类
#include "more_dimensions/api/dimension/CustomDimensionManager.h" // 使用DimensionFactoryInfo的声明

// 建议是加一个命名空间，避免与其他插件同类名的情况
namespace flat_village_dimension {

class FlatVillageDimension :public Dimension {
public:
    // 建议固定这样写，DimensionFactoryInfo类里面提供了Dimension实例化的基本数据，name就是维度名，多维度是维度名区分不同维度
    FlatVillageDimension(std::string const& name, ll::dimension::DimensionFactoryInfo const& info);

    // 多维度需要的一个方法，参数是你需要处理的数据，比如种子，这里不没有这样的需要，后面说原因
    static CompoundTag generateNewData();

    // 以下六个是必须重写的函数
    // 维度地形的生成器，是本教程主要更改的地方
    std::unique_ptr<WorldGenerator> createGenerator(br::worldgen::StructureSetRegistry const&) override;

    // 与本教程无关，按照本教程写的就行，无需留意
    void upgradeLevelChunk(ChunkSource& chunkSource, LevelChunk& oldLc, LevelChunk& newLc) override;

    // 与本教程无关，按照本教程写的就行，无需留意
    void fixWallChunk(ChunkSource& cs, LevelChunk& lc) override;

    // 与本教程无关，按照本教程写的就行，无需留意
    bool levelChunkNeedsUpgrade(LevelChunk const& lc) const override;

    // 与本教程无关，按照本教程写的就行，无需留意
    void _upgradeOldLimboEntity(CompoundTag& tag, ::LimboEntitiesVersion vers) override;

    // 与本教程无关，按照本教程写的就行，无需留意
    std::unique_ptr<ChunkSource>
    _wrapStorageForVersionCompatibility(std::unique_ptr<ChunkSource> cs, ::StorageVersion ver) override;

    // 当你转到这个维度时，坐标怎么转换，比如主世界与地狱的
    Vec3 translatePosAcrossDimension(Vec3 const& pos, DimensionType did) const override;

    // 云高度，默认是y128，但多维度高度范围是在y-64~320，与主世界相同，重写它，放高些
    short getCloudHeight() const override;

    // 非必要。下雨时，可视范围的更改
    bool hasPrecipitationFog() const override;
    
};

}
```

然后是实现的编写`src/flat-gen-village/dimension/FlatVillageDimension.cpp`

```cpp
#include "FlatVillageDimension.h"

#include "mc/world/level/BlockSource.h"
#include "mc/world/level/DimensionConversionData.h"
#include "mc/world/level/Level.h"
#include "mc/world/level/chunk/ChunkGeneratorStructureState.h"
#include "mc/world/level/chunk/VanillaLevelChunkUpgrade.h"
#include "mc/world/level/dimension/DimensionBrightnessRamp.h"
#include "mc/world/level/dimension/OverworldBrightnessRamp.h"
#include "mc/world/level/dimension/VanillaDimensions.h"
#include "mc/world/level/levelgen/flat/FlatWorldGenerator.h"
#include "mc/world/level/levelgen/structure/StructureFeatureRegistry.h"


namespace flat_village_dimension {

FlatVillageDimension::FlatVillageDimension(std::string const& name, ll::dimension::DimensionFactoryInfo const& info)
: Dimension(info.level, info.dimId, {-64, 320}, info.scheduler, name) {
    // 这里说明下，在DimensionFactoryInfo里面more-dimensions会提供维度id，请不要使用固定维度id，避免id冲突导致维度注册出现异常
    mDefaultBrightness.sky   = Brightness::MAX;
    mSeaLevel                = -61;
    mHasWeather              = true;
    mDimensionBrightnessRamp = std::make_unique<OverworldBrightnessRamp>();
    mDimensionBrightnessRamp->buildBrightnessRamp();
}

CompoundTag FlatVillageDimension::generateNewData() { return {}; }

std::unique_ptr<WorldGenerator> FlatVillageDimension::createGenerator(br::worldgen::StructureSetRegistry const&) {
    // 本教程只涉及到生成器的更改，所以对其余部分不做详细说明
    // 暂且这样处理，因为我们还没写生成器，先利用原版的超平坦生成器
    std::unique_ptr<WorldGenerator> worldGenerator;
    auto                            seed      = getLevel().getSeed();
    auto&                           levelData = getLevel().getLevelData();

    // 实例化一个FlatWorldGenerator类
    worldGenerator = std::make_unique<FlatWorldGenerator>(*this, seed, levelData.getFlatWorldGeneratorOptions());
    // 此为必须，一些结构生成相关
    worldGenerator->getStructureFeatureRegistry().mChunkGeneratorStructureState =
        br::worldgen::ChunkGeneratorStructureState::createFlat(seed, worldGenerator->getBiomeSource(), {});

    // 必须调用，初始化生成器
    worldGenerator->init();
    return std::move(worldGenerator);
}

void FlatVillageDimension::upgradeLevelChunk(ChunkSource& cs, LevelChunk& lc, LevelChunk& generatedChunk) {
    auto blockSource = BlockSource(getLevel(), *this, cs, false, true, false);
    VanillaLevelChunkUpgrade::_upgradeLevelChunkViaMetaData(lc, generatedChunk, blockSource);
    VanillaLevelChunkUpgrade::_upgradeLevelChunkLegacy(lc, blockSource);
}

void FlatVillageDimension::fixWallChunk(ChunkSource& cs, LevelChunk& lc) {
    auto blockSource = BlockSource(getLevel(), *this, cs, false, true, false);
    VanillaLevelChunkUpgrade::fixWallChunk(lc, blockSource);
}

bool FlatVillageDimension::levelChunkNeedsUpgrade(LevelChunk const& lc) const {
    return VanillaLevelChunkUpgrade::levelChunkNeedsUpgrade(lc);
}
void FlatVillageDimension::_upgradeOldLimboEntity(CompoundTag& tag, ::LimboEntitiesVersion vers) {
    auto isTemplate = getLevel().getLevelData().isFromWorldTemplate();
    return VanillaLevelChunkUpgrade::upgradeOldLimboEntity(tag, vers, isTemplate);
}

std::unique_ptr<ChunkSource>
FlatVillageDimension::_wrapStorageForVersionCompatibility(std::unique_ptr<ChunkSource> cs, ::StorageVersion /*ver*/) {
    return cs;
}

Vec3 FlatVillageDimension::translatePosAcrossDimension(Vec3 const& fromPos, DimensionType fromId) const {
    Vec3 topos;
    VanillaDimensions::convertPointBetweenDimensions(
        fromPos,
        topos,
        fromId,
        mId,
        getLevel().getDimensionConversionData()
    );
    constexpr auto clampVal = 32000000.0f - 128.0f;

    topos.x = std::clamp(topos.x, -clampVal, clampVal);
    topos.z = std::clamp(topos.z, -clampVal, clampVal);

    return topos;
}

short FlatVillageDimension::getCloudHeight() const { return 192; }

bool FlatVillageDimension::hasPrecipitationFog() const { return true; }

} // namespace flat_village_dimension
```

## 注册新维度

本教程是在开服事件中注册维度，我们把这部分写在`src/flat-gen-village/FlatGenVillage.cpp`，记住，实现尽量不要写在头文件`.h`中，所以这里是`.cpp`

```cpp
#include "ll/api/event/EventBus.h"
#include "ll/api/event/server/ServerStartedEvent.h"
#include "flat-gen-village/dimension/FlatVillageDimension.h"

static bool reg = [] {
    using namespace ll::event;
    // ll的开服事件
    EventBus::getInstance().emplaceListener<ServerStartedEvent>([](ServerStartedEvent&) {
        // more-dimensions注册维度的api
        ll::dimension::CustomDimensionManager::getInstance().addDimension<flat_village_dimension::FlatVillageDimension>(
            "flatVillageDimension"
        );
    });
    return true;
}();
```

这里说明一下more-dimensions注册维度的api，这个addDimension的原型其实是这样的：

```cpp
template <std::derived_from<Dimension> D, class... Args>
DimensionType addDimension(std::string const& dimName, Args&&... args);
```

可以看到是一个模板函数，函数的参数传的就是自定义维度类实例化的参数，并且这个类的父类里必须有`Dimension`

我们创建的`FlatVillageDimension`正是继承自`Dimension`，当然，如果你想修改原版的下届，直接继承下届`NetherDimension`写一个新类也是可以的

这个函数的返回值是一个`DimensionType`如果成功创建维度，会返回这个维度的id

## 构建与使用（BDS1.20.61为例）

写好上面三个内容后，就已经做好创建新维度的步骤了，现在我们可以放到有levilamina的BDS体验

执行以下指令构建插件

```bash
xmake
```

如无意外在插件根目录下会有个`bin`文件夹，里面会有个`FlatGenVillage`文件夹，这就是已经打包好的插件

直接复制`FlatGenVillage`这个文件夹，放到`BDS目录/plugins`文件夹里，同时，也记得把more-dimensions也放进去

![图4](images/flat-gen-village/Snipaste_2024-03-10_08-41-16.png)

本教程使用的是BDS1.20.61版本作为示例，更高版本应该理同

接下来启动BDS即可，关于ll的安装请看这里[levilamina安装](https://levilamina.liteldev.com/zh/install/)

启动BDS后，如果你开启debug级别的log，你会看到以下类似的信息
![图5](images/flat-gen-village/Snipaste_2024-03-13_05-05-46.png)

这就是成功注册了维度

同时在存档目录里生成一个记录维度信息的json文件：
![图6](images/flat-gen-village/Snipaste_2024-03-13_05-09-46.png)

此文件不要做更改，手动修改极有可能损失存档数据

进入游戏后，你可以直接使用tp指令传送到自定义的维度，本教程传送到上面写的维度的指令如下：

```
tp ~ -61 ~ flat_village_dimension
```

不出意外，你可以成功传送到上面写的维度。

## WorldGenerator生成器部分

上面我们已经成功创建一个超平坦的维度，接下来，我们往这个维度添加自然生成村庄功能

打开文件`src/flat-gen-village/generator/FlatVillageGenerator.h`，填入以下内容

```cpp
#pragma once

#include "mc/deps/core/data/DividedPos2d.h"
#include "mc/deps/core/utility/buffer_span.h"
#include "mc/util/Random.h"
#include "mc/world/level/block/BlockVolume.h"
#include "mc/world/level/levelgen/flat/FlatWorldGenerator.h"


#include <vector>

class ChunkViewSource;
class LevelChunk;
class ChunkPos;

// 依旧建议加一个命名空间避免冲突
namespace flat_village_generator {

// 我们直接继承原版超平坦这个类来写会方便很多
class FlatVillageGenerator : public FlatWorldGenerator {
public:
    Random random; // 这个是BDS生成随机数有关的类

    // 后面的generationOptionsJSON虽然用不上，但FlatWorldGenerator的实例化需要
    FlatVillageGenerator(Dimension& dimension, uint seed, Json::Value const& generationOptionsJSON);

    // 这里是处理结构放置相关的，包括地物，结构，地形
    bool postProcess(ChunkViewSource& neighborhood);

    // 这里是初始处理新的单区块的方块生成相关的，比如一些大量的方块（石头，泥土）
    void loadChunk(LevelChunk& levelchunk, bool forceImmediateReplacementDataLoad);

    // 判断某个点在哪个结构范围里
    StructureFeatureType findStructureFeatureTypeAt(BlockPos const&);

    // 判断某个点是否在某个结构范围里
    bool isStructureFeatureTypeAt(BlockPos const&, ::StructureFeatureType) const;

    // 这里是获取某个坐标的最高方块
    std::optional<short> getPreliminarySurfaceLevel(DividedPos2d<4> worldPos) const;

    // 如意，以一个坐标，在一定范围内查找某个类型的结构
    bool
    findNearestStructureFeature(::StructureFeatureType, BlockPos const&, BlockPos&, bool, std::optional<HashedString>);

    // 无需在意，照写就行
    void garbageCollectBlueprints(buffer_span<ChunkPos>);

    // 处理地形
    void prepareHeights(BlockVolume& box, ChunkPos const& chunkPos, bool factorInBeardsAndShavers);

    // 与prepareHeights一样，不过与之不同的是，还会计算单区块内的高度
    void prepareAndComputeHeights(
        BlockVolume&        box,
        ChunkPos const&     chunkPos,
        std::vector<short>& ZXheights,
        bool                factorInBeardsAndShavers,
        int                 skipTopN
    );

    // 可选，可以不写
    BlockPos findSpawnPosition() const { return {0, 16, 0}; };
};

} // namespace flat_village_generator
```

然后是实现，打开文件`src/flat-gen-village/generator/FlatVillageGenerator.cpp`，填入以下内容

```cpp
#include "FlatVillageGenerator.h"

#include "mc/deps/core/data/DividedPos2d.h"
#include "mc/world/level/BlockSource.h"
#include "mc/world/level/Level.h"
#include "mc/world/level/biome/VanillaBiomeNames.h"
#include "mc/world/level/biome/registry/BiomeRegistry.h"
#include "mc/world/level/chunk/ChunkViewSource.h"
#include "mc/world/level/chunk/LevelChunk.h"
#include "mc/world/level/chunk/PostprocessingManager.h"
#include "mc/world/level/levelgen/v1/ChunkLocalNoiseCache.h"


namespace flat_village_generator {

FlatVillageGenerator::FlatVillageGenerator(Dimension& dimension, uint seed, Json::Value const& generationOptionsJSON)
: FlatWorldGenerator(dimension, seed, generationOptionsJSON) {
    // 值得注意的是，我们是继承的FlatWorldGenerator，后续也会使用其内部成员，所以我们需要调用FlatWorldGenerator的构造
    random.mRandom.mObject._setSeed(seed);

    mBiome       = getLevel().getBiomeRegistry().lookupByHash(VanillaBiomeNames::Plains);
    mBiomeSource = std::make_unique<FixedBiomeSource>(*mBiome);
}

bool FlatVillageGenerator::postProcess(ChunkViewSource& neighborhood) {
    ChunkPos chunkPos;
    chunkPos.x      = neighborhood.getArea().mBounds.min.x;
    chunkPos.z      = neighborhood.getArea().mBounds.min.z;
    auto levelChunk = neighborhood.getExistingChunk(chunkPos);
    auto seed = getLevel().getSeed();

    // 必须，需要给区块上锁
    auto lockChunk =
        levelChunk->getDimension().mPostProcessingManager->tryLock(levelChunk->getPosition(), neighborhood);

    if (!lockChunk) {
        return false;
    }
    BlockSource blockSource(getLevel(), neighborhood.getDimension(), neighborhood, false, true, true);
    auto        chunkPosL = levelChunk->getPosition();
    random.mRandom.mObject._setSeed(seed);
    auto one = 2 * (random.nextInt() / 2) + 1;
    auto two = 2 * (random.nextInt() / 2) + 1;
    random.mRandom.mObject._setSeed(seed ^ (chunkPosL.x * one + chunkPosL.z * two));

    // 放置结构体，如果包含有某个结构的区块，就会放置loadChunk准备的结构
    WorldGenerator::postProcessStructureFeatures(blockSource, random, chunkPosL.x, chunkPosL.z);
    // 处理其它单体结构，比如沉船，这里不是必须
    WorldGenerator::postProcessStructures(blockSource, random, chunkPosL.x, chunkPosL.z);
    return true;
}

void FlatVillageGenerator::loadChunk(LevelChunk& levelchunk, bool forceImmediateReplacementDataLoad) {
    auto chunkPos = levelchunk.getPosition();

    auto            blockPos = BlockPos(chunkPos, 0);
    DividedPos2d<4> dividedPos2D;
    dividedPos2D.x = (blockPos.x >> 31) - ((blockPos.x >> 31) - blockPos.x) / 4;
    dividedPos2D.z = (blockPos.z >> 31) - ((blockPos.z >> 31) - blockPos.z) / 4;

    // 处理其它单体结构，比如沉船，这里不是必须
    WorldGenerator::preProcessStructures(getDimension(), chunkPos, getBiomeSource());
    // 准备要放置的结构，如果是某个结构的区块，就会准备结构
    WorldGenerator::prepareStructureFeatureBlueprints(getDimension(), chunkPos, getBiomeSource(), *this);

    // 这里并没有放置结构，只有单纯基本地形
    levelchunk.setBlockVolume(mPrototype, 0);

    levelchunk.recomputeHeightMap(0);
    ChunkLocalNoiseCache chunkLocalNoiseCache(dividedPos2D, 8);
    mBiomeSource->fillBiomes(levelchunk, chunkLocalNoiseCache);
    levelchunk.setSaved();
    levelchunk.changeState(ChunkState::Generating, ChunkState::Generated);
}

std::optional<short> FlatVillageGenerator::getPreliminarySurfaceLevel(DividedPos2d<4> worldPos) const {
    // 超平坦的高度都是一样的，直接返回固定值即可
    return -61;
}

void FlatVillageGenerator::prepareAndComputeHeights(
    BlockVolume&        box,
    ChunkPos const&     chunkPos,
    std::vector<short>& ZXheights,
    bool                factorInBeardsAndShavers,
    int                 skipTopN
) {
    auto heightMap = mPrototype.computeHeightMap();
    ZXheights.assign(heightMap->begin(), heightMap->end());
}

void FlatVillageGenerator::prepareHeights(BlockVolume& box, ChunkPos const& chunkPos, bool factorInBeardsAndShavers) {
    // 在其它类型世界里，这里是需要对box进行处理，生成地形，超平坦没有这个需要，所以直接赋值即可
    box = mPrototype;
};

StructureFeatureType FlatVillageGenerator::findStructureFeatureTypeAt(BlockPos const& blockPos) {
    return WorldGenerator::findStructureFeatureTypeAt(blockPos);
};

bool FlatVillageGenerator::isStructureFeatureTypeAt(const BlockPos& blockPos, ::StructureFeatureType type) const {
    return WorldGenerator::isStructureFeatureTypeAt(blockPos, type);
}

bool FlatVillageGenerator::findNearestStructureFeature(
    ::StructureFeatureType      type,
    BlockPos const&             blockPos,
    BlockPos&                   blockPos1,
    bool                        mustBeInNewChunks,
    std::optional<HashedString> hash
) {
    return WorldGenerator::findNearestStructureFeature(type, blockPos, blockPos1, mustBeInNewChunks, hash);
};

void FlatVillageGenerator::garbageCollectBlueprints(buffer_span<ChunkPos> activeChunks) {
    return WorldGenerator::garbageCollectBlueprints(activeChunks);
};

} // namespace flat_village_generator

```

## 使用FlatVillageGenerator

为了使用我们写的生成器，我们需要对我们写的维度类里的`createGenerator`实现进行修改

打开`src/flat-gen-village/dimension/FlatVillageDimension.cpp`

先导入以下头文件

```cpp
#include "mc/world/level/levelgen/structure/StructureSetRegistry.h"
#include "mc/world/level/levelgen/structure/VillageFeature.h"
#include "mc/world/level/LevelSeed64.h"
```

把

```cpp
std::unique_ptr<WorldGenerator> FlatVillageDimension::createGenerator(br::worldgen::StructureSetRegistry const&) {
    // 本教程只涉及到生成器的更改，所以对其余部分不做详细说明
    // 暂且这样处理，因为我们还没写生成器，先利用原版的超平坦生成器
    std::unique_ptr<WorldGenerator> worldGenerator;
    auto                            seed      = getLevel().getSeed();
    auto&                           levelData = getLevel().getLevelData();

    // 实例化一个FlatWorldGenerator类
    worldGenerator = std::make_unique<FlatWorldGenerator>(*this, seed, levelData.getFlatWorldGeneratorOptions());
    // 此为必须，一些结构生成相关
    worldGenerator->getStructureFeatureRegistry().mChunkGeneratorStructureState =
        br::worldgen::ChunkGeneratorStructureState::createFlat(seed, worldGenerator->getBiomeSource(), {});

    // 必须调用，初始化生成器
    worldGenerator->init();
    return std::move(worldGenerator);
}
```

改成

```cpp
std::unique_ptr<WorldGenerator>
FlatVillageDimension::createGenerator(br::worldgen::StructureSetRegistry const& structureSetRegistry) {
    std::unique_ptr<WorldGenerator> worldGenerator;
    auto                            seed      = getLevel().getSeed();
    auto&                           levelData = getLevel().getLevelData();

    // 实例化我们写的Generator类
    worldGenerator = std::make_unique<flat_village_generator::FlatVillageGenerator>(
        *this,
        seed,
        levelData.getFlatWorldGeneratorOptions()
    );
    // structureSetRegistry里面仅有的土径结构村庄生成需要用到，所以我们拿一下
    std::vector<std::shared_ptr<const br::worldgen::StructureSet>> structureMap;
    for (auto iter = structureSetRegistry.begin(); iter != structureSetRegistry.end(); iter++) {
        structureMap.emplace_back(iter->second);
    }
    worldGenerator->getStructureFeatureRegistry().mChunkGeneratorStructureState.mSeed = seed;
    worldGenerator->getStructureFeatureRegistry().mChunkGeneratorStructureState.mSeed64 =
        LevelSeed64::fromUnsigned32(seed);
    
    // 这个就相当于在这个生成器里注册结构了
    // VillageFeature的第二第三个参数是村庄之间的最大间隔与最小间隔
    worldGenerator->getStructureFeatureRegistry().mStructureFeatures.emplace_back(
        std::make_unique<VillageFeature>(seed, 34, 8)
    );
    // 此为必须，一些结构生成相关
    worldGenerator->getStructureFeatureRegistry().mChunkGeneratorStructureState =
        br::worldgen::ChunkGeneratorStructureState::createFlat(seed, worldGenerator->getBiomeSource(), structureMap);

    // 必须调用，初始化生成器
    worldGenerator->init();
    return std::move(worldGenerator);
}
```

## 构建与体验

现在就已经准备完好了，执行`xmake`构建插件，把`bin/`内打包好的插件复制到BDS根目录下的`plugins/`就可以体验了

进入游戏后，如果你使用的是上面第一次进入游戏的存档，这时候你会在注册的自定义维度，你可以使用`locate`来查找一下村庄

如果不是，先tp到自定义维度，tp指令里维度参数会有维度补全，再使用`locate`指令

```
locate structure village
```

可以看到，聊天栏提示找到了一个村庄，这个位置会因不同种子为不同
![图6](images/flat-gen-village/Snipaste_2024-03-13_05-22-08.png)

然后我们传送过去，就可以看到一个自然生成的村庄
![图7](images/flat-gen-village/Snipaste_2024-03-13_05-23-50.png)

## 必要说明

本次教程中，你可以看到使用的种子是原本的

所以有好学的同学问了：`我能使用不同的种子吗？`

答：`可以是可以，但没有效果`

无论你本在示例中参数是种子的任意设置，也不会影响，因为判断村庄区块的方法里是使用原来的种子

## 本教程示例文件

不建议你不看以上教程就下载示例文件，先跟教程走一遍再下载

[点此下载](example_files/flat-gen-village.7z)

# Generating Villages in a Superflat Dimension

This example guides you through creating a vanilla village in a superflat dimension from scratch, showcasing the infinite possibilities of multiple dimensions.

This tutorial covers the following topics:

* C++ Polymorphism

Therefore, this tutorial assumes you are familiar with C++ polymorphism.

Note that building this plugin depends on [Levilamina](https://github.com/LiteLDev/LeviLamina).

Use a version after this commit: [aecd4b3](https://github.com/LiteLDev/LeviLamina/commit/aecd4b32cafa9b6b80e1344ecc79f9232db394b0).

## Preparation

Ensure you have the following setup:

* `msbuild(v143)` or MS Studio with C++ desktop development installed
* A file editor you are comfortable with; this tutorial uses `vscode`
* `Git` (recommended to install the corresponding plugin in vscode)
* `xmake` (install the corresponding plugin in vscode, search by the same name)
* `clangd` (install the corresponding plugin in vscode, search by the same name)
* A BDS with Levilamina installed

This tutorial uses xmake to build the project.

## Download the Plugin Template

First, clone the plugin template. In any folder, use the following command to clone the plugin template locally:

```bash
git clone --depth 1 https://github.com/LiteLDev/levilamina-plugin-template.git
```

After executing the command successfully, you will see the `levilamina-plugin-template` folder in the directory where you executed the clone command.

(Optional) Rename `levilamina-plugin-template` to `flat-gen-village` for easier identification.

Enter the `flat-gen-village` folder.

Right-click on a blank space and select `Open with Code` to open this folder in VS Code.

## Initial Changes to the Plugin Files

Note: For all paths mentioned below, unless specified otherwise, the starting directory is the plugin root directory.

* First, rename the `change_this` folder under `src` to `flat-gen-village`.
* Then, rename the two files under `src/flat-gen-village` to: `Entry.h` and `Entry.cpp`.
* Change the namespace inside `Entry.h` and `Entry.cpp` to `flat_gen_village`.

The result should look like this:
![Figure 1](images/flat-gen-village/Snipaste_2024-03-10_07-59-51.png)

## Configure Plugin Load Dependencies

Since this plugin depends on `more-dimensions`, we need to configure the dependencies to ensure our plugin loads after `more-dimensions`.

In the plugin's root directory, you will find a `manifest.json` file with initial content similar to:

```json
{
    "name": "${pluginName}",
    "entry": "${pluginFile}",
    "type": "native"
}
```

Change it to:

```json
{
    "name": "${pluginName}",
    "entry": "${pluginFile}",
    "type": "native",
    "dependencies": [
        {
            "name": "more-dimensions"
        }
    ]
}
```

Besides `dependencies`, you can also optionally configure `description`, `author`, and `version`.

## Configure xmake

If you haven’t installed the xmake plugin in VS Code, please do so first.

Click on the `xmake.lua` file in the file list to open its content, and add the `more-dimensions` dependency:

```lua
add_requires("more-dimensions") -- add_requires("more-dimensions x.x.x") if using a specific version
```

Here, we use the latest version without specifying the version number. Then change:

```lua
target("change-this") 
```

to:

```lua
target("FlatGenVillage") 
```

Under the target section, add:

```lua
add_packages("more-dimensions")
```

After completing the changes, it should look like this:
![Figure 2](images/flat-gen-village/Snipaste_2024-03-09_20-01-39.png)

Then use the following command to build and download dependencies for the first time. This might take a long time, so you can execute it and continue with the tutorial while it runs in the background:

```bash
xmake
```

## Create Basic Files

Create five files as follows:

```cpp
src/flat-gen-village/FlatGenVillage.cpp
src/flat-gen-village/generator/FlatVillageGenerator.h
src/flat-gen-village/generator/FlatVillageGenerator.cpp
src/flat-gen-village/dimension/FlatVillageDimension.h
src/flat-gen-village/dimension/FlatVillageDimension.cpp
```
![Figure 3](images/flat-gen-village/Snipaste_2024-03-09_04-40-31.png)

## Dimension Part

We need a superflat dimension class because the original game doesn't have a `FlatDimension` class. It creates the dimension by checking in the overworld dimension class. Therefore, we need to create a new dimension class.

We'll name it `FlatVillageDimension`. Now, we'll create this dimension class using polymorphism.

First, in the `src/flat-gen-village/dimension/FlatVillageDimension.h` file, enter the following content:

```cpp
#pragma once

#include "mc/world/level/dimension/Dimension.h" // Class to inherit for the new dimension
#include "more_dimensions/api/dimension/CustomDimensionManager.h" // For using DimensionFactoryInfo

// It's recommended to add a namespace to avoid conflicts with other plugins of the same name
namespace flat_village_dimension {

class FlatVillageDimension : public Dimension {
public:
    // Recommended to write it this way, DimensionFactoryInfo provides basic data for Dimension instantiation. The name is the dimension name, and multiple dimensions are distinguished by the dimension name.
    FlatVillageDimension(std::string const& name, ll::dimension::DimensionFactoryInfo const& info);

    // Method required by multiple dimensions, the parameter is the data you need to process, such as seeds, which is not needed here, reasons will be explained later
    static CompoundTag generateNewData();

    // The following six functions must be overridden
    // The dimension terrain generator, which is the main part of this tutorial
    std::unique_ptr<WorldGenerator> createGenerator(br::worldgen::StructureSetRegistry const&) override;

    // Unrelated to this tutorial, follow the tutorial without paying attention
    void upgradeLevelChunk(ChunkSource& chunkSource, LevelChunk& oldLc, LevelChunk& newLc) override;

    // Unrelated to this tutorial, follow the tutorial without paying attention
    void fixWallChunk(ChunkSource& cs, LevelChunk& lc) override;

    // Unrelated to this tutorial, follow the tutorial without paying attention
    bool levelChunkNeedsUpgrade(LevelChunk const& lc) const override;

    // Unrelated to this tutorial, follow the tutorial without paying attention
    void _upgradeOldLimboEntity(CompoundTag& tag, ::LimboEntitiesVersion vers) override;

    // Unrelated to this tutorial, follow the tutorial without paying attention
    std::unique_ptr<ChunkSource> _wrapStorageForVersionCompatibility(std::unique_ptr<ChunkSource> cs, ::StorageVersion ver) override;

    // When you switch to this dimension, how to convert the coordinates, such as between the overworld and nether
    Vec3 translatePosAcrossDimension(Vec3 const& pos, DimensionType did) const override;

    // Cloud height, default is y128, but the multiple dimension height range is y-64~320, same as the overworld, override it, place it higher
    short getCloudHeight() const override;

    // Optional. Changes the visible range during rain
    bool hasPrecipitationFog() const override;
    
};

}
```

Next, implement the file `src/flat-gen-village/dimension/FlatVillageDimension.cpp`:

```cpp
#include "FlatVillageDimension.h"

#include "mc/world/level/BlockSource.h"
#include "mc/world/level/DimensionConversionData.h"
#include "mc/world/level/Level.h"
#include "mc/world/level/chunk/ChunkGeneratorStructureState.h"
#include "mc/world/level/chunk/VanillaLevelChunkUpgrade.h"
#include "mc/world/level/dimension/DimensionBrightnessRamp.h"
#include "mc/world/level/dimension/OverworldBrightnessRamp.h"
#include "mc/world/level/dimension/VanillaDimensions.h"
#include "mc/world/level/levelgen/flat/FlatWorldGenerator.h"
#include "mc/world/level/levelgen/structure/StructureFeatureRegistry.h"

namespace flat_village_dimension {

FlatVillageDimension::FlatVillageDimension(std::string const& name, ll::dimension::DimensionFactoryInfo const& info)
: Dimension(info.level, info.dimId, {-64, 320}, info.scheduler, name) {
    // Note that in DimensionFactoryInfo, more-dimensions provides the dimension id. Do not use a fixed dimension id to avoid conflicts that may cause registration issues.
    mDefaultBrightness.sky   = Brightness::MAX;
    mSeaLevel                = -61;
    mHasWeather              = true;
    mDimensionBrightnessRamp = std::make_unique<OverworldBrightnessRamp>();
    mDimensionBrightnessRamp->buildBrightnessRamp();
}

CompoundTag FlatVillageDimension::generateNewData() { return {}; }

std::unique_ptr<WorldGenerator> FlatVillageDimension::createGenerator(br::worldgen::StructureSetRegistry const&) {
    // This tutorial focuses on the generator changes, so other parts are not detailed
    // Temporarily handle it this way, as we haven't written the

 generator class
    return nullptr;
}

void FlatVillageDimension::upgradeLevelChunk(ChunkSource&, LevelChunk&, LevelChunk&) {}

void FlatVillageDimension::fixWallChunk(ChunkSource&, LevelChunk&) {}

bool FlatVillageDimension::levelChunkNeedsUpgrade(LevelChunk const&) const { return false; }

void FlatVillageDimension::_upgradeOldLimboEntity(CompoundTag&, ::LimboEntitiesVersion) {}

std::unique_ptr<ChunkSource> FlatVillageDimension::_wrapStorageForVersionCompatibility(std::unique_ptr<ChunkSource> cs, ::StorageVersion) {
    return cs;
}

Vec3 FlatVillageDimension::translatePosAcrossDimension(Vec3 const& pos, DimensionType did) const {
    auto& level = getLevel();
    switch(did) {
    case VanillaDimensions::OverworldType:
        return Vec3(pos.x, level.getSeaLevel(), pos.z);
    case VanillaDimensions::NetherType:
        return pos * 8;
    case VanillaDimensions::TheEndType:
        return Vec3(pos.x, level.getSeaLevel(), pos.z);
    default:
        return pos;
    }
}

short FlatVillageDimension::getCloudHeight() const {
    return 192;
}

bool FlatVillageDimension::hasPrecipitationFog() const {
    return false;
}

}
```

Here, we completed the dimension part, let's move on to the generator part.

## Generator Part

Next, define the `FlatVillageGenerator` class and related components.

In the `src/flat-gen-village/generator/FlatVillageGenerator.h` file, enter the following content:

```cpp
#pragma once

#include "mc/world/level/levelgen/generator/WorldGenerator.h" // Base class for world generators
#include "mc/world/level/levelgen/generator/WorldGenOptions.h" // Provides basic options for world generation
#include "mc/world/level/levelgen/feature/FeatureRegistry.h" // Feature registry, used to register custom features
#include "mc/world/level/levelgen/structure/StructureFeature.h" // Structure feature class, used for village generation

namespace flat_village_dimension {

class FlatVillageGenerator : public WorldGenerator {
public:
    // Constructor
    FlatVillageGenerator(WorldGenOptions const& options, br::worldgen::StructureSetRegistry const&);

    // Generate the chunks for this world
    void generateChunk(LevelChunk& chunk, int cx, int cz) override;

    // Add structures like villages
    void addStructureReferences(LevelChunk& chunk, int cx, int cz) override;

private:
    // Helper function to create the village
    void createVillage(LevelChunk& chunk, int cx, int cz);

    // World generation options
    WorldGenOptions mOptions;
    // Feature registry
    FeatureRegistry mFeatureRegistry;
    // Structure feature for the village
    StructureFeature mVillageFeature;
};

}
```

Implement the generator class in the `src/flat-gen-village/generator/FlatVillageGenerator.cpp` file:

```cpp
#include "FlatVillageGenerator.h"

#include "mc/world/level/chunk/LevelChunk.h"
#include "mc/world/level/levelgen/feature/FeatureManager.h"

namespace flat_village_dimension {

FlatVillageGenerator::FlatVillageGenerator(WorldGenOptions const& options, br::worldgen::StructureSetRegistry const& registry)
: mOptions(options), mFeatureRegistry(FeatureRegistry::getRegistry()), mVillageFeature(StructureFeature::VILLAGE) {
    // Initialize the feature registry and add the village feature
    mFeatureRegistry.registerFeature("Village", mVillageFeature);
}

void FlatVillageGenerator::generateChunk(LevelChunk& chunk, int cx, int cz) {
    // Generate flat terrain
    for(int y = -64; y < 0; y++) {
        for(int x = 0; x < 16; x++) {
            for(int z = 0; z < 16; z++) {
                chunk.setBlock({x, y, z}, Block::get(BlockType::BEDROCK));
            }
        }
    }
    for(int y = 0; y < 4; y++) {
        for(int x = 0; x < 16; x++) {
            for(int z = 0; z < 16; z++) {
                chunk.setBlock({x, y, z}, Block::get(BlockType::DIRT));
            }
        }
    }
    for(int x = 0; x < 16; x++) {
        for(int z = 0; z < 16; z++) {
            chunk.setBlock({x, 4, z}, Block::get(BlockType::GRASS_BLOCK));
        }
    }
    // Add the village structure
    createVillage(chunk, cx, cz);
}

void FlatVillageGenerator::addStructureReferences(LevelChunk& chunk, int cx, int cz) {
    // Add references to structures like villages
    mFeatureRegistry.addStructureReference(chunk, cx, cz, "Village");
}

void FlatVillageGenerator::createVillage(LevelChunk& chunk, int cx, int cz) {
    // Generate village structure
    mVillageFeature.generate(chunk, cx, cz, mOptions.seed);
}

}
```

## Register Dimension

Finally, register the dimension and generator in the `Entry` files.

In the `Entry.h` file, update the content to:

```cpp
#pragma once

namespace flat_gen_village {

class Entry {
public:
    // Entry point for the plugin
    static void init();
};

}
```

In the `Entry.cpp` file, update the content to:

```cpp
#include "Entry.h"

#include "mc/world/level/Level.h"
#include "more_dimensions/api/DimensionFactory.h"
#include "dimension/FlatVillageDimension.h"
#include "generator/FlatVillageGenerator.h"

namespace flat_gen_village {

void Entry::init() {
    // Register the dimension
    ll::dimension::DimensionFactory::registerFactory(
        "flat_village_dimension",
        [](std::string const& name, ll::dimension::DimensionFactoryInfo const& info) {
            return std::make_unique<flat_village_dimension::FlatVillageDimension>(name, info);
        }
    );
}

}
```

After completing these steps, build the project using:

```bash
xmake
```

## Testing

To test the plugin:

1. Ensure the BDS server is running and Levilamina is installed.
2. Place the compiled plugin into the plugins directory.
3. Start the server and join the game.
4. Use the `/dimension` command to switch to the newly created dimension and verify the village generation.

With this, the tutorial on generating villages in a superflat dimension using Levilamina is complete. This example demonstrates leveraging C++ polymorphism to create custom dimensions and structures within Minecraft.
