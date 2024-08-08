# API List

* [CustomDimensionManager.h](#CustomDimensionManager.h)

  * [more_dimensions::CustomDimensionManager](#)

    * [addDimension](#)

    * [getDimensionIdFromName(Deprecated)](#)

* [SimpleCustomDimension.h](#SimpleCustomDimension.h)

  * [more_dimensions::SimpleCustomDimension](#)

    * [generateNewData](#)

    * [SimpleCustomDimension](#)
  
    * [init](#)
  
    * [createGenerator](#)
  
    * [upgradeLevelChunk](#)
  
    * [fixWallChunk](#)
  
    * [levelChunkNeedsUpgrade](#)
  
    * [_upgradeOldLimboEntity](#)
  
    * [translatePosAcrossDimension](#)
  
    * [_wrapStorageForVersionCompatibility](#)
  
    * [getBrightnessDependentFogColor](#)
  
    * [getCloudHeight](#)
  
    * [hasPrecipitationFog](#)
    
# API

## CustomDimensionManager.h(more_dimensions::CustomDimensionManager)

创建维度相关的API

### addDimension

```C++
template <std::derived_from<Dimension> D, class... Args>
DimensionType addDimension(std::string const& dimName, Args&&... args)
```

添加一个维度，维度名为`dimName`，如果成功会返回此维度的`DimensionType`，失败返回一个`id`为-1的`DimensionType`

`args`的参数则是依据维度类中的`generateNewData`来定

例如MoreDimensions中的`SimpleCustomDimension::generateNewData`接受一个uint的seed和一个GeneratorType的生成类型，那么这里这么调用：
```C++
more_dimensions::CustomDimensionManager::getInstance()
    .addDimension<more_dimensions::SimpleCustomDimension>("Dimensin Name", 12345678, GeneratorType::Flat);
```


### getDimensionIdFromName(Deprecated)

```
static DimensionType getDimensionIdFromName(std::string const& dimName);
```

注意，我们不建议使用此API，建议直接使用`VanillaDimensions::fromString`获取

获取维度ID，使用维度名`dimName`获取对应的`DimensionType`。

## SimpleCustomDimension.h(more_dimensions::SimpleCustomDimension)

### generateNewData

### SimpleCustomDimension
  
### init
  
### createGenerator
  
### upgradeLevelChunk
  
### fixWallChunk
  
### levelChunkNeedsUpgrade
  
### _upgradeOldLimboEntity
  
### translatePosAcrossDimension
  
### _wrapStorageForVersionCompatibility
  
### getBrightnessDependentFogColor
  
### getCloudHeight
  
### hasPrecipitationFog
