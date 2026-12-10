---
title: "第12回 2026年度開講 駒澤大学 認知心理学研究"
author: "浅川 伸一"
layout: home
---
<link href="/css/asamarkdown.css" rel="stylesheet">

<div align="right">
<a href='mailto:educ0233@komazawa-u.ac.jp'>Shin Aasakawa</a>, all rights reserved.<br>
Date: 11/Dec/2026<br/>
Appache 2.0 license<br/>
</div>

$$
\newcommand{\of}[1]{\left(#1\right)}
\newcommand{\Of}[1]{\left[#1\right]}
% \newcommand{\KL}[2]{\operatorname{KL}\left(\left.{#1}\right\|{#2}\right)}
\newcommand{\given}[1]{\left|{#1}\right.}
\newcommand{\mb}[1]{\mathbf{#1}}
$$

# Brain-Score と Braindecode


Brain-Score と Braindecode とは、どちらも人工ニューラルネットワーク（ANN）と神経科学を結びつけるオープンソースの研究基盤である。
しかし、研究目的と情報処理の方向が根本的に異なる。

- Braindecode：脳活動を入力として、刺激、認知状態、行動などを推定する。
- Brain-Score：刺激を入力とする ANN の内部表現が、実際の脳活動や行動をどの程度説明できるかを評価する。

神経科学の用語でいえば、Braindecode は主として **decoding（復号）**、Brain-Score の神経活動予測型ベンチマークは主として **encoding（符号化）** に相当する。

ただし、Braindecode は汎用的な深層学習ライブラリでもあり、Brain-Score も encoding だけに限定されない。

## 基本的な比較

| 比較項目    | Braindecode                                  | Brain-Score              |
| ------- | -------------------------------------------- | ------------------------ |
| 主目的     | 脳活動からの情報抽出・予測                                | 計算モデルの脳との整合性評価           |
| 主な入力    | EEG、MEG、ECoG                                 | 画像、テキストなどの刺激             |
| 主な出力    | 刺激分類、認知状態、行動予測                               | 神経活動・行動との一致度             |
| ANN の役割 | 脳活動を処理するモデル                                  | 脳の情報処理を模倣するモデル           |
| 代表的モデル  | EEGNet、Deep4Net、ShallowFBCSPNet、EEGConformer | CORnet、ResNet、ViT、GPT    |
| 時系列処理   | モデルの入力として直接処理                                | ベンチマーク・モデルに依存            |
| モデルの学習  | 中心的機能                                        | 評価が中心                    |
| 主な評価指標  | Accuracy、F1、RMSE など                          | PLS、RSA、相関、ceiling 正規化など |
| 主な研究領域  | BCI、臨床神経科学、EEG 解析                            | 計算論的神経科学、認知科学            |
| 実装基盤    | PyTorch、MNE、skorch                           | Python、xarray、各種 ANN     |

## **2. 情報処理の方向の違い**

* Brain-Score：Encoding とモデル評価<br/>
<img style="width:44%;" src="/2026assets/20261211fig03.svg">

* Braindecode：Decoding<br/>
<img style="width:44%;" src="/2026assets/20261211fig04.svg">



両者の代表的な情報処理経路。Brain-Score には線形写像を必要としない評価方法も存在する。

## 数学的な相違

### Brain-Score

刺激 $s_i$ に対する ANN の第 \\(l\\) 層の内部表現を $\mathbf h_i^{(l)}=f\_\theta^{(l)}(s_i)$ とする。
この内部表現から、例えば線形写像を用いて EEG を予測する。

\\[ \hat{\mathbf Y}\_{i,t} = W_t\mathbf h_i^{(l)}+\mathbf b_t \\]

未知刺激に対する予測値と実測値との一致度を評価する。

\\[ S_l(t)= \operatorname{corr}\_i (\mathbf Y\_{i,t},\hat{\mathbf Y}\_{i,t}) \\]

これは EEG に適用した場合の encoding 型評価の構成例であり、Brain-Score のすべてのベンチマークに共通する数式ではない。


### Braindecode

EEG データを $\mathbf Y\in\mathbb R^{N\times C\times T}$ とする。ここで、\\(N\\) は試行数、\\(C\\) は電極数、\\(T\\) は時点数である。
Braindecode では、ANN によって EEG から目的変数を予測する。

\\[ \hat z_i=f\_\theta(\mathbf Y_i) \\]

刺激カテゴリーを予測する場合には、

\\[ p(z_i\mid\mathbf Y_i;\theta) \\]

を推定し、交差エントロピーを最小化する。

反応時間を予測する場合には、

\\[ \widehat{\log RT_i}=f\_\theta(\mathbf Y_i) \\]

として、例えば二乗誤差を最小化する。

\\[ \mathcal L(\theta)= \frac{1}{N}\sum\_{i=1}^{N} (\log RT_i-\widehat{\log RT_i})^2 \\]

すなわち、EEG のどのような情報が刺激や行動の予測に有用であるかを検討する。


確率分布の観点から整理すると、両者の違いは次のようになる。

|                        | 推定対象                       |
| ---------------------- | -------------------------- |
| Braindecode            | \\(p(z\mid EEG)\\)         |
| Brain-Score 型 encoding | \\(p(EEG\mid s)\\) の平均応答など |
| EEG・RT 統合モデル           | \\(p(EEG,RT\mid s)\\)      |

## 時間的ダイナミクスの扱

先に議論した CNN と EEG の時間変動の問題に関係する重要な相違点である。

Braindecode では、EEG の時間系列そのものを ANN に入力する。そのため、時間的畳み込み、Attention、再帰処理などを利用して、EEG の時間的特徴を抽出できる。

代表的なモデルには以下がある。

| モデル             | 時間情報の処理                                |
| --------------- | -------------------------------------- |
| ShallowFBCSPNet | 時間畳み込み、空間フィルタリング、パワー抽出                 |
| Deep4Net        | 多層の時間・空間畳み込み                           |
| EEGNet          | 時間畳み込み、Depthwise、Separable convolution |
| EEGConformer    | 畳み込みと Self-Attention                   |
| TCN             | 時間方向の畳み込み                              |
| BIOT            | 生体信号のトークン化と Transformer                |

ただし、**時系列を入力として処理することと、時系列を生成する機構を説明することは異なる。**

Braindecode は EEG の時間的特徴を利用できるが、その EEG がなぜ生じたのかを必ずしも説明しない。

Brain-Score においても、静的 CNN から時間別の読み出し写像を用いて EEG を予測するだけでは、神経活動の時間発展機構を説明したことにはならない。

この点では両者に共通する限界がある。

## 同一の実験データを用いた場合の比較

例えば、画像を提示してカテゴリー判断を求め、EEG と反応時間を同時に測定した実験を考える。

<div class="figcenter">
<img src="/2026assets/20261211fig05.svg" style="width:66%;">
<div class="figcaption">
同一の実験データに対する二つの分析方法<br/>
Braindecode と Brain-Score は競合する研究基盤ではなく、相補的な関係にある。
</div></div>

<!-- 現在進めている NOD-EEG データセットを用いた研究に当てはめると、次のようになる。

| 分析課題                   | Braindecode            | Brain-Score 型      |
| ---------------------- | ---------------------- | ------------------ |
| Animate / Inanimate 判断 | EEG から分類               | ANN 表現と脳活動を比較      |
| 反応時間                   | EEG から RT を予測          | 刺激・ANN 表現から RT を予測 |
| ERP                    | 時間的特徴を抽出               | ANN 表現から ERP を予測   |
| CORnet-S               | 通常の用途ではない              | 内部表現と EEG を比較      |
| CORnet-RT              | 通常の用途ではない              | 再帰ステップと EEG の比較    |
| ReAlnet                | EEG を予測するモデルとしては通常の用途外 | 脳活動との整合性を評価        |
| 試行間変動                  | EEG に基づく行動予測が可能        | 試行依存の状態を持つモデルが必要   |

現在実施している ResNet18、CORnet-S、CORnet-RT、ReAlnet と EEG の RSA は、Brain-Score の研究思想に近い。一方、同じ EEG データからカテゴリー判断や RT を予測する分析は、Braindecode の研究思想に近い。 -->


## 公式資料

* [Braindecode 公式サイト](https://braindecode.org/){:target="_blank"} モデル一覧、EEG 解析、学習・評価チュートリアル, [GitHub ソースコード](https://github.com/braindecode/braindecode){:target="_blank"}
* [Brain-Score 公式サイト](https://www.brain-score.org/){:target="_blank"} 神経科学的ベンチマーク、モデル比較、Leaderboard, [GitHub ソースコード](https://github.com/brain-score){:target="_blank"}

<!-- ## **9. 総括**

これまで検討してきた BERG も含めると、四つの研究基盤・方法論の役割は次のように整理できる。

| 研究基盤・方法論    | 中心的な研究課題               |
| ----------- | ---------------------- |
| Braindecode | 脳活動から何が読み取れるか          |
| Brain-Score | どの計算モデルが脳活動をよく説明するか    |
| BERG        | 新しい刺激に対してどのような脳活動が生じるか |
| GPJM・GP-SSM | 脳活動と行動を生み出す共通潜在過程は何か   | -->



