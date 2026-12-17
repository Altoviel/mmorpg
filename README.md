# 《极世界》MMORPG

一个用 Unity 和 C# 开发的多人角色扮演游戏练习项目。演示从选择角色开始，进入布林镇后购买一瓶治疗药水，再打开背包检查金币和道具数量。

**Unity 2018.2.3f1　｜　C#　｜　UGUI　｜　TCP　｜　Protobuf**

[查看完整演示（MP4，23 秒）](docs/demo/demo.mp4) · [查看原始截图](docs/demo/) · [阅读消息协议](Src/Lib/proto/message.proto)

[![切换角色、进入布林镇、购买药水、打开背包的 Unity 离线实录](docs/demo/preview.gif)](docs/demo/demo.mp4)

> 录制环境为 Windows x64。角色、商店和背包均在本地 Unity 客户端中运行。录制脚本使用示例角色和模拟购买回包，未连接游戏服务器。

## 一次购买如何更新两个界面

在药水商店选中单价 20 金币的小型治疗药水。收到成功回包后，客户端先核对角色 ID，再用角色快照更新金币、物品和背包数据。数据更新完成后，`InventoryChanged` 事件通知界面刷新。购买失败时，客户端显示服务端返回的错误提示。

| 检查项 | 购买前 | 购买后 |
| --- | ---: | ---: |
| 金币余额 | 1,580 | 1,560 |
| 小型治疗药水 | 2 瓶 | 3 瓶 |

| 角色选择，切换已创建的角色 | 职业预览，查看战士模型与说明 |
| --- | --- |
| [![角色选择](docs/demo/roles.jpg)](docs/demo/roles.jpg) | [![战士职业预览](docs/demo/classes.jpg)](docs/demo/classes.jpg) |
| **布林镇，角色名牌与小地图** | **药水商店，选中小型治疗药水** |
| [![布林镇场景](docs/demo/city.jpg)](docs/demo/city.jpg) | [![购买前的药水商店](docs/demo/shop.jpg)](docs/demo/shop.jpg) |
| **模拟成功回包，余额更新** | **背包，首格药水数量更新** |
| [![成功提示和金币余额](docs/demo/purchase.jpg)](docs/demo/purchase.jpg) | [![背包物品及余额](docs/demo/bag.jpg)](docs/demo/bag.jpg) |

## 从协议读到客户端

| 阅读顺序 | 代码入口 | 建议关注 |
| --- | --- | --- |
| 1 | [message.proto](Src/Lib/proto/message.proto) | 对照 `ItemBuyRequest` 和 `ItemBuyResponse`，查看商店、商品和角色快照如何传递。 |
| 2 | [NetClient.cs](Src/Client/Assets/Scripts/Network/NetClient.cs) | 从 `Update` 跟进套接字收发和消息分发。 |
| 3 | [PackageHandler.cs](Src/Lib/Common/Network/PackageHandler.cs) | 发送时在 Protobuf 消息前写入 4 字节长度，接收时从缓冲区提取完整消息。 |
| 4 | [MessageDistributer.cs](Src/Lib/Common/Network/MessageDistributer.cs) | 根据消息类型注册和调用处理函数。 |
| 5 | [服务端网络层](Src/Server/GameServer/GameServer/Network/) | 查看监听、连接和会话的职责划分。 |

## 工程与运行范围

- **客户端**　用 Unity 2018.2.3f1 打开 [Src/Client](Src/Client/)，可在 [MainCity.unity](Src/Client/Assets/Levels/MainCity.unity) 查看主城场景。服务器解决方案位于 [GameServer.sln](Src/Server/GameServer/GameServer.sln)。
- **当前仓库**　收录部分客户端、协议和服务端代码。录像使用本地开发版本，角色选择场景、商店和背包等部分脚本与预制体尚未收录，单独克隆仓库无法复现整段演示。
- **录制说明**　为避免未完成的装备配置阻断加载，录制副本将武器槽字段映射到现有协议枚举。演示只验证了离线客户端的界面与数据刷新，不涵盖真实扣款、持久化或多人同步测试。
