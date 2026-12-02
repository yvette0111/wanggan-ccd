---
name: wanggan-ccd
description: 「网感 · CCD 相机感」—— 让 AI 生成的人像像 2000 年代 CCD 卡片数码相机随手拍到的生活切片：有明暗、有投影、高光轻微过曝、数码噪点、白平衡偏色、背景清楚不虚化、构图略歪。从 447 张小红书/Pinterest「很有网感」的生活感人像统计和人工过图提炼，含 CCD 质感词、8 种真实光、构图与生活细节、场景库、生图/生视频提示词模板和翻车修正，生图（gpt-image、Seedream、Nano Banana 等）和生视频（Seedance 等）通用。当用户说「CCD / CCD 相机感 / 卡片机 / ccd 自拍 / 网感的图 / 生活感 / 日常感 / 小红书风随手拍 / 咖啡馆 / 镜子自拍 / 冬日红围巾 / 夜拍闪光 / 雪夜闪光 / 卡片机对镜自拍 / 车内随拍 / 生活 dump 九宫格 / 拼图四宫格 / 做一条有网感的视频」，或要把一张参考图转成 CCD 网感提示词时使用。不负责：选题与标题判断、配文文案、拆爆款视频、真实人物的脸复刻（一律不做，只出原创角色）。默认只出提示词，不自动生成、不花积分。也负责把出好的 CCD 静图转成 Live 图（小红书实况 / 公众号实况，见第 13 节），触发词：转 live 图、做成实况、实况照片、live photo、会动的照片。
---

# wanggan-ccd —— 网感 · CCD 相机感

目标：让生成的图和视频**像用 2000 年代的 CCD 卡片机随手拍到的生活切片**，不像广告、棚拍，也不像胶片写真或手机人像模式。网感的核心不是“好看”，是**真实、随意、有一个小细节让人想停下来**；CCD 相机感负责“真”：**有明暗、有投影、颜色略旧、背景清楚**。

数据来源：Pinterest 咖啡/甜品/冬日/自拍/街拍等相关推荐，共 447 张缩略图（236px，只用于统计和过图，原图版权归原作者，不随 skill 分发）。后来又补了 182 张夜拍闪光、卡片机自拍、车内随拍等参考，反复出现的拍法整理成 8.1 补充场景；第 5 节的统计仍只算最初的 447 张。

## 0. 两条硬线（先定，再写提示词）

1. **不复刻真人**：参考图里的人是真人（大量是博主、素人）。只借用**构图、光线、色调、道具、动作、氛围、拼图版式**，不写具体的人脸特征、不指名、不写“像某某博主”。人物一律用原创角色设定（发型、服装、年龄段自己定），并在提示词里写 `original character, not a real person`。
2. **不做搬运**：不把参考原图直接当成果交付；要么用本 skill 的语法重新生成，要么只作为内部参考。

## 1. 一句话风格定义

**一台老卡片机直出的随手照：一种光源打出清楚的明暗和投影，高光微微过曝，暗部真的暗；颜色略平略旧、带一点青或黄的偏色和细碎数码噪点；背景基本清楚、有路人和生活杂物；人在做一个小动作，构图有点歪。**

## 2. CCD 质感（每张都加）

| 特征 | 画面表现 | 提示词写法（英文） |
|---|---|---|
| 相机 | 老款卡片数码相机直出，不是单反、不是胶片 | shot on an early-2000s CCD compact digital camera, straight out of camera |
| 高光溢出 | 天空发白，亮衣服和皮肤高光轻微过曝 | slightly blown-out highlights, white sky |
| 动态范围窄 | 硬光下暗部很深，没有 HDR 那种全亮 | narrow dynamic range, deep shadows, no HDR |
| 白平衡偏 | 整体偏青冷或偏暖黄，不校正 | slightly off white balance with a cool cyan (or warm yellow) cast |
| 数码噪点 + 锐化 | 细碎数码噪点（不是胶片颗粒），边缘有轻微锐化感 | fine digital sensor noise, mild in-camera over-sharpening, JPEG look |
| 色彩 | 颜色略平、略旧，不是饱满的现代调色 | slightly flat, dated digital colors |
| 景深 | 卡片机景深深，背景基本是清楚的，**不要人像虚化** | deep depth of field, background mostly in focus, no portrait-mode bokeh |
| 构图 | 平视或略低，略歪，路人和街景杂物入镜 | casual eye-level framing, slightly tilted, passers-by and street clutter in frame |

**不要写**：film grain、cinematic、golden hour rim light（太像写真）、soft bokeh、shallow depth of field、phone-camera look（单独当质感词时）。统一换成上面的 CCD 质感。

## 3. 光（每张只选一种，写清哪里亮、哪里暗）

**光影要有明暗、有投影**才像真照片。AI 默认的均匀柔光是最大的假感来源。

| 光 | 画面特征 | 提示词写法（英文） |
|---|---|---|
| 正午硬光直晒（街拍首选） | 太阳直射，脸上有清楚的鼻影和发丝投影，眼睛微眯，地面影子很黑 | harsh midday sun, hard shadows on her face from her nose and hair, slight squint, dark shadows on the pavement |
| 海边/雪地过曝 | 环境大面积反光，整体偏白偏亮，脸也被提亮 | bright beach (or snow) glare, overall overexposed and washed out |
| 树影斑驳 | 阳光穿过树叶，脸和头发上有碎光斑，一半亮一半暗，发丝透光 | dappled sunlight through tree leaves, patches of light and shadow on her face and hair, backlit hair strands glowing |
| 窗边硬侧光 | 一侧脸亮、另一侧落进阴影，鼻影和下巴投影清楚 | hard sunlight from a side window, one side of the face lit and the other in shadow, visible nose and jaw shadows |
| 暖钨丝灯室内 | 背景偏暗，肤色和木头都偏橘，暗部很深 | warm tungsten indoor light, dim background, orange-tinted skin and wood, deep shadows |
| 车内白天光 | 车窗进光，顶部亮，座椅和内饰入镜 | daylight through car windows, bright from above, car seats and interior in frame |
| 阴天/白墙平光 | 偏冷灰，阴影很淡，像床上或白墙前随手拍 | flat overcast light, cool grey tone, soft faint shadows, plain white wall or bedsheets |
| 夜间闪光灯 | 正面直打，脸偏白，背景杂乱发暗，有硬阴影贴在身后 | direct on-camera flash at night, slightly overexposed face, cluttered dark background, hard shadow behind her |

规则：
- **必须有阴影**：写清阴影落在哪（半边脸、鼻侧、下巴下、头发投在脖子上）。不要写 soft even lighting / studio lighting / beauty lighting。
- 一张图只用一种光源，别同时写窗光 + 补光 + 轮廓光。
- 暗部可以真的暗，高光可以轻微过曝，别要求「细节全保留」。
- 阴天平光只在明确要「床上 / 白墙随手拍」时用，其余默认选有投影的光。

## 4. 构图与生活细节

| 维度 | CCD 网感做法 | 反例（显得是广告/AI 棚拍/写真） |
|---|---|---|
| 构图 | 平视或略低、略歪、留白少；斜 45° 俯拍桌面、镜子框、门窗框切入；**拼图版式常见**（2–4 格同一人或同一桌面） | 正中居中、三分构图过满、全身打光 |
| 色调 | 竖拍、偏暖或偏青的单一偏色、低饱和、颜色略旧；冬日局部红格纹；一张图只锁一个主色 | 糖果色堆满、饱满的现代调色 |
| 质感 | 数码噪点、轻微锐化、高光微溢；细节不完美（碎发、杯口油渍、杂物入镜） | 磨皮过度、塑料感、完美对称、胶片颗粒 |
| 背景 | 基本清楚：路人、街景、椅背上的衣服、梳妆台瓶子都看得见 | 奶油般的人像虚化、空无一物的背景 |
| 叙事细节 | 一个“正在发生的小动作”：舀蛋糕、咬一口、吹热饮、抱玩偶、看手机屏幕；桌上有半杯饮料、手机 | 人物只是摆拍看镜头 |

**一张图只保留 1 个主动作 + 1 个生活道具 + 1 个光源。** 三者多了就“摆拍感”。

**三个真实信号**（实测最像真照片，尤其对镜拍）：**手机入镜 + 背景有生活杂物 + 视线不看镜头**（看手机屏幕、看手里的东西、看画外）。和 CCD 质感叠加效果最好。

## 5. 参考图统计（447 张）

| 指标 | 结果 | 对提示词的含义 |
|---|---|---|
| 竖构图（高>宽×1.1） | 78% | 默认写竖版 3:4 或 9:16 |
| 整体偏暖（R>B） | 96% | 默认暖黄偏色，青冷偏色作为特例（阴天、雪地、车内） |
| 亮度中位数 | 0.49（10 分位 0.36，90 分位 0.63） | 中等偏亮，别写成“暗调大片” |
| 饱和度中位数 | 0.26（偏低） | 写“低饱和、颜色略旧”，别写“高饱和糖果色” |
| 暗部很多（亮度<0.35） | 8% | 夜拍闪光是少数，可以做，别当主风格 |

## 6. 高频母题

**道具（按出现频率）**：甜品/蛋糕（草莓奶油、千层、提拉米苏最多）、奶茶/拿铁/冰饮、毛绒玩偶（小熊、狗、兔子）、薯片/小零食、花束/干花、复古书本、手机、小包/链条包。

**场景**：咖啡馆/烘焙店（木桌、复古吊灯、手写菜单）、镜子自拍（卧室、梳妆台）、街头（橱窗、夜市）、冬季雪景与红格纹、秋天落叶、绿植庭院、粉色/奶油色室内、车内。

**服装与配饰**：奶白针织、毛绒外套、格纹短裙、蝴蝶结、蕾丝、贝雷帽、红围巾、毛线帽。

**发型**：长卷发、空气刘海、低马尾/双麻花辫、黑长直、浅色半披发。（只写角色设定，不写具体真人特征。）

## 7. 版式与拼图

- **四宫格/多格拼图**：同一角色或同一桌面的 2–4 个瞬间（吃前、吃中、吃后；不同角度）。生图时可直接写“2×2 四宫格拼图，同一原创角色，四个小动作，统一 CCD 质感和同一种光”，或分开生单张再拼。
- **近景“咬一口”**：近距离、手里拿着食物对着镜头，卡片机微距感，背景仍大致看得清；网感高频动作，适合做系列。
- **镜子自拍**：镜前半身，手机挡住半张脸或露出一只手，背景是卧室或梳妆台，杂物入镜。

## 8. 场景库（可直接换人物，每条已配好光）

- **咖啡馆/甜品桌**：木桌，蛋糕或松饼半块，奶茶/拿铁，**窗边硬侧光**在桌面和半边脸上投出清楚的影子，人物用勺子舀起一口，斜 45° 俯拍，背景咖啡馆墙面和其他客人看得见。
- **冬日红围巾**：圣诞红格纹围巾/毛帽，雪夜或暖黄灯串，**夜间闪光灯直打**，脸偏白、背后有硬阴影，人物半脸埋在围巾里看镜头。
- **镜子/梳妆台**：镜前半身，手机挡住半张脸或只露一只手，桌上小瓶子、香水、化妆刷，椅背上搭着衣服，地面有点乱；**侧窗自然光**，视线看手机屏幕而不是镜头。（最像真照片的一套）
- **咖啡店角落**：墙面手写菜单、复古吊灯，**暖钨丝灯**，肤色和木头偏橘、暗部很深，人物侧坐，桌上拿铁拉花，背景清楚。
- **毛绒玩偶陪伴**：人物抱着小熊或小狗坐在床边或沙发，**阴天白墙平光**偏冷灰（或夜里闪光直打），奶油白床品，玩偶入镜。
- **秋日落叶**：落叶堆里侧躺或半坐，**树影斑驳**，脸和头发上有碎光斑，围巾或针织衫，数码噪点。
- **正午街拍**：橱窗或斑马线前，**正午硬光直晒**，鼻影和发丝投影清楚、眼睛微眯、地面影子很黑，路人和招牌入镜，构图略歪。
- **夜拍闪光**：暗背景，闪光灯直打，皮肤偏白、背景发黑杂乱，手里拿一个小物件（一支花、一张卡片）。

### 8.1 补充场景（后来又补的 182 张参考里反复出现的拍法，每条已配好光，光的写法见第 3 节）

**冬日 / 节日**
- **圣诞树前**：客厅圣诞树挂满灯，红毛衣或圣诞帽，盘腿坐在地毯上或蹲在树前，地上有拆开的礼物纸和丝带，旁边有壁炉或蜡烛；**暖钨丝灯 + 树上的串灯**，暗部深。
- **姜饼屋 / 圣诞餐桌**：餐桌上做姜饼屋或摆圣诞蛋糕，穿红衣服，抬眼看镜头；**夜间闪光灯直打**，背景厨房杂物入镜。
- **雪夜闪光**：夜里下雪，闪光灯把空中的雪花打成一颗颗白点，黑夹克或白大衣，仰头伸手接雪，或朝镜头跳起来；**夜间闪光灯**。
- **雪地躺 / 堆雪人**：白天躺在雪地里俯拍，围巾和头发散开；或蹲在刚堆好的小雪人旁边、把小雪人放在头顶；**雪地过曝**，偏青冷。
- **闺蜜雪景**：两三个原创角色戴同款红围巾或白毛帽，打雪仗、并排躺在雪地里、互相撒雪；**雪地过曝**或**夜间闪光灯**。
- **滑冰场 / 圣诞市集远景**：人很小，串灯和人群占画面大半，适合做组图里交代环境的一张；**夜里暖灯**，不用闪光。

**卡片机对镜自拍**
- 卧室落地镜、浴室镜、电梯镜、铁艺圆镜都行；手里的银色或粉色卡片机挡住半张脸或下巴；**闪光灯打在镜子上变成一团白光斑**是标志。穿吊带、针织或白 T，背景有床、化妆台或浴室瓶罐；**夜间闪光灯直打镜子**，或**暖钨丝灯**。

**车内随拍**
- 副驾驶侧坐、手拿饮料；从车窗探头或趴在车窗上；后视镜里只露半张脸；从天窗伸手；后座两人贴脸合照；**车内白天光**（车窗进光，顶部亮），夜里后座用**闪光灯**打亮。

**夜街闪光**
- 斑马线中间回头、靠着电线杆或邮筒、蹲在路边、坐在台阶上；皮衣、墨镜、短裙；背景车灯可以拉出光轨，人物轻微动态模糊（只有边缘糊，脸要清楚）；**夜间闪光灯直打**。
- **闺蜜贴脸 / 派对**：酒吧或车里两三个人贴脸大笑，闪光把脸打白、背景发黑。

**宠物 / 玩偶 × 闪光**
- 猫趴在彩色沙发或地毯上被闪光打亮（红地毯 + 圣诞串灯很有节日感）；抱着小熊对镜自拍、小熊手里拿着小相机；小熊坐在车里或戴着生日帽；**闪光灯直打**或**阴天平光**。

**蝴蝶结造型**
- 背影特写：半扎发绑大蝴蝶结，或满头细丝带，在花园、湖边野餐、夜里樱花下；或红开衫、眨眼、白蝴蝶结的正脸近景；**白天平光**或**夜间闪光灯**。

**拼图版式**
- **同人双格 / 三格**：同一个角色连拍两三张上下拼（对镜自拍、雪地、车内都常见），每格动作只差一点点。
- **生活 dump 九宫格**：一天里的 6–12 个小瞬间拼成一张（饮料、手、街景、朋友、自拍），统一暖色或统一绿调。建议分开出单张再拼（见第 7 节）。

## 9. 生图提示词模板

### 9.1 英文骨架（推荐，多数模型英文更稳）

```
Deliverable: single vertical 3:4 candid photo, shot on an early-2000s CCD compact digital camera, straight out of camera.
Identity: original character, not a real person — [年龄段 + 发型 + 服装；有参考图就写参考图管脸和造型]
Styling: [造型]
Scene: [场景 + 一个动作 + 路人/杂物]
Light: [从第 3 节选一种，写清亮部和投影]
CCD look: slightly blown-out highlights, narrow dynamic range, [cool cyan / warm yellow] white balance cast, fine digital noise, mild over-sharpening, flat dated colors, deep depth of field with no portrait bokeh, slightly tilted casual framing.
Keep: real skin texture, no retouching, still beautiful; no text, no date stamp, no watermark.
```

### 9.2 中文骨架

```
[版式：单张竖构图 3:4 / 2×2 四宫格 / 斜 45 度俯拍桌面]，2000 年代 CCD 卡片数码相机直出的随手照，
[主体：原创角色，年龄段+发型+服装]，[正在做的一个小动作]，[场景+一个生活道具+背景里的路人或杂物]，
[光：从第 3 节选一种，写清哪里亮、阴影落在哪]，
[CCD 质感：高光轻微过曝、暗部很深、白平衡偏{暖黄/青冷}、细碎数码噪点、轻微锐化、颜色略平略旧、背景清楚不虚化、构图略歪]，
不要：磨皮、棚拍、均匀柔光、人像虚化、胶片颗粒、电影感调色、文字水印、日期戳、多余主体
```

### 9.3 示例（原创角色，可直接用）

> Deliverable: single vertical 3:4 candid photo, shot on an early-2000s CCD compact digital camera, straight out of camera. An original character, not a real person: a young woman with bangs and long wavy hair, cream knit sweater, sitting at a wooden café table, scooping a bite of strawberry cream cake with a spoon, half a glass of milk tea and a phone on the table, other customers and a handwritten menu wall visible behind her. Hard sunlight from a side window, one side of her face lit and the other in shadow, the spoon and cup casting sharp shadows on the table. CCD look: slightly blown-out highlights, narrow dynamic range, warm yellow white balance cast, fine digital noise, mild over-sharpening, flat dated colors, deep depth of field with no portrait bokeh, slightly tilted casual framing. Real skin texture, no retouching, still beautiful; no text, no date stamp, no watermark.

四宫格示例：
> 2×2 grid, four candid snapshots of the same original character at a café table eating a slice of cake in sequence, all shot on an early-2000s CCD compact digital camera, the same hard side-window light with clear shadows in every frame, warm yellow cast, fine digital noise, flat dated colors, background in focus, no retouching, no text, no date stamp, no watermark.

## 10. 生视频提示词模板（Seedance 等）

视频的关键是**微动作 + 手持感**，别给大位移，否则会崩脸或变棚拍。

```
[画面质感：像 2000 年代 CCD 卡片机录的小视频，高光微溢、数码噪点、白平衡偏{暖黄/青冷}、背景清楚]，
[开场 0-1s：构图与光线同生图，写清投影]，[动作 1-3s：一个小动作，如舀起一口、咬一口、抱着玩偶抬眼]，
[镜头：手持轻微晃动 / 慢推 / 固定机位；不做大幅平移或旋转]，
[收尾 3-5s：看向镜头或视线移开，停在一个生活瞬间]，
[音效/环境：咖啡店背景音、勺子碰杯、窗外雨声]，
不要：跳切、快速转身、脸部大特写变形、电影感调色、文字字幕
```

时长建议：**单条 5–8 秒，一条只讲一个动作**。超过 8 秒就拆成两条镜头再剪。

视频里的“网感”来自**不完美的手持感**和**一次小失误**（勺子没舀稳、头发被风吹一下），不要刻意完美。

## 11. 常见翻车与修正

| 现象 | 原因 | 修正 |
|---|---|---|
| 像广告/棚拍 | 光线太均匀、主体居中 | 换成第 3 节的单一硬光，写清阴影落点；主体偏到 1/3 处、构图略歪 |
| 像胶片写真/电影 | 写了 film grain、cinematic、golden hour | 全部删掉，换成 CCD 质感那一行 |
| 背景糊成奶油 | 写了 bokeh / shallow depth of field，或模型默认人像模式 | 写 deep depth of field, background mostly in focus, no portrait-mode bokeh |
| 像 AI 塑料脸 | 磨皮词写太多、特写太近 | 删掉“完美皮肤”，改中景，加 real skin texture, no retouching, fine digital noise |
| 太干净、像现代手机 HDR | 没写动态范围和偏色 | 加 narrow dynamic range, slightly blown-out highlights, off white balance |
| 颜色太艳、像糖果广告 | 写了“鲜艳/饱和” | 改成 flat dated colors、低饱和 |
| 出现日期戳 | 模型把“老数码相机”联想成日期水印 | 写 no date stamp |
| 动作僵硬 | 动作描述太复杂 | 一条只留一个动作 |
| 拼图每格人不一样 | 没锁角色 | 写“同一原创角色”，并固定发型与服装 |
| 人物像某个真人 | 描述里带了真人特征 | 删掉所有具体脸部描述，只写原创角色设定 |

## 12. 使用流程

0. **先问发到哪个平台**（小红书 / Instagram / 两边都发）和发成什么（图文、轮播、实况、Reels/视频），按第 14 节定画幅和像素；用户没说就问一句，不要默认。
1. 先问清：做图还是做视频、用哪个版式（单张/四宫格/视频）、用哪个场景（第 8 节）、人物设定（若无，给 2 个原创设定让用户选）。
2. 按第 9 或第 10 节写提示词（英文骨架为主，附中文意思）。
3. 给用户看最终提示词，**不直接生成**（生成要花积分，等用户明确同意）。
4. 生成后按第 11 节的表对照修正，每次只改一个变量。

## 13. 转 Live 图（小红书实况 / 公众号实况）

把已经出好的 CCD 静图做成 iPhone Live 图：按住会动、松手回到这张照片。配对工具用开源的 [makelive](https://github.com/RhetTbull/makelive)（写入苹果 Live 图需要的配对信息，并打包成 `.pvt`）。

### 13.1 哪些图适合做 Live

画面里要有**一个会自然动的东西**：热饮冒热气、雪花飘落、仙女棒火花、风吹头发和围巾、圣诞灯串闪烁、勺子舀起一口、眨眼或笑出来。没有会动元素的图（纯摆拍、静物桌面）做成 Live 意义不大。

### 13.2 流程

| 步骤 | 做法 | 花积分吗 |
|---|---|---|
| 1 选图 | 挑脸最像、构图最稳的一张静图 | 不花 |
| 2 图生视频 | 这张图当**首帧（first frame）**，生成 5 秒小动作视频（见 13.3）；生成前先报价，等用户明确同意 | 花 |
| 3 统一尺寸和时长 | 封面图和视频都转成 **1080×1440（3:4）**；视频剪到 **5 秒（小红书）** 或 **3 秒（公众号）**，30fps、H.264、yuv420p、静音 | 不花（本机 ffmpeg） |
| 4 打包 | 用 makelive 把「封面 JPG + MOV」打包成一个 `.pvt` | 不花 |
| 5 自检 | `ffprobe` 看尺寸和时长；抽 9–15 帧拼一张联络表，看脸有没有变、有没有闪帧 | 不花 |
| 6 发布 | Finder 里只选 `.pvt` 这**一个**文件隔空投送到 iPhone → 相册里长按能动 → 在小红书 App 选「实况」发布 | — |

### 13.3 图生视频 prompt（CCD 版）

- 模型：任意支持「首帧」的视频模型（Wan、Seedance、可灵等）。单镜头小动作选便宜的即可；先用低分辨率试，要发布再升 720p。
- 写法：只写**从这张图开始发生了什么**，不重复描述静图内容。

```
Start exactly from the first frame. Keep her face, hair, outfit, framing and the early-2000s CCD camera look (digital noise, flat dated colors, warm/cyan cast) unchanged.
Motion (5 seconds, one small action only): [steam slowly rising from the cup / snowflakes drifting down / sparkler sparks crackling / a light breeze moving a few strands of hair and the scarf / fairy lights twinkling]; she [blinks once and her smile widens slightly / lifts the fork a little closer].
Camera: handheld, very slight natural shake, no zoom, no pan, no cuts.
No new people, no text, no music.
```

- 硬规矩：**脸不能转大角度、不能大笑大动作**（视频模型一动脸就容易换人）；一条只做一个小动作；不要运镜。
- 生成后先看脸：和静图比，像不像没变才往下做。

### 13.4 本机命令（macOS，需要 ffmpeg 和 uv）

```bash
# 封面：静图放大到 1080x1440
ffmpeg -y -i STILL.png -vf "scale=1080:1440:flags=lanczos" -q:v 2 IMG_LIVE.JPG
# 视频：统一 3:4、30fps、H.264、静音，小红书剪 5 秒（公众号改 -t 3）
ffmpeg -y -i GEN.mp4 -t 5 -vf "scale=1080:1440:force_original_aspect_ratio=increase,crop=1080:1440,fps=30" -an -c:v libx264 -pix_fmt yuv420p -movflags +faststart IMG_LIVE.MOV
# 打包成 .pvt（没有 uvx 时把 uvx 换成 uv tool run）
uvx --from 'makelive==0.7.0' python -c "from makelive import save_live_photo_pair_as_pvt as s; print(s('IMG_LIVE.JPG', 'IMG_LIVE.MOV'))"
# 自检
ffprobe -v error -show_entries stream=width,height,r_frame_rate -show_entries format=duration -of default=noprint_wrappers=1 IMG_LIVE.MOV
```

- 封面默认用**原静图**（最清楚）。如果按住播放时开头或结尾有明显跳变，改用视频里的一帧当封面：`ffmpeg -ss 0 -i IMG_LIVE.MOV -frames:v 1 -q:v 2 IMG_LIVE.JPG`，再重新打包。
- 小红书和公众号都要时，分别出 `IMG_xxx_XHS_5S_LIVE.*` 和 `IMG_xxx_WECHAT_3S_LIVE.*`。

### 13.5 常见坑

- **JPG 和 MOV 分开隔空投送，iPhone 会变成两个文件**：一定只投 `.pvt`。
- **只能从 iPhone App 发**：电脑网页上传认不出 `.pvt`。
- 导入后不动：检查时长没超（小红书 5 秒、公众号 3 秒）、H.264 + yuv420p、封面和视频同为 1080×1440，再用 makelive 重新打包。
- 用不了 iPhone 隔空投送时，退一步导出循环 GIF 或无声短视频。

## 14. 按发布平台定尺寸（**每次用之前先问发哪儿**）

开始写提示词前先问一句：「这组发小红书、Instagram，还是两边都发？发图文、轮播、实况还是 Reels？」再按下表定画幅。生成时把 ratio 设成对应比例；模型不支持某个比例时，出 3:4 再本机裁。

| 平台 | 发成什么 | 画幅 | 交付像素 | 注意 |
|---|---|---|---|---|
| 小红书 | 图文笔记（封面 + 内页） | **3:4** | 1080×1440 | 一组图统一比例；封面缩小后标题和脸要看得清 |
| 小红书 | 实况图 | **3:4** | 1080×1440，≤5 秒 | 按第 13 节做 `.pvt`，只能从 iPhone App 发；时长上限以发布页实测为准 |
| 小红书 | 视频 | 9:16（或 3:4） | 1080×1920 | 竖屏全屏；字幕和脸放画面中间 |
| Instagram | 帖子 / 轮播 | **3:4** 或 **4:5** | 1080×1440 或 1080×1350 | 主页网格现在按 3:4 显示，发 3:4 不会被网格裁；4:5 是最稳的通用尺寸。**轮播所有图必须同一比例**（第一张决定） |
| Instagram | Reels / Stories | **9:16** | 1080×1920 | 上下各留约 250px 安全区（会被按钮和文字挡住），脸放中间偏上 |
| Instagram | 想要“会动的照片” | 9:16 或 4:5 | 视频 | **IG 不播 iPhone Live 图**（上传后只剩静图），用第 13 节同一段 MOV 导出 MP4，发 Reel 或塞进轮播；网页版发 Reels 时文件尽量小于 10MB、裁剪选「原版」 |

**两边都发时**：
- 静图按 **3:4** 出，小红书原图直接用；IG 用 3:4 原图，或中心裁成 4:5：`ffmpeg -y -i IN.png -vf "crop=iw:iw*5/4" OUT_4x5.png`（1080×1440 → 1080×1350，上下各裁 45px）。构图时头顶和脚下各留一点空，裁了也不切到头。
- Reels/Stories 要 9:16 时**单独出图**，不要从 3:4 硬裁（会裁掉太多）。
- 交付文件名带平台：`xxx_XHS_3x4.png`、`xxx_IG_4x5.png`、`xxx_IG_9x16.png`。

尺寸依据：2026 年多家第三方尺寸指南（非平台官方规范）；平台规则会变，发布前以 App 发布页为准。
