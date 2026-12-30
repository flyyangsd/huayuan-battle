# 资料与授权

## 美术

V3 的四种县城铺装由项目[生成器](tools/make-paving.py)制成。[Brushed Concrete 2](https://polyhaven.com/a/brushed_concrete_2)（Dario Barresi、Dimitrios Savva）提供高频孔隙，[Ganges River Pebbles](https://polyhaven.com/a/ganges_river_pebbles)（Amal Kumar）提供嵌石色样。两项来源遵循 [Poly Haven CC0](https://polyhaven.com/license)。[清单](docs/paving-surfaces.json)记录原料与输出。回纹砖依据校友近照重新绘制，实景照片不进入运行包。

独立材质图鉴 v3 的 20 组天气预设由本项目 [生成脚本](tools/make-weather.py) 制作，来源与校验见 [天气贴图记录](docs/weather-surfaces.json)。复用的 4 张天气小图来自同一批输出。

独立材质图鉴 v2 增加了 46 组 [Poly Haven CC0](https://polyhaven.com/license) 扫描，详见 [来源与哈希](docs/extended-scans.json)。另有 51 组 [项目程序材质](docs/crafted-surfaces.json)，其中旧报纸为虚构排版，生成时使用本机宋体，未分发字体文件。详见 [材质库说明](docs/材质库.md)。

所有运行时资源均随本工程提供。旧作沿用资源与 SHA-256 见 [docs/assets.json](docs/assets.json)。新增 12 组扫描均按 [Poly Haven CC0](https://polyhaven.com/license) 使用，作者、物理尺寸、下载地址、两档处理与 SHA-256 见 [docs/surfaces-sources.json](docs/surfaces-sources.json)。另有随 JavaScript 编译的 architecture.json 和 period-parts.json 构件，来源为旧作的 Blender 网格。

- 旧作《放学后》自制 Blender 模型。campus-fixtures.glb 包含风扇、音箱和喇叭。chen-porcelain.glb 包含碗、茶杯和辣椒罐。gallery.json 来自 architecture.json 中的一段外廊。沿用用户原工程的自制内容，不将自制模型声明为公有领域。
- [Poly Haven 资源许可 CC0](https://polyhaven.com/license)。沿用旧工程离线处理后的 [Terrazzo Tiles](https://polyhaven.com/a/terrazzo_tiles)、[White Plaster 02](https://polyhaven.com/a/white_plaster_02)、[Concrete Floor Worn 001](https://polyhaven.com/a/concrete_floor_worn_001)、[Asphalt 02](https://polyhaven.com/a/asphalt_02)、[Plywood](https://polyhaven.com/a/plywood) 和 [Kloppenheim 06 Pure Sky](https://polyhaven.com/a/kloppenheim_06_puresky)。餐桌 grain 和 patina 都是旧工程以 Plywood 为基础处理的台面纹理。
- 植被图集来源为 Rob Tuytel 与 Rico Cilliers 的 [Island Tree 01](https://polyhaven.com/a/island_tree_01)、[Fern 02](https://polyhaven.com/a/fern_02)、[Weed Plant 02](https://polyhaven.com/a/weed_plant_02) 和 [Grass Medium 01](https://polyhaven.com/a/grass_medium_01)。树皮为 Charlotte Baglioni 的 [Chinese Hackberry Bark](https://polyhaven.com/a/chinese_hackberry_bark)。河岸为 Rico Cilliers 的 [Lichen Rock](https://polyhaven.com/a/lichen_rock) 与 eye-candy.xyz 的 [Forest Floor](https://polyhaven.com/a/forest_floor)。均采用 Poly Haven CC0 素材。
- 一中、二中、老花园站和列车取自用户旧作《放学后》的场景生成代码。门窗、课桌、楼梯、树木、球架、站房与陈设由网格、实例和程序纹理组成。题诗石沿用旧作 bake-poem.mjs 生成的书法遮罩，页岩纹理由 bake-river-stone.mjs 生成，校园光照来自 school-bake.mjs。未将旧作剧情或小游戏作为运行依赖。
- 旧作的墙面风化纹理使用 Poly Haven 的 [Peeling Painted Wall](https://polyhaven.com/a/peeling_painted_wall) 和 [Cracked Concrete Wall](https://polyhaven.com/a/cracked_concrete_wall)。瓷砖使用 ambientCG 的 [Tiles133B](https://ambientcg.com/view?id=Tiles133B)，按 [CC0](https://docs.ambientcg.com/license/) 使用。叶片与树皮法线同上方植被来源。
- Three.js 0.180.0 采用 MIT 许可，见 THREE-LICENSE.txt。

## 路网和图像参考

- 路网和水系依据花园镇 v0.2 规划图手工简化。基础数据 © [OpenStreetMap 贡献者](https://www.openstreetmap.org/copyright)，[ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)。基于上述数据的概化路线随项目附在 src/world/layout.ts。原始路网与派生地理数据保留 ODbL 许可。游戏美术与虚构山路另计。
- 罗马街参考 [Esri World Imagery Wayback 2016 年归档](https://www.arcgis.com/home/item.html?id=9563e36b0527473797dcc8397e292b2e)。一中西侧路段的档案元数据为 DigitalGlobe WV02，2011-03-17。只用它核对相对位置，未在游戏内分发卫星图、商户资料、照片或视频。
- 一中旧门和楼顶标语参考旧项目的两校核对记录。参考 [一中校景](https://baike.baidu.com/item/孝昌县第一高级中学/6904632)、[2013 年校友照片](https://tieba.baidu.com/p/2487254910)、[二中校景](https://baike.baidu.com/item/孝昌县第二高级中学/62099793) 与 [花园站沿革](https://www.xgnews.cn/p/289546.html)。一中内院布局沿用老工程依据后期航拍、用户提供的影像和校友记忆建立的模型。楼层、房间功能和两校年代归属有推断，影像未作为游戏贴图分发。二中朝向、站前建筑和楼间距保留游戏调整，不能据此推断 2004 年实际尺寸或历史站名牌样式。

## 公共模型图鉴 V1

- 旧作资产的来源是用户项目《放学后》。按原始文件指纹、函数、行段与构件选取条件追踪，见 [源文件盘点](docs/models/legacy-inventory.json) 和 [模型清单](docs/models/资产清单.csv)。旧项目授权范围限本工程复用，未经重新核查不得作为公共下载素材重新分发。
- [Poly Haven 模型](https://polyhaven.com/models) 使用 [CC0 1.0](https://polyhaven.com/license)。逐个作者、原始页面、下载地址与输入校验值均见 [来源登记](docs/models/polyhaven.json)。有些为套装选取、原点调整或尺度校正。模型许可不构成当地年代背书或商标授权。
- 新增 Blender 工坊模型和四组 V3 扩展材质由本项目离线生成。[原创模型](docs/models/local.json) 仅作本工程使用。Three.js 使用 MIT 许可，详见 THREE-LICENSE.txt。离线 LOD 构建使用 [meshoptimizer](https://github.com/zeux/meshoptimizer) 0.22，MIT，未在运行时打包。
- 预览光照使用 Poly Haven 的 [Kloppenheim 06 Pure Sky](https://polyhaven.com/a/kloppenheim_06_puresky)，CC0 1.0。材质的来源登记仍沿用 V3 各清单。
- 画面观察参考 [《夜归》仓库自述及游戏截图](https://github.com/tlyin123/yegui-201/blob/main/README.md)，未引入其模型、纹理、截图或代码。

## B.2 街景与交通

- 直接使用 V1 的 Poly Haven 资产 [空调外机](https://polyhaven.com/a/exterior_aircon_unit)（Monsta3D）、[店面卷帘门](https://polyhaven.com/a/rollershutter_door)（MP）、[供水井盖](https://polyhaven.com/a/water_manhole_cover)（Raunox）。三者均为 [CC0 1.0](https://polyhaven.com/license)。运行副本使用原网格、LOD 索引与按槽转换的 WebP，原件留在库内。
- 自行车、棚、汽水车、挑篷、凸窗、阳台和电动车沿用《放学后》的项目资产。摩托、骑手、热食摊、店面、门牌图集和杆上台架由本工程生成。沿街布置是风貌示意。视频仅用来观察现状，未打包影像、音轨、商标图形、实景照片或个人建议。
