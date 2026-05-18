# 五层感知公开/免费数据源执行计划（可视化）

本文档基于现有路线图与审计结论，补充公开、免费或低成本数据源，并给出按 Phase 推进的可视化执行图，便于项目管理与优先级决策。

## 1) 分层数据源补充（汇总）

| 层级 | 数据源 | 类型/维度 | 免费可行性 | 集成建议 | 优先级 |
|---|---|---|---|---|---|
| T1 危机预警 | USGS 地震 | 地质灾害 | ✅ 完全免费 | 接入 Pipeline，新增 GRI 分量 | 🔴 P0 |
| T1 危机预警 | NOAA SWPC | 太空天气 | ✅ 完全免费 | 接入 Pipeline，新增 GRI 分量 | 🔴 P0 |
| T1 危机预警 | GDACS RSS | 全球灾害 | ✅ 完全免费 | 接入 Pipeline，新增 GRI 分量 | 🔴 P0 |
| T1 危机预警 | NVD/CVE | 网络漏洞 | ✅ 免费 | 接入 Pipeline，新增 GRI 分量 | 🔴 P0 |
| T1 危机预警 | ISC/SANS | 网络威胁 | ✅ 免费 | 接入 Pipeline，新增 GRI 分量 | 🔴 P0 |
| T1 危机预警 | WHO | 疾病疫情 | ✅ 免费 | RSS 实时预警 | 🔴 P0 |
| T1 危机预警 | ProMED RSS | 传染病早期预警 | ✅ 免费 | 补足 WHO 滞后性，纳入生物安全 GRI | 🔴 P0 |
| T1 危机预警 | GDELT | 全球事件 | ✅ 免费 | Phase 3 加入 GRI | 🟢 P2 |
| T1 危机预警 | ACLED | 武装冲突事件 | ✅ 免费 | Phase 3 加入 GRI | 🟢 P2 |
| T1 危机预警 | OpenSanctions | 经济合规/制裁 | ✅ 免费 | Phase 3 接入 | 🟢 P2 |
| T2 经济网络 | FRED | CPI/利率/失业率 | ✅ 免费 | 独立 feed + GRI | 🔴 P0 |
| T2 经济网络 | EIA 能源数据 | 原油/天然气库存 | ✅ 免费 | Phase 1 接入 | 🟡 P1 |
| T2 经济网络 | AlphaVantage | 股票/宏观数据 | ✅ 免费层 | Phase 1 接入，贡献 GRI | 🟡 P1 |
| T2 经济网络 | OSM / Overpass API | 工业基础设施地图 | ✅ 完全免费 | 作为锚点结合 AIS/能源 | 🟡 P1 |
| T2 经济网络 | Santiment | 链上情绪 | ✅ 免费 | Phase 1 接入，贡献 GRI | 🟡 P1 |
| T3 社会信号 | Reddit / PRAW | 社会情绪 | ✅ 免费 | Phase 2 接入 GRI | 🟢 P2 |
| T3 社会信号 | StockTwits | 社交媒体情绪 | ✅ 免费 | Phase 1 接入，补 NewsFeed | 🟡 P1 |
| T3 社会信号 | Twitter/X Scrapers | 社交媒体情绪 | ✅ 免费（社区） | Phase 2 概念验证 | 🟢 P2 |
| T4 空间态势 | CelesTrak | 卫星轨道/空间态势 | ✅ 免费 | Phase 2 接入 | 🟢 P2 |
| T4 空间态势 | NASA FIRMS | 野火/爆炸 | ✅ 免费 | Phase 4 接入 GRI | 🟢 P2 |
| T4 空间态势 | ESA Sentinel-1 SAR | 全天候 SAR 遥感 | ✅ 免费 | Phase 2-3 概念验证（处理复杂） | 🟢 P2 |
| T4 空间态势 | OpenSky Network | 航班态势 | ✅ 免费 | Phase 4 接入 | 🟢 P2 |
| T5 金融市场 | Yahoo Finance / yfinance | 股票/加密/ETF | ✅ 免费 | 已接入 Pipeline | 🔴 P0 |
| T5 金融市场 | DerivativesFeed | 衍生品 | ✅ 免费 | 已接入 Pipeline | 🔴 P0 |
| T5 金融市场 | VolSurfaceMapper | 期权 IV 曲面 | ✅ 免费 | 已接入 Pipeline | 🔴 P0 |
| T5 金融市场 | CryptoPanic RSS | 加密新闻 | ✅ 免费 | 备份信号源（边际价值低） | 🟢 P3 |

---

## 2) 执行路线图（Mermaid Gantt）

```mermaid
gantt
    title 五层感知数据源集成路线图（免费/公开优先）
    dateFormat  YYYY-MM-DD
    excludes    weekends

    section Phase 0 - 高优先级预警闭环 (P0)
    T1: USGS/NOAA/GDACS/NVD/ISC/WHO/ProMED    :p0_t1, 2026-05-20, 20d
    T2: FRED feed + GRI                        :p0_t2, after p0_t1, 10d
    T5: 已有市场源稳定化(YF/衍生品/IV)            :p0_t5, 2026-05-20, 15d

    section Phase 1 - 经济网络增强 (P1)
    EIA 能源                                  :p1_eia, 2026-06-25, 12d
    AlphaVantage                              :p1_av, after p1_eia, 10d
    OSM/Overpass 锚点层                        :p1_osm, 2026-06-25, 18d
    Santiment + StockTwits                    :p1_sent, 2026-06-25, 15d

    section Phase 2 - 社会与空间扩展 (P2)
    Reddit/PRAW + X Scraper PoC               :p2_soc, 2026-07-20, 18d
    CelesTrak 集成                             :p2_cel, 2026-07-20, 10d
    Sentinel-1 SAR 概念验证                     :p2_sar, 2026-07-20, 22d

    section Phase 3 - 复杂事件融合 (P2)
    GDELT + ACLED + OpenSanctions             :p3_evt, 2026-08-20, 20d
    Sentinel-1 从 PoC 到可运营管线               :p3_sar2, after p3_evt, 20d

    section Phase 4 - 长尾空间态势补全 (P2/P3)
    NASA FIRMS                                :p4_firms, 2026-10-01, 12d
    OpenSky Network                            :p4_sky, after p4_firms, 12d
    CryptoPanic 备份源                          :p4_crypto, after p4_sky, 6d
```

## 3) 分层-数据源-优先级关系图（Mermaid Flowchart）

```mermaid
flowchart LR
    GRI[GRI 全局风险指数]

    subgraph T1[ T1 危机预警 ]
      USGS[USGS]
      NOAA[NOAA SWPC]
      GDACS[GDACS RSS]
      CVE[NVD/CVE]
      ISC[ISC/SANS]
      WHO[WHO]
      PROMED[ProMED]
      GDELT[GDELT]
      ACLED[ACLED]
      OSAN[OpenSanctions]
    end

    subgraph T2[ T2 经济网络 ]
      FRED[FRED]
      EIA[EIA]
      AV[AlphaVantage]
      OSM[OSM/Overpass]
      SANT[Santiment]
    end

    subgraph T3[ T3 社会信号 ]
      REDDIT[Reddit/PRAW]
      ST[StockTwits]
      XSCR[X Scraper]
    end

    subgraph T4[ T4 空间态势 ]
      CELE[CelesTrak]
      FIRMS[NASA FIRMS]
      SAR[Sentinel-1 SAR]
      SKY[OpenSky]
    end

    subgraph T5[ T5 金融市场 ]
      YF[yfinance]
      DF[DerivativesFeed]
      IV[VolSurfaceMapper]
      CP[CryptoPanic]
    end

    USGS --> GRI
    NOAA --> GRI
    GDACS --> GRI
    CVE --> GRI
    ISC --> GRI
    WHO --> GRI
    PROMED --> GRI
    GDELT --> GRI
    ACLED --> GRI
    OSAN --> GRI
    FRED --> GRI
    EIA --> GRI
    AV --> GRI
    OSM --> GRI
    SANT --> GRI
    REDDIT --> GRI
    ST --> GRI
    XSCR --> GRI
    CELE --> GRI
    FIRMS --> GRI
    SAR --> GRI
    SKY --> GRI
    YF --> GRI
    DF --> GRI
    IV --> GRI
    CP -. 低边际备份 .-> GRI
```

## 4) 实施建议（简版）

1. 先完成 Phase 0，确保 T1+T2+T5 的基础闭环，尽快形成“事件发现→风险量化→市场映射”。
2. OSM/Overpass 作为低成本锚点层，优先服务能源/物流/关键设施关联分析。
3. Sentinel-1 SAR 保持 PoC 导向，优先采用预处理数据，避免前期过重的数据工程成本。
4. CryptoPanic 定位为“备份源”，默认低优先级。

