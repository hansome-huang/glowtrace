# Third-Party Notices / 第三方声明

Glowtrace（霞迹）由 xuuu 独立开发，代码与模型均为自研。以下第三方组件随应用分发或被引用，其版权归各自作者所有；本文件为随包声明，不改变各组件原许可证。

## 随包分发组件

- **Leaflet 1.9.4**（地图渲染，`web/vendor/leaflet/`）— BSD-2-Clause。
  Copyright (c) 2010–2023 Vladimir Agafonkin, (c) 2010–2011 CloudMade.
  https://leafletjs.com
- **ecCodes**（GRIB 解码，桌面/EXE）— Apache License 2.0，ECMWF。
  https://confluence.ecmwf.int/display/ECC
- **NumPy**（桌面/EXE）— BSD-3-Clause。https://numpy.org
- **cryptography**（桌面/EXE，JWT 签名）— Apache License 2.0 / BSD-3-Clause 双许可。
  https://cryptography.io
- **pywebview / pythonnet / clr_loader**（EXE 壳）— BSD-3-Clause / MIT。
- **Chaquopy**（Android 内嵌 Python）— 遵循 Chaquopy 许可证条款。https://chaquo.com/chaquopy
- **Kotlin 标准库、AndroidX**（Android）— Apache License 2.0。
- **Python** — PSF License。

## 数据与服务

- **Open-Meteo** 气象数据 — CC BY 4.0。
  Weather data by Open-Meteo.com（https://open-meteo.com）
- 和风天气、WeatherAPI — 仅在用户自行配置密钥时调用，遵循其服务条款。
- 地图底图瓦片遵循其提供方条款，署名见地图界面。

## 参考项目致谢

霞迹为独立开发项目，代码与模型均为自研。谨向以下项目提供的思路启发致谢：

- fengfengzhidao/sunsetbot — 工程结构方面的思路启发；未沿用其评分逻辑，未复制其代码或文档。
  https://github.com/fengfengzhidao/sunsetbot
- zwh043/ohyep-sunsetglow（MIT License）— 工程结构方面的思路启发；未复制其代码。版权声明与 MIT 许可证全文见下方附录。
  https://github.com/zwh043/ohyep-sunsetglow
- sunsetbot.top《火烧云定量预报速成》— 受光几何、光谱消光、云属判据等原理参考。
- 训练标签来源说明：模型标定与回测曾参考 sunsetbot.top 公开的 2022–2023 年上海人工观测定级记录（实测质量）作为标签；模型特征、参数拟合与实现均为自研。
- NOAA Global Monitoring Laboratory Solar Calculator；
  Wyman, Sloan & Shirley (2013) CIE XYZ 近似；
  Hersbach et al. (2020) ERA5；Inness et al. (2019) CAMS。

## 附录：zwh043/ohyep-sunsetglow 版权声明与 MIT 许可证全文

Copyright (c) 2026 Ohyep SunsetGlow

MIT License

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
