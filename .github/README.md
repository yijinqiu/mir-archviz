# MIR 建筑意境出图

`$mir-archviz` 是一个 Codex 技能，可用建筑白模截图、已有渲染图或文字方案制作意境图，也能单独写出图提示词。它借鉴 [MIR 的公开创作理念](https://www.mir.no/about)，由作者独立整理。

## 调用示例

安装后，在消息里输入 `$mir-archviz`，接着描述想要的画面。要修改底图时，把图片和指令一起发送。

**从白模出图**

> $mir-archviz 把这张白模渲染成江南雨后的图书馆。保留体量、开窗、机位和画幅，重点表现檐下的干燥地面与院子里的湿石板。直接出图。

**用第二张图定氛围**

> $mir-archviz 图一是我的方案，图二只参考晴天侧光和色调。保留图一的建筑、材料、场地和视角，不加雾。直接出图。

**只输出提示词**

> $mir-archviz 为海边美术馆写一条英文出图提示词。风刚停，天色将暗，入口有一盏灯。只给提示词。

## 安装到其他电脑

在已登录且能访问本私有仓库的环境中，可以请 Codex 执行下面的指令。

> $skill-installer 把 https://github.com/yijinqiu/mir-archviz 仓库根目录的技能安装到全局技能目录，名称为 mir-archviz。

也可以手动将 `SKILL.md`、`agents/` 和 `references/` 一起放到 `~/.codex/skills/mir-archviz/` 中。使用自定义 `CODEX_HOME` 时，改用该目录下的 `skills/mir-archviz/`。

实际生成和编辑图片需要当前环境有图像工具。对几何精度有要求时，请用原图核对轮廓、层数和开窗。

[技能规则](../SKILL.md) · [场景与提示词](../references/prompt-recipes.md) · [参考来源](../references/sources.md)
