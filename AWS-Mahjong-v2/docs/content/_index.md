---
title: "AWS麻雀v2 ルールブック"
description: "AWS麻雀v2の牌一覧と役の説明です。"
---

<div style="text-align:center; padding: 3rem 0;">
  <div style="font-size:5rem; margin-bottom:1rem;">🀄</div>
  <h1 style="font-size:2.5rem; margin-bottom:0.5rem;">AWS麻雀 v2</h1>
  <p style="font-size:1.1rem; color:var(--text-muted); max-width:600px; margin:0 auto 2rem;">AWSサービスの牌を使って遊ぶ麻雀です。<br>各牌にはAWSサービスが割り当てられています。</p>

  <div style="display:flex; justify-content:center; gap:1rem; flex-wrap:wrap; margin-bottom:2rem;">
    <div class="merjong">19m19p19s1234567z</div>
  </div>

  <div style="display:flex; justify-content:center; gap:1.5rem; flex-wrap:wrap;">
    <a href="tiles/" style="display:inline-block; background:var(--accent); color:#000; padding:0.75rem 2rem; border-radius:8px; font-weight:bold; text-decoration:none;">牌一覧を見る</a>
    <a href="yaku/" style="display:inline-block; background:var(--surface2); color:var(--text); padding:0.75rem 2rem; border-radius:8px; font-weight:bold; text-decoration:none; border:1px solid var(--border);">役一覧を見る</a>
  </div>
</div>

## AWS麻雀v2とは

AWS麻雀v2は、AWSのサービスアイコンを使った麻雀牌で遊ぶゲームです。牌にはAWSのサービスが割り当てられており、役の成立条件もAWSのサービスカテゴリと関連しています。

## 牌の構成

| 種類 | 牌 | カテゴリ |
|------|-----|---------|
| <span class="badge badge-m">萬子 (m)</span> | 1m〜9m | コンピューティング / 開発者ツール |
| <span class="badge badge-p">筒子 (p)</span> | 1p〜9p | データベース / AI・ML / ネットワーク |
| <span class="badge badge-s">索子 (s)</span> | 1s〜9s | インテグレーション / ストレージ |
| <span class="badge badge-z">字牌 (z)</span> | 1z〜7z | リージョン / 特殊 |

## このサイトについて

- **[牌一覧](tiles/)**: 全34種の牌とAWSサービスの対応表
- **[役一覧](yaku/)**: AWS麻雀v2の役（ヤク）の説明と例

牌の表示には [Merjong](https://github.com/mu7889yoon/customizable-merjong) ライブラリを使用しています。
