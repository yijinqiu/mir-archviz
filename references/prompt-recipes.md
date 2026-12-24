# 场景方向与提示词

这些是独立编写的模板，不是 MIR 原作提示词或官方分类。按输入选一个方向，底图约束优先；变量替换为实际观察或明确假设，不把括号原样发送给工具。

| 方向 | 适用条件 | 画面动作 | 不应默认加入 |
|---|---|---|---|
| 湿润阴天 | 海岸、雨季校园、山地 | 柔和天空光、石材局部湿润、远景略降对比、近景清楚 | 浓雾、强体积光、全地面镜面反射 |
| 晴日静谧 | 住宅、庭院、街区 | 自然日光、可信硬影、环境反光影响的阴影色、局部树影 | 阴郁灰调、过曝白墙、橙青调色 |
| 雨后暮色 | 社区、商业入口、公共建筑 | 冷天空与少量暖光呼应、合理位置的积水、檐下停留的人 | 全楼亮灯、霓虹泛光、不合理水面 |
| 干燥地景 | 沙漠、高原、旱地 | 土色和石材联系、干地、稀疏本地植物、清楚光影 | 苔藓、湿润反射、北欧针叶林 |
| 热带树荫 | 庭院、度假建筑、湿热校园 | 阔叶层次、深檐阴影、温暖反光、明亮而不过饱和 | 针叶林、冰蓝寒雾、植物盖住建筑 |
| 冬季留白 | 明确冬季或寒地 | 雪地天空的明度差、裸枝、建筑边界、生活痕迹 | 自动把普通项目改成雪景、纯白无层次的地面 |

## 白模编辑模板

> Edit the supplied architectural base image. Preserve its visible building silhouette, massing proportions, floor count, roof geometry, columns, window rhythm, camera viewpoint, perspective, terrain and circulation layout. Keep the original aspect ratio. Create a believable architectural image set in [site and climate], during [specific weather and time]. The emotional focus is [one concrete spatial experience]. Use [specified materials; clearly identified assumptions only where the base provides none], with physically plausible roughness and subtle variation. Light the scene with [one coherent lighting condition]. Organize attention around [visible architectural feature], maintaining readable facade details. Add [site-appropriate ground and vegetation] without hiding the entrance or changing the design. Include [a relevant action, or no people]. Apply atmospheric perspective mainly to distant elements, keeping the building clear. Favor a grounded architectural photograph with restrained tonal hierarchy and tactile materials. Do not redesign the building, add floors, change windows, invent mountains, or add decorative fog and lens flare.

工具无语言偏好时中文也适用。白模材料未定可用浅灰矿物抹灰、透明玻璃等少量假设，给用户的说明中明确标出。

## 已有渲染图：晴日氛围

> 编辑这张建筑渲染图，保留轮廓、层数、立面开窗、材料类型、机位与地形。设为初秋晴朗午后，光线从画面左侧进入，树影与建筑阴影方向一致。重点呈现入口退台与院子的空间关系。降低过强反射与锐化，让浅色石材呈现细腻粗糙度，保留暖灰石材与植物绿色的区别。沿用原树种和种植范围，增加自然疏密变化。只在步道上加入两位经过的人，以真实尺度表达日常使用。远景清爽，建筑清楚。不要加雾，不改暮色，不换材料，不让整栋楼发光。输出与原图相同画幅。

此示例假定可改太阳方向，要求保留光影时沿用底图方向；人数也服从用户要求。

## 纯文字：社区阅读亭概念

> 生成建筑概念意境图：亚热带城市的小型社区阅读亭，轻薄平屋顶、深檐与通透玻璃围合，步道从树荫下通向入口。横向构图，以人的视高观察，建筑在中景，前景保留少量树影与落叶。午后短雨刚停，云层开始散开，天空光明亮柔和，地面局部潮湿但不形成镜面广场。以檐下阅读的人和一小片暖色木饰面为视觉锚点，采用湿热地区的阔叶树和低矮地被。安静、真实、克制，保持玻璃反射与室内可见度的自然平衡。无夸张光束、浓雾、飞鸟群或广告文字。

交付时注明概念图，不宣称匹配未提供的设计模型。

## 按实际问题纠偏

- 雾过多：移除近景和建筑表面雾，只在远景保留弱空气透视，恢复立面与材质层次。
- 太灰：恢复材料本色与中间调分离，不用全局去饱和代替氛围。
- 商业效果过强：降低全窗发光、镜面反射与全局锐化，让一个入口或空间成为焦点。
- 建筑变形：重新引用原始底图，仅调天空、光照及材质表现，恢复轮廓、开窗和屋顶，不在错误形体上继续修饰。
- 植被抢戏：降低前景密度，恢复入口与体量可见性，保留种植边界。
- 缺乏生活感：加入一个符合用途的动作或痕迹，不靠增加人群填满画面。
