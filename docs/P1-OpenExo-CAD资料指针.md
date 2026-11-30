# P1 · OpenExo 髋模块 CAD 资料包（指针）

> 2026-11-30 · 决策三十九「画面确认闸」配套：采购前先把整机画面看清楚。
> 重文件（CAD 32MB）不入 git，正本在 tank1 备份链：`volume/参考/OpenExo髋模块CAD/`。

## 1. 在哪里、有什么

| 文件 | 位置 | 内容 |
|---|---|---|
| HipBeltAssembly.zip + 解压目录 | volume/参考/OpenExo髋模块CAD/ | OpenExo 官方髋模块全套 SolidWorks（26 文件） |
| HipBOM.csv | 同上 | 官方物料表（含单价，美元，2023-09 口径） |

来源：OpenExo 官方 Wiki「Hip Device Files」页（wiki.theopenexo.org，Google Drive 分发，mini 经代理 127.0.0.1:7897 下载）。

## 2. CAD 文件 ↔ 子系统对照（整机解剖报告的实体化）

| OpenExo 文件 | 子系统 | 工艺 | BOM 单价 |
|---|---|---|---|
| hip_belt.SLDPRT | ①绑定·腰带基板 | 打印/成品腰带 | — |
| thighCuffFront/Back + cuffSliderTop/Bottom | ①绑定·大腿袖带+滑块 | 3D 打印 | $77.8/副 |
| adAbductionBlockHipSide/LegSide | ②骨架·髋/腿侧铝外展块 | 外协 CNC（uptivemfg） | $103.5×2 |
| carbonFiberStrut | ②骨架·碳纤立柱 | CF 管（rockwestcomposites） | $174（多件料） |
| hipAdapterInner/Outer + motorBracketSpacer + motorToStrutSupport | ②/④骨架·电机-立柱适配 | CF 板（mcmaster 8181K14） | $60.25/8件 |
| motorToStrut.SLDPRT | ④关节接口·电机安装座 | 3D 打印 | $1.8 |
| electronicsBox*（6 件：Body/BackPlate/BatteryCover/ControlPanel/StrainRelief×2） | ⑤⑥电控+电源·电子盒壳体 | 3D 打印 | — |
| AK60-6.SLDPRT | ③执行器模型（官方电机模型） | 购件 | $298.9 ×2 |
| Hip Belt Assembly.SLDASM | 总装配体 | — | — |

**注意**：BOM 里是**双侧髋**（电机×2、外展块×2）——我们 P1 单侧减半。

## 3. 怎么「亲眼看到」（三条路，由易到难）

1. **手机直接看**（零门槛）：官方 Wiki 图文 build guide，每步带照片/渲染：
   - 总览：https://wiki.theopenexo.org/hardware/hip-device
   - 机加工件装配（含 CAD 渲染图）：…/hip-device-build-guide/mechanical-assembly-for-hip-device/assembling-the-machined-components
   - 官方 YouTube 频道：UCs01gYbnnj-Mghkr-387LMg（有整机演示）
2. **Onshape 交互式 3D**（免费，浏览器，L2 已会用）：把 zip 直接拖进 Onshape「Import files」——Onshape 原生支持 SolidWorks 导入，装配体可直接旋转/爆炸/量尺寸。**这是给你的主推路径**。
3. **MBP 本地**：eDrawings（SolidWorks 免费查看器）打开 .SLDPRT/.SLDASM。

## 4. 状态与下一步

- ✅ CAD + BOM 落库（本日，代理下载绕 GFW）
- ⏳ 待办（画面确认闸内）：①用户 Onshape/手机看完结构 → 反馈要改哪里（尺寸适配/单侧化/打印替代机加工）→ AI 出改图方案；②确认后出「我们版」BOM（单侧+国内渠道价）→ 这才是下单清单
- 挂决策三十九：**看图确认之前不下单、不催下单**
