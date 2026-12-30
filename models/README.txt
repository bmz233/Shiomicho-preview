如何添加你自己的 PBR (.glb) 或 VRM (.vrm) 模型（纯静态模式）：

1. 把模型文件放进本文件夹（dist/models/），例如：
   - dist/models/my_character.vrm
   - dist/models/my_prop.glb

2. 打开 dist/models/catalog.json，在 "items" 数组里加一条记录，例如：
   {
     "items": [
       {
         "id": "vrm1",
         "name": "我的VRM角色",
         "file": "my_character.vrm",
         "machine": "vending",
         "row": 1,
         "tier": "ssr",
         "canColor": "#da3d27"
       },
       {
         "id": "pbr1",
         "name": "我的PBR模型",
         "file": "my_prop.glb",
         "machine": "gacha",
         "tier": "ssr"
       }
     ]
   }

字段说明：
- machine: "gacha"（扭蛋机随机抽）或 "vending"（售货机货架自选）
- row: 0（底排易拉罐）/ 1（中排易拉罐）/ 2（顶排玻璃瓶），仅 vending 需要
- tier: "ssr"（鎏金）/ "sr"（碧蓝）/ "r"（暖朱）
- canColor: 罐身十六进制颜色（如 "#257486"、"#da3d27"、"#ffd886"）

3. 重新把整个 dist 文件夹（或压缩后的 zip）上传到腾讯云 EdgeOne Pages 即可实时更新！
