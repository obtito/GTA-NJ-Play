# 资产署名(ATTRIBUTION)— GTA-NJ

本项目(南京城市)以程序化生成为主,少量外部资产按其许可证署名如下。

| 资产 | 来源 | 许可证 | 署名 |
|---|---|---|---|
| `assets/cars/*.glb`（含内嵌贴图）(8 台车:sedan/taxi/suv/van/police/hatchback-sports/truck/race) | [Kenney Car Kit](https://kenney.nl/assets/car-kit),经 [shorepine/kenney](https://github.com/shorepine/kenney) 镜像 | **CC0 1.0** | 无需署名,仍致谢 Kenney |
| `assets/textures/rough_concrete_diff_2k.jpg` / `rough_concrete_nor_gl_2k.jpg` / `rough_concrete_rough_2k.jpg` | [Poly Haven](https://polyhaven.com/a/rough_concrete) | **CC0** | 无需署名 |
| `vendor/three.module.js` 等 | three.js r160 | MIT | Copyright © 2010-2024 three.js authors |
| `vendor/GLTFLoader.js` / `DRACOLoader.js` / `utils/BufferGeometryUtils.js` | three.js r160 examples(vendor 本地化,index.html importmap `three/addons/` → `./vendor/`) | MIT | 同上 |
| Draco 解码器 `assets/draco/gltf/`(`draco_decoder.wasm` + `draco_wasm_wrapper.js`) | google/draco | Apache-2.0 | Copyright © 2017 Google Draco Authors |
| `data/metro-3d.json`(南京地铁线网几何:15 线/263 站坐标与轨道折线) | 车站坐标与轨道几何 © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright),经 [AFAP/nanjing-metro](https://github.com/AFAP/nanjing-metro) 整理(MIT);本项目仅取几何,不使用其站点文字资料 | **ODbL**(几何衍生数据) | 南京地铁线网几何:© OpenStreetMap contributors(ODbL),经 AFAP/nanjing-metro 整理(MIT) |
| `assets/props/*.glb`(街景道具 8 件:`trafficlight_A` / `bench` / `dumpster` / `firehydrant` / `trash_A` / `trash_B` / `bush` / `box_A`) | [KayKit City Builder Bits 1.0](https://github.com/KayKit-Game-Assets/KayKit-City-Builder-Bits-1.0) by Kay Lousberg,取 `Assets/gltf/` 对应 `.gltf+.bin` + `citybits_texture.png` 单图集,经 gltf-transform 转 GLB(内嵌图集)并 Draco 压缩 | **CC0 1.0** | 无需署名,仍致谢 Kay Lousberg / KayKit |
| `明孝陵神道`(明孝陵神道石像生:六兽 + 翁仲程序化造型) | 构造法移植自 [hafewa/chinese-ancient-architecture-sandbox](https://github.com/hafewa/chinese-ancient-architecture-sandbox) `src/Decorations.js` 的 `createStoneLion`(须弥座三层 + 复合原语造型),按本项目尺度体系重写并扩展为六兽体系 | **MIT** | Copyright © hafewa;保留本表即视为署名 |
| `assets/spiritway/winged-guardian.glb`(跪翼守门神兽,北齐 550-577,北响堂山中窟,F1916.345,神道麒麟位) | [Smithsonian 3D Open Access](https://3d.si.edu/object/3d/3d_package:0dc68216-3651-44c7-99cf-18e5d4d1eb9f)(Freer|Sackler 藏品扫描),取 100k 面 Draco GLB 档 | **CC0**(Smithsonian Open Access,公有领域) | 无需署名,仍致谢 Smithsonian DPO |
| `assets/spiritway/lion-pair.glb`(守狮对:踏球雄 + 抚崽雌,神道立狮位) | [3dassets.dev Imperial China](https://3dassets.dev/) 「Guardian Lion Pair」(id 36211) | **CC0** | 无需署名 |
| `assets/spiritway/incense-burner.glb`(石香炉,享殿台基) | [3dassets.dev Imperial China](https://3dassets.dev/) 「Stone Incense Burner」(id 36190) | **CC0** | 无需署名 |
| `assets/spiritway/balustrade.glb`(石栏杆段,享殿台基缘) | [3dassets.dev Imperial China](https://3dassets.dev/) 「Stone Balustrade Run」(id 36174) | **CC0** | 无需署名 |
| `assets/spiritway/arch-bridge.glb`(御河桥·石拱桥,明孝陵金水河) | [3dassets.dev Imperial China](https://3dassets.dev/) 「Arched Stone Bridge」(id 36169) | **CC0** | 无需署名 |

## 建筑轮廓与衍生数据

| 文件 | 数据来源和加工 | 署名与许可 |
| --- | --- | --- |
| `data/pilot-buildings.json` | [Overture Maps Foundation](https://overturemaps.org/) buildings 2026-12-16.0 的两个试点片区。经裁选和简化，补入本地 OSM 层高并估算缺失楼高。 | 3,384 条来自 [East Asian Buildings](https://doi.org/10.5281/zenodo.8174931)（Zenodo，v2024-11-01，[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)），1,236 条来自 [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright)（[ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)）。原始来源统计保存在文件的 `stats.sources` 中。 |

## 中山路单人人物样板

`assets/people/lin.glb` 是为本项目组装的虚构成年行人。模型只在 [人物模式](../zhongshan.html?person=1) 按需加载，导出文件内含衣装与贴图。

- [MakeHuman 主仓库的数据授权说明](https://github.com/makehumancommunity/makehuman/blob/master/LICENSE.md) 与 [固定版本的 data 目录](https://github.com/makehumancommunity/makehuman/tree/a8bc2d54ff0ac92e78ff71431b1023eda42bf482/makehuman/data)。取 HM08 基础几何、asian-female-young 体型参数、默认骨架与权重、high-poly 眼球几何，使用资产的 CC0 授权。未复制上游程序。
- [MakeHuman 系统资产说明](https://github.com/makehumancommunity/makehuman-static-website/blob/master/content/Assets/AssetPacks/makehuman_system_assets.md) 与 [官方 CC0 素材压缩包](https://files.makehumancommunity.org/asset_packs/makehuman_system_assets/makehuman_system_assets_cc0.zip)。选用 young_asian_female、ponytail01、eyebrow002、eyelashes02、brown_eye、female_casualsuit01 和 shoes01。素材头部署名为 © 2020 Data Collection AB、Joel Palmius、Jonas Hauquier。感谢 MakeHuman 社区贡献者。

## 中山路样板与街段行人的真人动捕

[步态对比](../zhongshan.html?person=1&compare=1) 中的新版动作取自 [CMU Graphics Lab Motion Capture Database](https://mocap.cs.cmu.edu/)。按 CMU 的使用说明，数据可用于研究及商业产品，禁止将数据本身直接转售，转换格式后也一样。Bruce Hahne 将 ASF/AMC 转为适配 MotionBuilder 的 BVH，2010 版的 [READMEFIRST.txt 使用说明](https://github.com/una-dinosauria/cmu-mocap/blob/09a07f54f3bbb58797325f009282d0b2048a2871/READMEFIRST.txt#L151-L163) 声明转换者未增加限制。动捕数据适用 CMU 的条款，与角色模型的 CC0 授权分开。

> The data used in this project was obtained from mocap.cs.cmu.edu. The database was created with funding from NSF EIA-0196217.

下列录制取自 una-dinosauria/cmu-mocap 的固定版本，动作名称见[原始索引](https://github.com/una-dinosauria/cmu-mocap/blob/09a07f54f3bbb58797325f009282d0b2048a2871/cmu-mocap-index-text.txt)。

| 输入文件 | 原始动作 | 本项目取用部分 |
| --- | --- | --- |
| [69_01.bvh](https://github.com/una-dinosauria/cmu-mocap/blob/09a07f54f3bbb58797325f009282d0b2048a2871/data/069/69_01.bvh) | 向前走 | 起步与加速 |
| [39_01.bvh](https://github.com/una-dinosauria/cmu-mocap/blob/09a07f54f3bbb58797325f009282d0b2048a2871/data/039/39_01.bvh) | 步行 | V2 直行步态循环与 V3 连续四步 |
| [39_02.bvh](https://github.com/una-dinosauria/cmu-mocap/blob/09a07f54f3bbb58797325f009282d0b2048a2871/data/039/39_02.bvh) | 步行 | V3 连续直行 |
| [39_03.bvh](https://github.com/una-dinosauria/cmu-mocap/blob/09a07f54f3bbb58797325f009282d0b2048a2871/data/039/39_03.bvh) | 步行 | V3 连续直行 |
| [39_04.bvh](https://github.com/una-dinosauria/cmu-mocap/blob/09a07f54f3bbb58797325f009282d0b2048a2871/data/039/39_04.bvh) | 步行 | V3 连续直行 |
| [39_05.bvh](https://github.com/una-dinosauria/cmu-mocap/blob/09a07f54f3bbb58797325f009282d0b2048a2871/data/039/39_05.bvh) | 步行 | V3 连续直行 |
| [39_06.bvh](https://github.com/una-dinosauria/cmu-mocap/blob/09a07f54f3bbb58797325f009282d0b2048a2871/data/039/39_06.bvh) | 步行 | V3 连续直行 |
| [16_33.bvh](https://github.com/una-dinosauria/cmu-mocap/blob/09a07f54f3bbb58797325f009282d0b2048a2871/data/016/16_33.bvh) | 慢走并停下 | 减速、停步与站立 |
| [69_16.bvh](https://github.com/una-dinosauria/cmu-mocap/blob/09a07f54f3bbb58797325f009282d0b2048a2871/data/069/69_16.bvh) | 原地转身 | 两次约 90° 的迈步转向，衔接成折返 |


## 南京城门参考资料

- 中华门 · [南京文旅说明](https://wlj.nanjing.gov.cn/ztzl/mcq/gzqk/202302/t20230228_3838766.html)
- 通济门 · [方案公示](https://ghj.nanjing.gov.cn/pqgs/jsxmpqgs/202510/t20251029_5679022.html)
- 光华门 · [市文旅答复](https://www.nanjing.gov.cn/xxgkn/jytabljggk/2023njytabl/shirddbjy/202312/t20231205_4115215.html)
- 中山门 · [南京档案馆，PDF 第 12—14 页](https://dag.nanjing.gov.cn/dawh/dags/202507/P020250701384673287176.pdf)
- 太平门 · [新华日报施工方案报道](https://news.sina.com.cn/c/2014-02-21/063029525363.shtml)
- 太平门 · [央广网记者实拍](https://www.ctdsb.net/c1741_202401/2029841.html)
- 解放门 · [央广网记者实拍](https://www.ctdsb.net/c1741_202401/2029841.html)
- 玄武门 · [南京档案馆，PDF 第 10—11 页](https://dag.nanjing.gov.cn/dawh/dags/202507/P020250701384673287176.pdf)
- 玄武门 · [南京政府修缮报道](https://www.nanjing.gov.cn/njxx/202508/t20250826_5635731.html)
- 神策门 · [江苏省测绘工程院](https://www.jschy.cn/special/detail.aspx?id=16&mtt=3)
- 神策门 · [扬子晚报修缮现场报道](https://news.sina.com.cn/s/2004-08-11/12023368658s.shtml)
- 金川门 · [南京城墙综述（辅助资料）](https://zh.wikipedia.org/wiki/南京城墙)
- 仪凤门 · [南京晨报施工现场报道](https://news.sina.com.cn/o/2005-12-28/08137837041s.shtml)
- 仪凤门 · [央广网记者实拍](https://www.ctdsb.net/c1741_202401/2029841.html)
- 仪凤门 · [国旅完整立面照片](https://www.cits.net/china-travel-guide/nanjing/attraction/Index_2.html)
- 挹江门 · [南京规资局](https://ghj.nanjing.gov.cn/xwzx/tpxw/202606/t20260609_5854331.html)
- 挹江门 · [新华日报作者现场描述](https://www.jssjw.gov.cn/art/2024/1/11/art_437_33540.html)
- 挹江门 · [央广网记者实拍](https://www.ctdsb.net/c1741_202401/2029841.html)
- 钟阜门 · [南京城墙综述（辅助资料）](https://zh.wikipedia.org/wiki/南京城墙)
- 清凉门 · [宋廷军《清凉门》](https://m.yzwb.net/wap/news/4248672.html)
- 汉中门／汉西门 · [南京城墙研究会](https://www.ourjiangsu.com/a/20240105/1704425407901.shtml)
- 水西门 · [江苏省测绘工程院](https://www.jschy.cn/special/detail.aspx?id=16&mtt=3)
- 南京城墙 · [南京地方志《最大的城门》](https://dfz.nanjing.gov.cn/gzdt/202404/t20240416_4209910.html)

## 组件许可


### three.js

The MIT License

Copyright © 2010-2026 three.js authors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.


### nanjing-metro

MIT License

Copyright (c) 2026 contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.


### chinese-ancient-architecture-sandbox

MIT License

Copyright (c) 2026 zhulin025

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.


### draco

                                 Apache License
                           Version 2.0, January 2004
                        http://www.apache.org/licenses/

   TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION

   1. Definitions.

      "License" shall mean the terms and conditions for use, reproduction,
      and distribution as defined by Sections 1 through 9 of this document.

      "Licensor" shall mean the copyright owner or entity authorized by
      the copyright owner that is granting the License.

      "Legal Entity" shall mean the union of the acting entity and all
      other entities that control, are controlled by, or are under common
      control with that entity. For the purposes of this definition,
      "control" means (i) the power, direct or indirect, to cause the
      direction or management of such entity, whether by contract or
      otherwise, or (ii) ownership of fifty percent (50%) or more of the
      outstanding shares, or (iii) beneficial ownership of such entity.

      "You" (or "Your") shall mean an individual or Legal Entity
      exercising permissions granted by this License.

      "Source" form shall mean the preferred form for making modifications,
      including but not limited to software source code, documentation
      source, and configuration files.

      "Object" form shall mean any form resulting from mechanical
      transformation or translation of a Source form, including but
      not limited to compiled object code, generated documentation,
      and conversions to other media types.

      "Work" shall mean the work of authorship, whether in Source or
      Object form, made available under the License, as indicated by a
      copyright notice that is included in or attached to the work
      (an example is provided in the Appendix below).

      "Derivative Works" shall mean any work, whether in Source or Object
      form, that is based on (or derived from) the Work and for which the
      editorial revisions, annotations, elaborations, or other modifications
      represent, as a whole, an original work of authorship. For the purposes
      of this License, Derivative Works shall not include works that remain
      separable from, or merely link (or bind by name) to the interfaces of,
      the Work and Derivative Works thereof.

      "Contribution" shall mean any work of authorship, including
      the original version of the Work and any modifications or additions
      to that Work or Derivative Works thereof, that is intentionally
      submitted to Licensor for inclusion in the Work by the copyright owner
      or by an individual or Legal Entity authorized to submit on behalf of
      the copyright owner. For the purposes of this definition, "submitted"
      means any form of electronic, verbal, or written communication sent
      to the Licensor or its representatives, including but not limited to
      communication on electronic mailing lists, source code control systems,
      and issue tracking systems that are managed by, or on behalf of, the
      Licensor for the purpose of discussing and improving the Work, but
      excluding communication that is conspicuously marked or otherwise
      designated in writing by the copyright owner as "Not a Contribution."

      "Contributor" shall mean Licensor and any individual or Legal Entity
      on behalf of whom a Contribution has been received by Licensor and
      subsequently incorporated within the Work.

   2. Grant of Copyright License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      copyright license to reproduce, prepare Derivative Works of,
      publicly display, publicly perform, sublicense, and distribute the
      Work and such Derivative Works in Source or Object form.

   3. Grant of Patent License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      (except as stated in this section) patent license to make, have made,
      use, offer to sell, sell, import, and otherwise transfer the Work,
      where such license applies only to those patent claims licensable
      by such Contributor that are necessarily infringed by their
      Contribution(s) alone or by combination of their Contribution(s)
      with the Work to which such Contribution(s) was submitted. If You
      institute patent litigation against any entity (including a
      cross-claim or counterclaim in a lawsuit) alleging that the Work
      or a Contribution incorporated within the Work constitutes direct
      or contributory patent infringement, then any patent licenses
      granted to You under this License for that Work shall terminate
      as of the date such litigation is filed.

   4. Redistribution. You may reproduce and distribute copies of the
      Work or Derivative Works thereof in any medium, with or without
      modifications, and in Source or Object form, provided that You
      meet the following conditions:

      (a) You must give any other recipients of the Work or
          Derivative Works a copy of this License; and

      (b) You must cause any modified files to carry prominent notices
          stating that You changed the files; and

      (c) You must retain, in the Source form of any Derivative Works
          that You distribute, all copyright, patent, trademark, and
          attribution notices from the Source form of the Work,
          excluding those notices that do not pertain to any part of
          the Derivative Works; and

      (d) If the Work includes a "NOTICE" text file as part of its
          distribution, then any Derivative Works that You distribute must
          include a readable copy of the attribution notices contained
          within such NOTICE file, excluding those notices that do not
          pertain to any part of the Derivative Works, in at least one
          of the following places: within a NOTICE text file distributed
          as part of the Derivative Works; within the Source form or
          documentation, if provided along with the Derivative Works; or,
          within a display generated by the Derivative Works, if and
          wherever such third-party notices normally appear. The contents
          of the NOTICE file are for informational purposes only and
          do not modify the License. You may add Your own attribution
          notices within Derivative Works that You distribute, alongside
          or as an addendum to the NOTICE text from the Work, provided
          that such additional attribution notices cannot be construed
          as modifying the License.

      You may add Your own copyright statement to Your modifications and
      may provide additional or different license terms and conditions
      for use, reproduction, or distribution of Your modifications, or
      for any such Derivative Works as a whole, provided Your use,
      reproduction, and distribution of the Work otherwise complies with
      the conditions stated in this License.

   5. Submission of Contributions. Unless You explicitly state otherwise,
      any Contribution intentionally submitted for inclusion in the Work
      by You to the Licensor shall be under the terms and conditions of
      this License, without any additional terms or conditions.
      Notwithstanding the above, nothing herein shall supersede or modify
      the terms of any separate license agreement you may have executed
      with Licensor regarding such Contributions.

   6. Trademarks. This License does not grant permission to use the trade
      names, trademarks, service marks, or product names of the Licensor,
      except as required for reasonable and customary use in describing the
      origin of the Work and reproducing the content of the NOTICE file.

   7. Disclaimer of Warranty. Unless required by applicable law or
      agreed to in writing, Licensor provides the Work (and each
      Contributor provides its Contributions) on an "AS IS" BASIS,
      WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or
      implied, including, without limitation, any warranties or conditions
      of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A
      PARTICULAR PURPOSE. You are solely responsible for determining the
      appropriateness of using or redistributing the Work and assume any
      risks associated with Your exercise of permissions under this License.

   8. Limitation of Liability. In no event and under no legal theory,
      whether in tort (including negligence), contract, or otherwise,
      unless required by applicable law (such as deliberate and grossly
      negligent acts) or agreed to in writing, shall any Contributor be
      liable to You for damages, including any direct, indirect, special,
      incidental, or consequential damages of any character arising as a
      result of this License or out of the use or inability to use the
      Work (including but not limited to damages for loss of goodwill,
      work stoppage, computer failure or malfunction, or any and all
      other commercial damages or losses), even if such Contributor
      has been advised of the possibility of such damages.

   9. Accepting Warranty or Additional Liability. While redistributing
      the Work or Derivative Works thereof, You may choose to offer,
      and charge a fee for, acceptance of support, warranty, indemnity,
      or other liability obligations and/or rights consistent with this
      License. However, in accepting such obligations, You may act only
      on Your own behalf and on Your sole responsibility, not on behalf
      of any other Contributor, and only if You agree to indemnify,
      defend, and hold each Contributor harmless for any liability
      incurred by, or claims asserted against, such Contributor by reason
      of your accepting any such warranty or additional liability.

   END OF TERMS AND CONDITIONS

   APPENDIX: How to apply the Apache License to your work.

      To apply the Apache License to your work, attach the following
      boilerplate notice, with the fields enclosed by brackets "[]"
      replaced with your own identifying information. (Don't include
      the brackets!)  The text should be enclosed in the appropriate
      comment syntax for the file format. We also recommend that a
      file or class name and description of purpose be included on the
      same "printed page" as the copyright notice for easier
      identification within third-party archives.

   Copyright [yyyy] [name of copyright owner]

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.

--------------------------------------------------------------------------------
Files: docs/assets/js/ASCIIMathML.js

Copyright (c) 2014 Peter Jipsen and other ASCIIMathML.js contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.

--------------------------------------------------------------------------------
Files: docs/assets/css/pygments/*

This is free and unencumbered software released into the public domain.

Anyone is free to copy, modify, publish, use, compile, sell, or
distribute this software, either in source code form or as a compiled
binary, for any purpose, commercial or non-commercial, and by any
means.

In jurisdictions that recognize copyright laws, the author or authors
of this software dedicate any and all copyright interest in the
software to the public domain. We make this dedication for the benefit
of the public at large and to the detriment of our heirs and
successors. We intend this dedication to be an overt act of
relinquishment in perpetuity of all present and future rights to this
software under copyright law.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
IN NO EVENT SHALL THE AUTHORS BE LIABLE FOR ANY CLAIM, DAMAGES OR
OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE,
ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR
OTHER DEALINGS IN THE SOFTWARE.

For more information, please refer to <http://unlicense.org>

