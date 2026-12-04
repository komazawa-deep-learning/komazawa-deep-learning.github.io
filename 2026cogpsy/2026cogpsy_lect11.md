---
title: "第11回 2026年度開講 駒澤大学 認知心理学研究"
author: "浅川 伸一"
layout: home
---
<link href="/css/asamarkdown.css" rel="stylesheet">

<div align="right">
<a href='mailto:educ0233@komazawa-u.ac.jp'>Shin Aasakawa</a>, all rights reserved.<br>
Date: 04/Dec/2026<br/>
Appache 2.0 license<br/>
</div>

$$
\newcommand{\of}[1]{\left(#1\right)}
\newcommand{\Of}[1]{\left[#1\right]}
% \newcommand{\KL}[2]{\operatorname{KL}\left(\left.{#1}\right\|{#2}\right)}
\newcommand{\given}[1]{\left|{#1}\right.}
\newcommand{\mb}[1]{\mathbf{#1}}
$$



# スキップ結合

## 実習ファイル

* [CORnet 実習 <img src="/assets/colab_icon.svg">](https://colab.research.google.com/github/komazawa-deep-learning/komazawa-deep-learning.github.io/blob/master/2026notebooks/2026_1204CORnet_S_RT_demo.ipynb){:target="_blank"}

* [オリベッティ顔データセットを用いた分類デモ <img src="/assets/colab_icon.svg">](https://github.com/komazawa-deep-learning/komazawa-deep-learning.github.io/blob/master/2026notebooks/2026_0914olivetti_face_classification_demo.ipynb){:target="_blank"}
* [オリベッティ顔データセットを用いた時系列データ処理 <img src="/assets/colab_icon.svg">](https://colab.research.google.com/github/komazawa-deep-learning/komazawa-deep-learning.github.io/blob/master/2026notebooks/2026_0924olivetti_face_as_time_series.ipynb){:target="_blank"}

## 脱線

* [Cargo cult science](https://calteches.library.caltech.edu/51/2/CargoCult.htm)


# CORnet [Kubilius+2018](https://doi.org/10.1101/408385){:target="_blank"}

CORnet とは Core Object Recognition NETwork の abbreviation.

<!-- `sklearn.cross_decomposition.PLSRegression` : 部分最小二乗法（Partial Least Squares）を使って，説明変数 X と目的変数 Y の関係をモデル化。
説明変数 X と目的変数 Y の共分散を最大化する潜在変数を抽出しながら回帰を行うため、多重共線性がある場合や特徴量が多いデータに有効。 -->

<div class="figcenter">
<img src="/2024assets/2018Kubillus_CORnet_fig1.svg" width="77%">
</div>
<div class="figcaption" style="width:77%;">

**図 1. CORnet 族のアーキテクチャ**<br/>
Cornet 全モデルには，皮質領域 V1, V2, V4, IT にあらかじめ写像された 4 領域がある。網膜と LGN の処理は現在のところモデル化されていない (灰色で塗りつぶされた領域)。すべての領域はフィードフォワード か リカレント (領域内) のどちらかであるが，現在のところ，領域間のスキップ接続やフィードバック接続を持つモデルは考慮していない (灰色で塗りつぶした破線の矢印)。本論文では，3  種類の CORnet を検討し，それぞれ異なる機能を提供する： CORnet-Z は軽量な AlexNet 代替モデル，CORnet-R は生物学的に説得力のある時間的アンロールを持つ単純なリカレントモデル，そしてCORnet-S は Brain-Score で現時点で最も高い性能を発揮するモデルである。下段の図は各モデルの領域内の回路を表している。
<!-- Fig. 1. CORnet family of architectures.
All models in this family have four areas that are pre-mapped to cortical areas V1, V2, V4, and IT. Retinal and LGN processing is currently not modeled (greyed-out areas). All areas can be either feedforward or recurrent (within area) but currently we do not consider models with skip or feedback connections between areas (grayed-out dashed arrows). In this paper, we consider three flavors of CORnet, each serving distinct functions: CORnet-Z is a lightweight AlexNet alternative, CORnet-R is a simple recurrent model with biologically-plausible unrolling in time, and CORnet-S is our highest-performing model on Brain-Score at the moment. Diagrams in the bottom panel depict circuitry within an area of each model. -->
</div>

<div class="figcenter">
<img src="/2024assets/2018Kubillus_CORnet_tab1.svg">
</div>

モデルの復号化部は，単純な線形分類器 (各物体カテゴリに対して 1 つの総和を持つ重み付き線形和の集合) を実装する。
ImageNet で学習する場合，最後のモデル領域 (再帰の場合は最後の時間ステップ) の応答は，さらにソフトマックス非線形に渡され，1000 通りの分類が実行される。
この分類器に投影される神経応答の量を減らすために，まず特徴地図ごとの受容野全体の応答を平均化する。
現在の CORnet 族の定義では，領域横断バイパス接続や領域横断フィードバック接続は存在しない。
網膜と LGN の処理は省略されている (考察参照)。
また，計算要求が高いため，CORnet-S の第 1 領域は簡略化され，2 つの畳み込みのみが含まれる (下記参照)。
<!-- The decoder part of a model implements a simple linear classifier – a set of weighted linear sums with one sum for each object category.
When training on ImageNet, responses of last model area (and last time step in the case of recurrence) are further passed through a softmax nonlinearity to perform a 1000-way classification.
To reduce the amount of neural responses projecting to this classifier, we first average responses over the entire receptive field per feature map.
There are no across-area bypass or across-area feedback connections in the current definition of CORnet family.
Retinal and LGN processing are omitted (see Discussion).
Also, due to high computational demands, the first area in CORnet-S is simplified to only include two convolutions (see below). -->

**CORnet-Z** (通称 Zero) は我々の最も単純なモデルであり，(i) AlexNet は既に深いモデル(Schrimpf+2018) とほぼ同程度に神経応答を予測しており，(ii) VGG (Simonyan&Zisserman2014) 以降に提案されたほとんどのアーキテクチャが 1 つの 1000-way 線形分類層のみを含むため，ImageNetの良好な性能を達成するために複数の完全連結層は必要ないようであることを観察することによって導き出された。
従って，CORnet-Z の面積回路は単一の畳み込み，それに続く ReLU 非線形と最大プーリングのみで構成される。
<!-- CORnet-Z (a.k.a. "Zero") is our simplest model, derived by observing that (i) AlexNet is already nearly as good in predicting neural responses as deeper models (Schrimpf+2018) and (ii) multiple fully-connected layers do not appear necessary to achieve good ImageNet performance, as most architectures proposed after VGG (Simonyan&Zisserman2014) contain only a singe 1000-way linear classification layer.
Thus, CORnet-Z’s area circuits consist of only a single convolution, followed by a ReLU nonlinearity and max pooling. -->

**CORnet-R** (通称 Recurrent) は，生物学的に妥当な方法でネットワークを伝播するリカレントダイナミクスを導入する (生物学的ネットワーク・アンローリングと非生物学的ネットワーク・アンローリングの比較については図 2 参照)。
CORnet-R では，リカレンスは領野内でのみ導入される (エリア間のフィードバック接続はない) ため，アンロールの特殊な方法は (より多くのメモリを消費することを除けば) ほとんど影響を及ぼさないが，それでもこのモデルを神経ダイナミクスの調査に役立てるため，生物学的に妥当なアンロールを使用することにした。
<!-- CORnet-R (a.k.a. "Recurrent") introduces recurrent dynamics that would propagate through the network in a biologically-valid manner (see Fig. 2 for a comparison between biological and non-biologicall network unrolling).
In CORnet-R, recurrence is introduced only within an area (no feedback connections between areas), so the particular way of unrolling has little effect (apart from consuming much more memory), but we chose to use biologically-valid unrolling nonetheless to make this model useful for investigating neural dynamics. -->

入力はまず，畳み込みを通すことでチャンネル数を 2 倍に増やしながら 2 倍にダウンスケールされ，続いて正規化と非線形化が行われる。
状態 (最初はゼロ) が結果に追加され，別の畳み込み，正規化，非線形性を経て，結果が領域の新しい状態として保存される。
我々は，群正規化 (Wu&He2018) と ReLU 非線形性を使用した。
<!-- The input is first downscaled twofold while increasing the number of channels twofold by passing it through a convolution, followed by normalization and a nonlinearity.
The state (initially zero) is added to the result and passed through another convolution, normalization, and nonlinearity, and the result is saved as a new state of the area.
We used group normalization (Wu and He, 2018) and ReLU nonlinearity -->

**CORnet-S** (通称 Skip) は，非常に深いフィードフォワードアーキテクチャを浅いリカレントモデルに変換することで，Brain-Score の最高モデルに匹敵することを目指している。
具体的には，CORnet-S は我々の行動ベンチマークで最も優れたモデルのいくつかである ResNets からインスピレーションを得ている (Rajalingham+2018, Schrimpf+2018)。
Liao&Poggio(2016) は ResNet 構造をアンロール型リカレントネットワークと考えることができると提案し，さらに最近の研究では CIFAR や ImageNet の性能に大きな損失を与えることなく重み共有が実際に可能であることを実証した (Jastrzebski+2017, Leroux+2018)。
<!-- CORnet-S (a.k.a. "Skip") aims to rival the best models on Brain-Score by transforming very deep feedforward architectures into a shallow recurrent model.
Specifically, CORnet-S draws inspiration from ResNets that are some of the best models on our behavioral benchmark (Rajalingham+2018, Schrimpf+2018).
Liao&Poggio(2016) proposed that ResNet structure could be thought of as an unrolled recurrent network and recent studies further demonstrated that weight sharing was indeed possible without a significant loss in CIFAR and ImageNet performance (Jastrzebski+2017, Leroux+2018). -->

CORnet-S は CORnet-R の回路の上にさらに 2 つの畳み込み（それぞれ正規化と非線形化が続く）を積み重ねる。
さらに，ResNet のボトルネックブロック構造に従い，2 回目の畳み込みでチャンネル数を4倍に拡大し，最後の畳み込みでチャンネル数を減少させる。
また，入力に状態を追加した結果が非線形を適用する直前に最後の畳み込みの出力と結合されるように，スキップ接続も含めた。
CORnet-S が領域内リカレント接続のみを有することを考慮し，メモリフットプリントを最小化するために，時間的にネットワークのアンロールを利用することなくこのモデルを訓練した (すなわち 図 2 に描かれているようなアンロールはないが，繰り返される計算にわたって重みは依然として共有される)。
特に，最初に情報が処理されるとき，3 回目の畳み込みとスキップ畳み込みは，入力をダウンスケールするために 2 のストライドを使用する。
そして，その出力は，さらなるリカレント処理（図 1 では gate と呼ばれる）のために，元の入力の代わりに使われる。
このモデルではバッチ正規化 (Ioffe&Szegedy2015) と ReLU 非線形性を使用し，バッチ正規化は (Jastrzebski+2017) が示唆するように経時的に共有されなかった。
<!-- CORnet-S stacks two more convolutions (each followed by a normalization and nonlinearity) on top of CORnet-R’s circuit.
Moreover, following ResNet’s bottleneck block structure, the second convolution expands the number of channels fourfold while the last one decreases them back.
We also included a skip connection, such that the result of adding the state to the input is combined with the output of the last convolution just prior to applying a nonlinearity.
Given that CORnet-S only has within-area recurrent connections, in order to minimize memory footprint we trained this model without making use of any network unrolling in time (i.e. no unrolling as depicted in Fig. 2, but weights are still shared over repeated computations).
In particular, the first time information is processed, the third convolution and the skip convolution use a stride of two to downscale inputs.
The output is then used instead of the original input for further recurrent processing (referred to as "gate" in Fig. 1).
We used batch normalization (Ioffe and Szegedy, 2015) and ReLU nonlinearity in this model, and batch normalization was not shared over time as suggested by (Jastrzebski+2017). -->


<div class="figcenter">

<img src="/2026assets/2018Kubillus_CORnet_fig2.svg" style="width:66%;">
</div>
<div class="figcaption">

図 2. 時間軸に沿ったネットワークの展開。<br/>
リカレントネットワークでは、情報を計算素子を通じて複数回渡す必要がある。これにより、計算の順序をどう定めるかという問題が生じる。リカレントモデルの標準的な機械学習実装（左）では、各時間ステップで情報が入力から出力（この例では復号化器）へと渡される。対照的に、生物系（右）では、入力は段階的に出力へと変換される。$t=0$ の時点では、最初の領域（この場合は  V1）のみが入力を処理し、その計算結果を出力として V2 に送る。$t=1$ の時点では、V2 が V1 の出力を処理する一方で、V1 はすでに更新された内部状態を用いて新しい入力を処理している。元の入力が最終的に IT に到達するまでには 4 つの時間ステップを要する。一方、非生物学的ネットワークのアンロールでは、入力は V1 に供給されると同時にITに到達する。右図は、CORnet-R において再帰をどのように適用しているかを示している。水平の破線は、図 1 で破線として示された領域内再帰の実装である。この 2 種類のアンロール法の違いは、フィードバック接続（V4 から V1 への薄い灰色の破線矢印）が導入されたときに最も顕著になる。標準的な再帰ネットワークでは、V4 からの情報は V1 へと送られるが、V1 はすでにその入力を処理済みであるため、この情報は利用されない。生物系では、$t=1$ の時点で V4 からのフィードバックが V1 への入力と組み合わされるため、V1 の下流におけるさらなる処理に即座に影響を及ぼすことになる。
<!-- Fig. 2. Network unrolling in time. 
A recurrent network needs to pass information through its computational units multiple times. This poses a problem: What is the order of computations? In standard machine learning implementations of recurrent models (left), information is passed at each time step from inputs to outputs (i.e., to decoder in our case). In contrast, in biological systems (right), inputs are transformed to outputs in a stepwise fashion. At $t=0$, only the first area (V1 in this case) processes an input and sends the output of this computation to V2. At t = 1, V2 processes V1’s output, while V1 is already processing a new input with an updated internal state. It takes four time steps for the original input to finally reach IT, whereas in a non-biological unrolling of a network the input reaches IT at the same time as it is fed to V1. The diagram on the right illustrates how we apply recurrence in CORnet-R. The horizontal dashed lines are the implementation of the within area recurrence shown as dashed lines in Fig. 1. The difference between the two kinds of unrolling would become most dramatic when a feedback connection is introduced (dim gray dashed arrows from V4 to V1). In standard recurrent networks, information from V4 would be sent down to V1 but since V1 has already processed its inputs, this information would not be utilized. In biological systems, at $t=1$ feedback from V4 would be combined with inputs to V1, so it would readily affect further processing downstream of V1. -->
</div>


---

## Brain-Score

* Brain-Score（brain-score.org）は、AI モデルが霊長類・ヒトの脳活動や行動とどれだけ一致するかを採点する、オープンソースのベンチマーク基盤。
* Brain-Score のデータセットは「視覚（主にマカク電気生理＋ヒト行動）」と「言語（ヒトfMRI/ECoG＋読み時間）」の 2 系統。
* 1 データセットに複数の指標を組み合わせて、ベンチマークとして運用されている。

### 基本情報

- 起源： Martin Schrimpf の MIT 脳認知科学科での博士研究として始まり、その後 MIT Quest (現在は Siegel Family Quest for Intelligence/SQI マサチューセッツ工科大学内の組織) と EPFL (ローザンヌ連邦工科大学、スイスの大学)（現在 Schrimpf がここの教員になっている）の共同で発展。DiCarlo 研究室が中心。
- 初出論文：bioRxiv 2018 年の Schrimpf らによる [Which Artificial Neural Network for Object Recognition is most Brain-Like?](https://www.biorxiv.org/content/10.1101/407007v1.full){:target="_blank"}。

### 仕組み

- 複数の神経・行動ベンチマークの合成で、各ベンチマークは特定データセットに特定の指標を適用したもの。
- 研究者が視覚・言語のモデルをアップロードし、数十の実験データセットにわたって神経活動や人間の行動選択との類似度を確認できる。
- ローカル実行も可能だが、ローカルでは公開ベンチマークの一部しか使えず、全ベンチマークで採点するにはサイト経由で提出が必要。
- モジュール式プラグインにより、データ・指標・ベンチマーク・モデルの追加が容易になった。

### 対象領域

- 視覚：腹側視覚路（V1, V2, V4, IT）とコア物体認識。
- 言語：Brain-Score 2.0 で Brain-Score Language が加わり、ヒト言語系に拡張。基盤は PNAS 2021 の論文で、transformer モデルが文に対する神経応答の説明可能分散をほぼ 100 % 予測し、その適合度は次単語予測の精度と強く相関した（他の言語課題とは相関しない）。

### 主要な知見

- 脳スコアは視覚では物体分類性能で予測されるが、ImageNet 精度 70 % までに限られる。言語では次単語予測性能で予測される。
- 50 以上のベンチマークを擁し、最良モデルでも脳データの説明分散は約 50 %。

### 使う前に押さえるべき限界

1. **スコアが高くても、メカニズムが同じとは限らない。** Brain-Score の Gestalt ベンチマークで高得点の ANN が、人間のような Gestalt 処理を示さないという 2026 年の報告がある。線形写像による予測性は表現の同型性の証明にならない。
2. **合成スコアは中身を隠す。** 少数の得意ベンチマークで順位が決まることがある。個別スコアを見ずにランキングを引用するのは粗い議論になる。
3. **言語側はまだ飽和していない。** Schrimpf らは言語の脳整合ベンチマークはまだ未飽和で、改善の余地があると述べている。裏返せば、現行の言語ベンチマークの識別力と網羅性も発展途上ということ。

<!-- 確認できなかった点もあります。言語ベンチマークの具体的なデータセットの言語（英語以外があるか）は、今回の検索では確認できていません。日本語の心理言語データに使えるかが目的であれば、GitHub の brainscore_language` を直接確認する必要があります。
何に使うつもりか（モデル評価か、自前データのベンチマーク化か）を教えてもらえれば、そこを絞って調べます。 -->

Sources:
- [Brain-Score — MIT Quest](https://sqi.mit.edu/research/platforms/brain-score){:target="_blank"}
- [Brain-Score Language — MIT Quest](https://sqi.mit.edu/research/projects/brain-score-language){:target="_blank"}
- [Schrimpf et al. 2018, bioRxiv](https://www.biorxiv.org/content/10.1101/407007){:target="_blank"}
- [Schrimpf et al. 2021, PNAS (DSpace@MIT)](https://hdl.handle.net/1721.1/138214){:target="_blank"}
- [GitHub: brain-score](https://github.com/dicarlolab/brain-score){:target="_blank"}
- [EPFL IC Colloquium](https://memento.epfl.ch/event/ic-colloquium-advancing-system-models-of-brain-lik){:target="_blank"}
- [NTU Seminar 2025](https://www.ntu.edu.sg/computing/news-events/events/detail/2025/04/28/default-calendar/seminar--vision-and-language-in-brains-and-machines){:target="_blank"}

<!-- 2026-10-26 07:00 JST -->



### 前提：データとベンチマークの関係

- ベンチマークの識別子は「データ名-指標名」の形式（例：Rajalingham2018-i2n）。
- スコアはノイズ天井（ceiling）で正規化された 0〜1 の値で、1 は天井レベルの一致を意味する。
- ローカルで使えるのは公開ベンチマークの一部だけ。全ベンチマークで採点するにはサイト経由で提出する必要があり、非公開データ（held-out）が存在する。

### 視覚（brainscore_vision）

- 神経データ（マカク電気生理）：BERGのドキュメントによると、領域ごとの公開ベンチマーク
  - V1：FreemanZiemba2013、102 ニューロン
  - V2：FreemanZiemba2013、103 ニューロン
  - V4：MajajHong2015、88 ニューロン
  - IT：MajajHong2015、168 ニューロン

- 行動データ：Rajalingham2018（物体認識の画像単位パターン、i2n）、Geirhos2021（色・コントラストなどのサブセットで、誤り一貫性を測定）。
- 規模：50 以上のベンチマーク。
<!-- - 今回の検索では、視覚ベンチマークの全リストを一次資料から取得できていません。私の知識ではMarques2020（V1特性）、Kar2019（IT時間動態）などもありますが、未検証です。 -->

### 言語（brainscore_language）

| データ | 計測 | 提示 | 内容 |
|---|---|---|---|
| Pereira2018 | fMRI | 読み | Exp2：9名・384文、Exp3：6名・243文 |
| Blank2014 | fMRI | 聴取 | 5名がNatural Stories Corpusの8物語を聴取。ROI平均 |
| Fedorenko2016 | ECoG | 読み（単語逐次提示） | 短文 |
| Futrell2018 | 読み時間（行動） | 読み | Natural Stories |
| Tuckute2024 | fMRI | 読み | 短文 |

- 研究によっては Narratives（fMRI、聴取、長文）や Wehbe2014 も使われている。<!--ただし、これらがプラットフォームの公式ベンチマークかどうかは確認できていません。-->
- ノイズ天井（PNAS 2021 時点）：Pereira2018 が 0.32、Fedorenko2016 が 0.17、Blank2014 が 0.20。

### 注意点
1. **言語データは天井が低くノイズが大きい。** TopoLM 論文は、Fedorenko2016 は正規化に使うデータのノイズが大きく、平均スコアがこのデータセットに支配されると警告。平均スコアだけ見るのは危険。
2. **言語刺激は英語のみ。** 日本語の心理言語指標で検証したいなら、既存ベンチマークは使えない。自前でベンチマークを作る（プラグイン方式で追加可能）ことになる。
3. **視覚の公開データは小さい。** V4・IT は百数十ニューロン程度。公開データだけで出した結果を Brain-Score と呼ぶのは誤解を招く。

<!-- 次に詰めるべき点として、目的がどちらかで調べる対象が変わります。
- (a) 既存ベンチマークでモデルを評価する
- (b) 日本語データ（例：JALEX 系の読み時間）をベンチマークとして登録する

(b)ならベンチマーク追加の手順と、Futrell2018の実装を雛形として調べます。 -->

文献:
- [BERG: brainscore_vision model card](https://brain-encoding-response-generator.readthedocs.io/en/stable/models/model_cards/brainscore_vision.html){:target="_blank"}
- [BERG: brainscore_language model card](https://brain-encoding-response-generator.readthedocs.io/en/stable/models/model_cards/brainscore_language.html){:target="_blank"}
- [Brain-Score docs: Benchmarks](https://brain-score.readthedocs.io/en/latest/modules/benchmarks.html){:target="_blank"}
- [brainscore_core docs](https://brain-score-core.readthedocs.io/en/latest/modules/benchmarks.html){:target="_blank"}
- [GitHub: brain-score/vision](https://github.com/brain-score/vision){:target="_blank"}
- [Instruction-tuning Aligns LLMs to the Human Brain (arXiv 2312.00575)](https://arxiv.org/pdf/2312.00575){:target="_blank"}
- [From Language to Cognition (arXiv 2503.01830)](https://arxiv.org/html/2503.01830v1){:target="_blank"}
- [Schrimpf et al. 2021 PNAS, Fig. 2](https://pmc.ncbi.nlm.nih.gov/articles/PMC8694052/figure/fig02){:target="_blank"}
- [TopoLM (arXiv 2410.11516)](https://arxiv.org/pdf/2410.11516){:target="_blank"}
- [AlKhamissi 2024 CCN poster](https://nlp.epfl.ch/resources/pdf/posters/alkhamissi-2024-ccn-poster.pdf){:target="_blank"}

# 脳とモデルの比較・ベンチマーク関連プロジェクト URL 一覧

調査日：2026-12-01（Brain-Score に類似するプロジェクトの、ライブラリ・データセット・ベンチマーク・リーダーボード）

## 要素の有無

| プロジェクト | ライブラリ | データセット | ベンチマーク | リーダーボード |
|---|---|---|---|---|
| Brain-Score | ○ | ○（一部公開） | ○ | ○（稼働中） |
| NeuralBench | ○ | 外部から取得 | ○ | ✕（2026 年チャレンジは準備中） |
| Neural Latents Benchmark | ○ | ○（DANDI） | ○ | 閲覧のみ（2026 年 1 月に投稿終了） |
| Algonauts 2025 | 開発キット | ○ | ○ | 終了（結果ページのみ） |
| MOABB | ○ | 外部から取得 | ○ | 論文の結果表のみ |
| CEBRA / NeuroRA / braindecode / EEGDash / torch_brain / Net2Brain / BERG | ○ | 一部 | ✕ | ✕ |

## 人気度（2026-12-01 時点）

指標：GitHub のスター数（リポジトリのページ表示）、PyPI の直近 1 か月のダウンロード数（pypistats.org）、主要論文の被引用数（Semantic Scholar）。

| プロジェクト | GitHub スター | PyPI DL（直近 1 か月） | 主要論文の被引用数 |
|---|---|---|---|
| braindecode | 約 1.3k | 22,316 | 3,721（Schirrmeister et al. 2017） |
| MOABB | 約 1.1k | 21,312 | 取得できず |
| CEBRA | 約 1.1k | 828 | 484 |
| NeuralBench（neuroai リポジトリ全体） | 330 | 2,491 | 2026 年 5 月公開のため少ない |
| Brain-Score | 198（vision）、46（language） | 1,269（brainscore-vision） | 798（2018）＋ 337（2020 Neuron） |
| torch_brain | 97 | 7,623 | — |
| Net2Brain | 109 | — | — |
| EEGDash | 90 | 2,417 | — |
| NLB（nlb_tools） | 72 | 156 | 取得できず |
| BERG | 57 | — | — |
| NeuroRA | 取得できず | 723 | 63 |

### 読み方の注意
- 利用規模で最も人気があるのは braindecode。ただしデコーディング用の道具で、Brain-Score とは種類が違う。
- 「脳とモデルの比較」の中で最も定着しているのは Brain-Score（被引用数で群を抜く）。利用者の多くはウェブサイトから提出するため、スター数・ダウンロード数は低く出る。
- braindecode・MOABB・EEGDash は依存関係で互いのダウンロード数を膨らませている。braindecode は直近 1 週間だけで 13,914 件と月間の 6 割が集中しており、CI などによる一時的な急増の可能性が高い。
- braindecode の被引用数は元論文（EEG デコーディングへの CNN 適用）のもので、ライブラリの利用者数を表さない。
- CEBRA はスター数の割にダウンロード数が少ない（話題性に比べて継続利用は限定的と推測）。
- 未取得：NeuroRA のスター数、MOABB と NLB の被引用数。

## ベンチマーク系

### Brain-Score
- 視覚リーダーボード：https://www.brain-score.org/vision/leaderboard
- Explore / Compare：https://www.brain-score.org/vision/explore ／ https://www.brain-score.org/vision/compare
- Competition 2024：https://www.brain-score.org/competition2024
- ライブラリ（視覚）：https://github.com/brain-score/vision（手元では公開ベンチマークの一部のみ。全ベンチマークはサイトから提出）
- ライブラリ（言語）：https://github.com/brain-score/language
- 共通基盤：https://github.com/brain-score/core
- チュートリアル：https://www.brain-score.org/tutorials/models/quickstart
- データのパッケージング：https://www.brain-score.org/tutorials/benchmarks/data-packaging/
- 提出・プロフィール：https://www.brain-score.org/profile/vision
- API 文書：https://brain-score.readthedocs.io/

### NeuralBench（Meta FAIR）
- コード：https://github.com/facebookresearch/neuroai/tree/main/neuralbench-repo
- 文書：https://facebookresearch.github.io/neuroai/neuralbench/index.html（`pip install neuralbench`）
- 論文：https://arxiv.org/abs/2605.08495
- 2026 年チャレンジ（下書き・仮の値）：https://neural-interfaces26.github.io/

### Neural Latents Benchmark（NLB）
- サイト：https://neurallatents.github.io/
- データ：https://neurallatents.github.io/datasets（本体は DANDI）
- ライブラリ：https://github.com/neurallatents/nlb_tools（`pip install nlb-tools`、テスト分割の正解データ同梱）

### Algonauts 2025
- チャレンジ：https://algonautsproject.com/challenge.html
- 結果：https://algonautsproject.com/2025/challenge.html#Competition
- アーカイブ：https://algonautsproject.com/2025/archive.html
- 2021 年版：https://algonautsproject.com/2021/index.html
- 論文：https://arxiv.org/abs/2501.00504
- 優勝チーム（Meta）のコード：https://github.com/facebookresearch/algonauts-2025
- 未確認：Codabench の URL、データ・開発キットのリポジトリ（courtois-neuromod/algonauts_2025.competitors と推定）

### MOABB
- ライブラリ：https://github.com/NeuroTechX/moabb
- ベンチマーク結果表：https://neurotechx.github.io/moabb/paper_results.html
- 論文：https://arxiv.org/abs/2404.15319

## ライブラリ系

### CEBRA
- コード：https://github.com/AdaptiveMotorControlLab/CEBRA（v0.4.0 以降 Apache 2.0）
- API 文書：https://cebra.ai/docs/api.html
- デモ：https://cebra.ai/docs/demos.html ／ https://github.com/adaptivemotorcontrollab/cebra-demos（データは FigShare）

### NeuroRA
- コード：https://github.com/ZitongLu1996/NeuroRA
- 文書：https://neurora.github.io/documentation
- PyPI：https://pypi.org/project/neurora

### braindecode
- コード：https://github.com/braindecode/braindecode
- 文書：https://braindecode.org

### EEGDash
- 文書・カタログ：https://eegdash.org
- コード：https://github.com/eegdash/EEGDash
- Hugging Face（データセット別の入口。例）：https://huggingface.co/datasets/EEGDash/nm000235
- AWS 公開データ：https://registry.opendata.aws/eegdash/（s3://eegdash/）

### torch_brain（temporaldata・brainsets を統合）
- コード：https://github.com/neuro-galaxy/torch_brain
- 文書：https://torch-brain.readthedocs.io/
- 旧 brainsets 文書：https://brainsets.readthedocs.io/en/stable/（Neuroprobe Benchmark のチュートリアルあり）

### Net2Brain
- コード：https://github.com/cvai-roig-lab/Net2Brain
- 文書：https://net2brain.readthedocs.io/en/latest/
- 論文：https://www.frontiersin.org/articles/10.3389/fninf.2025.1515873/full

### BERG（Brain Encoding Response Generator）
- コード：https://github.com/gifale95/BERG
- 文書：https://brain-encoding-response-generator.readthedocs.io/en/stable/
- サイト：https://gifale95.github.io/BERG（THINGS EEG2 で学習した EEG エンコーディングモデルを含む）
- モデル置き場（CC BY-NC 4.0）：https://registry.opendata.aws/brain-encoding-response-generator/

## 関連
- ReAlnet：https://github.com/ZitongLu1996/ReAlnet
- THINGS EEG2：https://osf.io/3jk45/


# Braindecode


**Brain-Score における Encoding**<br/>
<img src="/2026assets/20261130chatgpt_fig8.svg" style="width:44%;">

**Braindecode における Decoding**<br/>
<img src="/2026assets/20261130chatgpt_fig9.svg" style="width:44%;">

<div class="figcaption">
典型的な利用方法の比較。上図は刺激から神経活動を予測し、下図は神経活動から刺激・行動を予測する。
</div>

### 5.1 Brain-Score：Encoding model

刺激を $\mathbf s_i$ として、ANN の第 $l$ 層の内部表現を以下のように定義する。
$$
\mathbf{h}_{i}^{(l)}=f_\theta^{(l)}\of{\mathbf{s}_i}
$$

PLS などの線形写像を用いて神経活動を予測する。
$$
\hat{\mathbf{x}}_{i,t} = \mathbf{W}_{t}^{(l)}\mathbf{h}_{i}^{(l)} + \mathbf{b}_t,
$$

実測値との整合性を評価する。
$$
r_{c,t} = \operatorname{corr}_{i}\of{x_{i,c,t},\hat{x}_{i,c,t}}
$$

Brain-Score の多くの神経活動ベンチマークでは、PLS や Ridge Regression などが用いられる。上式はそれを EEG に適用した場合の概念的定式化である。実際のスコア集約方法やノイズ天井による補正はベンチマークによって異なる。


<div class="figcenter">

<img src="/2026assets/20261130chatgpt_fig10a.svg" style="width:66%;">
<div class="figcaption">

三つの方法論の相違。GP prior による潜在状態間の依存関係は、必ずしも Markov 的な状態遷移を意味しない。
</div></div>


数理的には、GPJM の場合は以下の同時分布を考える。
$$
p\of{\mathbf{X},RT,\mathbf{Z}} = p_{\mathrm{GP}}\of{\mathbf{Z}} p_\theta\of{\mathbf {X}\mid\mathbf{Z}} p_\psi\of{RT\mid\mathbf{Z}}
$$

EEGNet や Deep4Net では、通常、このような同時分布を明示的には定義しない。
<center style="width:88%;">

| 研究上の問い                    | 対応する方     |
|-------------------------|--------------------|
| ANN の内部表現は脳活動と対応するか       | Brain-Score          |
| EEG に刺激の情報が含まれているか        | EEGNet・Deep4Net      |
| EEG から反応時間を予測できるか         | EEGNet・Deep4Net の回帰版 |
| EEG と RT は共通の潜在過程から生成されるか | GPJM                 |
| 潜在状態は時間的にどう発展するか          | GP-SSM など            |
</center>


### 分類

#### A. Encoding — 神経活動の予測

<div class="figcenter">
<img src="/2026assets/20261130chatgpt_fig21.svg" style="width:66%;">
</div>

$$
p(\mathbf{X}\mid\mathbf{s})
$$

Brain-Score、BERG、Algonauts、Net2Brain

#### B. Decoding — 行動・刺激の予測

<div class="figcenter">
<img src="/2026assets/20261130chatgpt_fig22.svg" style="width:66%;">
</div>

$$
p(y\mid\mathbf X)
$$

Braindecode、NeuralBench、MOABB

#### C. Representational Alignment — 表現構造の対応

<div class="figcenter">
<img src="/2026assets/20261130chatgpt_fig23.svg" style="width:66%;">
</div>

$$
\operatorname{sim}(D_{\mathrm{ANN}},D_{\mathrm{EEG}},D_{\mathrm{behavior}})
$$

NeuroRA、Net2Brain、THINGS を用いた解析

#### D. Latent Representation — 潜在表現の学習

<div class="figcenter">
<img src="/2026assets/20261130chatgpt_fig24.svg" style="width:66%;">
</div>

$$
\mathbf z=f_\theta(\mathbf X)
$$

CEBRA、NLB における潜在変数モデルの一部。行動・時間は学習の制約としても利用される。

#### E. Joint Generative Modeling — 同時生成モデル

<div class="figcenter">
<img src="/2026assets/20261130chatgpt_fig25.svg" style="width:66%;">
</div>

$$
p(\mathbf X,y,\mathbf Z)=p(\mathbf Z)p(\mathbf X\mid\mathbf Z)p(y\mid\mathbf Z)
$$

GPJM などの確率的生成モデル
A、B、C については、既に成熟したライブラリや大規模ベンチマークが存在する。

D についても CEBRA や Neural Latents Benchmark のような研究基盤が存在する。

一方、E に相当する、神経活動と行動の同時生成を中心とした汎用的なベンチマークについては、今回の調査範囲では Brain-Score に匹敵する規模のものは確認できなかった。

ただし、これは個別の同時生成モデルに関する研究が存在しないことを意味しない。

