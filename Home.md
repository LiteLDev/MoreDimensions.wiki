### 这里是关于More dimension的介绍与说明

目前来说，BDS维度方面没有多线程处理，所以越多维度会越卡，这种情况下，也许新开一个BDS对于有多核的服务器会友好

由于BE存档使用leveldb的情况，多维度的数据也会在一个存档中，目前还没有任何一款支持BE存档多维度的地图编辑软件，所以我非常不建议你使用在重要服务器上，可以单做特性体验，并且在使用前做好初始备份一直保存，以便未来恢复。

### Introduction and Explanation of "More Dimension"

Currently, in terms of BDS (Bedrock Dedicated Server) dimensions, there is no multi-threaded processing. Therefore, the more dimensions you have, the more performance issues you may encounter. In such cases, opening a new BDS instance on a multi-core server might be more favorable.

Regarding BE (Bedrock Edition) archives that use leveldb, data from multiple dimensions is stored within a single archive. Unfortunately, there is no map editing software that supports BE archive multi-dimensions at the moment. As a result, I strongly advise against using this setup on critical servers. Instead, you can use it for feature testing, but be sure to create an initial backup before using it, so you can restore it if needed in the future. 