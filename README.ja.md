[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextWater

**状況：計画とリポジトリのひな型のみ。実装、デプロイ、研究成果、調達の実績を示すものではありません。初回パイロットは機関と倫理の承認を前提にハラン大学を予定し、まず合成データを用い、その後農業者に任意参加を呼びかけます。**

## 目的
大学の施設や農場が共有する水資源管理。貯水池、井戸、灌漑、節水を含む。

## 構成と対象範囲
水源、貯水池、計量器、水位、圧力、流量、水質の観測、貯水収支、漏水と異常フラグ、給水スケジュール、ポンプのエネルギー。

## 議論・研究上の問い
- 流量・水位の測定と物質収支で、漏水を計画灌漑やセンサー誤差から区別できるか。
- 安定供給を守りつつ太陽光発電に合わせて揚水を計画する場合、水とエネルギーの取引条件は何か。
- 作物の水需要や水質推定を現場と検査室の証拠でどう検証できるか。

## 境界と責任
水関連資産、水量収支、給水提案を担当。NextIoT は生信号と安全な機器操作、NextEnergy はエネルギー計算、NextGeo は敷地形状、NextAgro は作物別の需要と農学を担当する。水の安全性の認証、直接薬剤注入、制御されないポンプや弁の操作、飲料・水泳・養魚・灌漑回路の混用は行わない。

## 最初のマイルストーン案
井戸、貯水池、流入・流出、灌漑区域を模擬する。体積収支、低水位と漏水のアラート、手動計画と太陽光発電を考慮した計画のシミュレーション比較を行う。センサー値を実測・推定・検査確認済みに分類する。

## 評価と受け入れ基準の案
合成水量収支をテスト条件の2%許容範囲内に収める。事前に設定した漏水・低水位を検知し、水位・圧力の欠測または無効時は指令を阻止する。現場での手動切替を検証し、給水と安全性を低下させずに m³ と kWh/m³ を基準に照らして比較する。

## 設計上の依存先（実行時の連携ではない）
[NextIoT](https://github.com/human-centered-computing/nextiot) · [NextGeo](https://github.com/human-centered-computing/nextgeo) · [NextEnergy](https://github.com/human-centered-computing/nextenergy) · [NextData](https://github.com/human-centered-computing/nextdata) · [NextAI](https://github.com/human-centered-computing/nextai) · [NextFlow](https://github.com/human-centered-computing/nextflow) · [NextNotify](https://github.com/human-centered-computing/nextnotify) · [NextRole](https://github.com/human-centered-computing/nextrole)

**想定利用先:** [NextAgro](https://github.com/human-centered-computing/nextagro)

## 関連する取り組みと参考資料
- 独立した製品リポジトリ: [NextWater](https://github.com/human-centered-computing/nextwater)
- 正本となる分析: [NWATER-A01](https://github.com/human-centered-computing/nextroadmap/blob/main/NextWater/ANALYSIS.md)
- 研究の議論: [NextAgora / NextWater](https://github.com/human-centered-computing/nextagora/tree/main/discussions/next-water)
- フレームワーク仕様: [NextWater](https://github.com/human-centered-computing/nextlife-framework/tree/main/NextWater)

関連する文書のプルリクエストが一通りレビュー・マージされた後、main の正本へのリンクが利用可能になります。

**参考資料（2026-12-06に確認。候補であり承認済みの版ではない）:**
- [EPA EPANET](https://www.epa.gov/water-research/epanet)
- [FAO CROPWAT](https://www.fao.org/land-water/land/land-governance-and-planning/land-resources-planning-toolbox/detail/crop-water-and-irrigation-requirements-program-of-fao-%28cropwat%29/en)
- [FAO WaPOR](https://www.fao.org/land-water/resources/tools/databases/wapor/en)

実装前に、責任を負うメンテナーと独立したレビュアーを記録します。AI の支援を利用して作成しました。研究上の問いと受け入れ目標は提案であり、研究結果ではありません。

HCC のソフトウェアの既定ライセンスは AGPL-3.0 です。モデル、データセット、取り込む素材には別のライセンスや許可が適用される場合があります。第三者のコードやデータは複製していません。
