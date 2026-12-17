---
title: "第13回 2026年度開講 駒澤大学 認知心理学研究"
author: "浅川 伸一"
layout: home
---
<link href="/css/asamarkdown.css" rel="stylesheet">

<div align="right">
<a href='mailto:educ0233@komazawa-u.ac.jp'>Shin Aasakawa</a>, all rights reserved.<br>
Date: 18/Dec/2026<br/>
Appache 2.0 license<br/>
</div>

$$
\newcommand{\of}[1]{\left(#1\right)}
\newcommand{\Of}[1]{\left[#1\right]}
\newcommand{\KL}[2]{\operatorname{KL}\left(\left.{#1}\right\|{#2}\right)}
\newcommand{\given}[1]{\left|{#1}\right.}
\newcommand{\mb}[1]{\mathbf{#1}}
$$


##### Colab 実習ファイル

* [20261215NOD_EEG_demo.ipynb <img src="/assets/colab_icon.svg">](https://colab.research.google.com/github/komazawa-deep-learning/komazawa-deep-learning.github.io/blob/master/2026notebooks/20261215NOD_EEG_demo.ipynb){:target="_blank"}
* [2024_1213royabel_BU_TD_multi_mnist.ipynb <img src="/assets/colab_icon.svg">](https://colab.research.google.com/github/komazawa-deep-learning/komazawa-deep-learning.github.io/blob/master/2024notebooks/2024_1213royabel_BU_TD_multi_mnist.ipynb)
* [2024_1220Karapetian_demo.ipynb <img src="/assets/colab_icon.svg">](https://colab.research.google.com/github/komazawa-deep-learning/komazawa-deep-learning.github.io/blob/master/2024notebooks/2024_1220Karapetian_demo.ipynb)
* [カルマンフィルタ実習 <img src="/assets/colab_icon.svg">](https://colab.research.google.com/github/komazawa-deep-learning/komazawa-deep-learning.github.io/blob/master/2025notebooks/2025_1003kalman_filter_olivetti_face.ipynb){:target="_blank"}


* エンコーダ・デコーダモデル 浅川：エンコーダ・デコーダモデル [Gwilliams&King2020](https://doi.org/10.7554/eLife.56603){:target="_blank"} では，出力系まで考慮したモデルが求められる。入力と出力との相互作用に，リカレント，フィードフォワードのいずれの処理を考える

## 参考資料

* [7–1 リカレントニューラルネットワーク](/2022/6657.pdf){:target="_blank"}
* [7–1 リカレントネットワークによる文法学習](/2022/6685.pdf){:target="_blank"}

* [Bahdanau and Loung attentions <img src="/assets/colab_icon.svg">](https://colab.research.google.com/github/komazawa-deep-learning/komazawa-deep-learning.github.io/blob/master/2021notebooks/2021_1022Two_attentions_additive_and_multiplicative_Seq2seq.ipynb)

* [系列探索と逆行流: 視覚野における双方向情報フローの計算モデル](/2023cogpsy/2021Ullman_bu_td_ja.pdf){:target="_blank"}
* [ボトムアップ・トップダウンの反復処理による画像解釈](/2023cogpsy/1995Ullman_bidirectional_cortex_ja.pdf){:target="_blank"}
* [神経活動と行動指標の不確実性を統一して扱う結合潜在過程モデル](/2026cogpsy/2026jcss_slides.html){:taret="_blank"}

# Gwilliams & King (2020) リカレント処理が階層的決定のカスケードを支援

Recurrent processes support a cascade of hierarchical decisions, Gwilliams and King. eLife 2020;9:e56603. DOI: [https://doi.org/10.7554/eLife.56603](https://doi.org/10.7554/eLife.56603){:target="_blank"}

<div class="abstract">

知覚は，フィードフォワード処理とリカレント処理の複雑な相互作用に依存している。しかし，フィードフォワードとリカレントの情報処理機構は広く研究されている一方で，リカレントの情報処理機構はほとんど解明されていない。ここでは，脳磁図を用いて，曖昧さの程度をパラメトリックに操作した文字や数字によって誘発される，読みのフィードフォワード過程とリカレント過程を局在化，追跡，解読する。その後の活動は，側頭葉，頭頂葉，前頭前野に分布し，順次 5 段階の表現が生成され，行動特異的な運動信号へと至る。我々の復号化解析により，これらの脳反応の内容とタイミングの両方が，リカレント神経集合体の階層によって最もよく説明できることが明らかになった。これらの結果は，リカレント処理が，被験者の知覚報告や反応時間を最終的に説明する決定のカスケードを，長時間にわたってどのように生成するかを示している。
<!-- Perception depends on a complex interplay between feedforward and recurrent processing. Yet, while the former has been extensively characterized, the computational organization of the latter remains largely unknown. Here, we use magneto-encephalography to localize, track and decode the feedforward and recurrent processes of reading, as elicited by letters and digits whose level of ambiguity was parametrically manipulated. We first confirm that a feedforward response propagates through the ventral and dorsal pathways within the first 200 ms. The subsequent activity is distributed across temporal, parietal and prefrontal cortices, which sequentially generate five levels of representations culminating in action-specific motor signals. Our decoding analyses reveal that both the content and the timing of these brain responses are best explained by a hierarchy of recurrent neural assemblies, which both maintain and broadcast increasingly rich representations. Together, these results show how recurrent processes generate, over extended time periods, a cascade of decisions that ultimately accounts for subjects’ perceptual reports and reaction times. --> 
</div>

# 1. はじめに<!-- ## 1. Introduction-->

網膜から発せられる豊かな感覚フローを処理するために，脳は一次視覚野に端を発し，下側頭皮質，背側頭頂皮質，前頭前野に至る階層的ネットワークを動員する (Hubel&Wiesel1962, Maunsell&van_Essen1983, Riesenhuber&Poggio1999, DiCarlo+2012)。
<!--To process the rich sensory flow emanating from the retina, the brain recruits a hierarchical network originating in the primary visual areas and culminating in the infero-temporal, dorso-parietal and pre-frontal cortices (Hubel&Wiesel1962, Maunsell&van_Essen1983, Riesenhuber&Poggio1999, DiCarlo+2012). -->

理論的には，このような神経階層をフィードフォワードでリクルートすることで，視覚的物体を認識する能力を説明することができる。例えば，最近の研究では，物体を分類するように訓練された人工的なフィードフォワード神経回路網が，側頭下皮質で誘発されるものと同様の活性化パターンを生成することが示されている (Yamins+2014, Schrimpf+2019, Khaligh-Razavi&Kriegeskorte2014, Cichy+2016)。
<!-- In theory, the feedforward recruitment of this neural hierarchy could suffice to explain our ability to recognize visual objects. For example, recent studies demonstrate that artificial feedforward neural networks trained to categorize objects generate similar activations patterns to those elicited in the infero-temporal cortices (Yamins+2014, Schrimpf+2019, Khaligh-Razavi&Kriegeskorte2014, Cichy+2016). -->

しかし，フィードフォワードアーキテクチャは処理段階の数が決まっているため，多くの神経現象や知覚現象を説明することができない。例えば，被験者が物体を認識するのにかかる時間は，試行ごとにかなり異なる (Ratcliff&Smith2004)。また，視覚刺激に対する神経反応は，一般に視覚階層のフィードフォワード採用 200 ミリ秒を超える (Dehaene&Changeux2011a, Lamme&Roelfsema2000)。
<!-- However, feedforward architectures have a fixed number of processing stages and are thus unable to explain a number of neural and perceptual phenomena. For example, the time it takes subjects to recognize objects considerably varies from one trial to the next (Ratcliff&Smith2004). In addition, the neural responses to visual stimuli generally exceed the 200 ms feedforward recruitment of the visual hierarchy (Dehaene&Changeux2011a, Lamme&Roelfsema2000). -->

多くの研究が，リカレント処理がこのような行動や神経ダイナミクスを説明することを示している(Lamme&Roelfsema2000, Gray+1989, Gold&Shadlen2007, Shadlen&Newsome2001, O'Connell+2012, Spoerer+2017, Kar+2019, Kietzmann+2019, Spoerer+2019)。この見解では，リカレント処理は主に，行動の決定がトリガーされるまで，感覚的証拠を蓄積することからなる (O'Connell+2012, Mohsenzadeh+2018, Rajaei+2019)。
<!-- A large body of research shows that recurrent processing accounts for such behavioral and neural dynamics (Lamme&Roelfsema2000, Gray+1989, Gold&Shadlen2007, Shadlen&Newsome2001, O’Connell+2012, Spoerer+2017, Kar+ 2019, Kietzmann+2019, Spoerer+2019).
In this view, recurrent processing would mainly consist of accumulating sensory evidence until a decision to act is triggered (O’Connell+2012, Mohsenzadeh+2018, Rajaei+2019). -->

しかし，リカレント処理の正確な神経細胞組織や計算機組織は，システムレベルでは依然として不明である。特に，異なるリカレント集合体がどのように一連の階層的決定を実行しているのかは，依然として大きな未知数である。
<!-- However, the precise neuronal and computational organization of recurrent processing remains unclear at the system level. In particular, how distinct recurrent assemblies implement series of hierarchical decisions remains a major unknown. -->

この問題を解決するために，我々は脳磁図 (MEG) と構造的磁気共鳴画像法 (MRI) を用いて，コンピュータ画面に短時間表示された様々な曖昧な文字によって誘発されるフィードフォワード過程 (0～200 ミリ秒) とリカレント過程 (200 ミリ秒以上) を，全脳活動から局在化，追跡，復号化する。我々は，視覚経路に沿って分布する遅発的かつ持続的な神経活動が，長時間にわたって，最終的に被験者の知覚報告を予測するカテゴリ決定のカスケードを生成することを示した。
<!-- To address this issue, we use magneto-encephalography (MEG) and structural magnetic-resonance imaging (MRI) to localize, track and decode, from whole-brain activity, the feedforward (0–200 ms) and recurrent processes (>200 ms) elicited by variably ambiguous characters briefly flashed on a computer screen. We show that the late and sustained neural activity distributed along the visual pathways generates, over extended time periods, a cascade of categorical decisions that ultimately predicts subjects’ perceptual reports. -->


# 2. 結果<!-- # 2. Results-->
## 2.1 刺激の同一性に関する主観的報告はカテゴリカル<!--2.1 Subjective reports of stimulus identity are categorical-->

知覚認識の脳と計算基盤を調査するため，King&Dehaene2014a に記載されている視覚文字を使用した。これらの刺激は，個々のエッジ (以下，画素 pixel と呼ぶ) のコントラストを変化させることで，特定の文字と数字の間で計量的に変形 (モーフィング) することができる (図 1A-B)。
<!--To investigate the brain and computational bases of perceptual recognition, we used visual characters as described in King&Dehaene2014a. These stimuli can be parametrically morphed between specific letters and digits by varying the contrast of their individual edges, hereafter referred to as pixels (Figure 1A–B). -->

これらの刺激がカテゴリ知覚を生み出すことを確認するために，8 人のヒト被験者に，各刺激提示後に円盤をクリックして連続的な主観的報告を求めた (実験 1. 図 1A)。この円盤上の反応の半径と角度は，それぞれ刺激の主観的な可視性と主観的な同一性を示した。次に，(i) 報告された角度と (ii) 刺激の証拠 (すなわち，画素から予想される角度) を，各 変形 (morph) ごとに別々に比較した (例：5-6，6-8 など)。主観的な報告はカテゴリ別であり，交差検証されたシグモイドモデルは，線形モデル (r=0.46±0.043, p=0.002, シグモイド＞線形：p=0.017 図 1B-C) よりも被験者の反応をよく予測した (r=0.49±0.05, p=0.002)。
<!-- To check that these stimuli create categorical percepts, we asked eight human subjects to provide continuous subjective reports by clicking on a disk after each stimulus presentation (Experiment 1. Figure 1A). The radius and the angle of the response on this disk indicated the subjective visibility and the subjective identity of the stimulus, respectively. We then compared (i) the reported angle with (ii) the stimulus evidence (i.e. the expected angle given the pixels) for each morph separately (e.g. 5–6, 6–8, etc). Subjective reports were categorical: cross-validated sigmoidal models better predicted subjects’ responses (r=0.49±0.05, p=0.002) than linear models (r=0.46±0.043, p=0.002, sigmoid > linear: p=0.017 Figure 1B–C). -->

我々はこの実験パラダイムを，3 つの主要な点を修正することによって MEG 実験に適応させた (実験 2)。第一に，視覚単語形態野 (VWFA: visual word form area) と数形態野 (NFA: number form area) で巨視的に区別可能な脳反応を引き起こすために，文字と数字の間で変形可能な刺激を使用した (Dehaene&Cohen2011b, Shum+2013)。第 2 に，隣接刺激 (クラウディング) (Strasburger+2011, Pelli+2004) を介してリカレント過程を誘発する可能性を高めるために，標的刺激の隣に 2 つの課題と無関係なフランカを追加した (図 1D)。この仮定は過去の研究に基づくものであり，本研究では混雑の効果を明確には検証していないことに注意されたい。 第 3 に 17 人の新しい被験者が，2 択の強制選択ボタンを押すことによって主観的同一性を報告した。 同一性と反応の対応付けは，文字／数字のカテゴリーに直交し，48 試行のブロックごとに変更された。 合計 1920 の試行があり，そのうち 320 試行は受動的に提示され，曖昧ではなく，反応を必要としなかった。
<!-- We adapted this experimental paradigm for an MEG experiment by modifying three main aspects (Experiment 2). First, we used stimuli that could be morphed between letters and digits, to trigger macroscopically distinguishable brain responses in the visual word form area (VWFA) and number form area (NFA) (Dehaene&Cohen2011b, Shum+2013). Second, we added two task-irrelevant flankers next to the target stimulus (Figure 1D) to increase our chances of eliciting recurrent processes via crowding (Strasburger+2011, Pelli+2004). Note that this assumption is based on previous work; we did not test the effect of crowding explicitly in this study. Third, a new set of 17 subjects reported subjective identity via a two-alternative forced-choice button press. The identity-response mapping was orthogonal to the letter/digit category and changed on every block of 48 trials. There were 1920 trials total, 320 of which were presented passively, were not ambiguous and did not require a response. -->

曖昧でない試行 (92％, p<0.001) に比べ，曖昧な試行 (65％) の方が成績が悪かった。さらに，反応時間は不確実性 (刺激のあいまいさ) に応じてわずかに，そして一貫して増加した。例えば，非常にあいまいな刺激は 690 ミリ秒以内に識別されたが，あいまいでない刺激は 624 ミリ秒以内に識別された (z=-21.68, p<0.001) (図 1E-F)。被験者はできるだけ早く反応するよう求められたが，観察された反応時間は全体的にかなり遅く，課題の難しさを反映していた。
<!-- Perceptual reports followed a similar sigmoidal pattern to Experiment 1: performance was worse for more ambiguous trials (65%) as compared to unambiguous trials (92%, p<0.001). In addition, reaction time slightly, and consistently, increased with uncertainty (i.e. how ambiguous the stimulus is). For example, highly ambiguous stimuli were identified within 690 ms, whereas non-ambiguous stimuli were identified within 624 ms (z=-21.68, p<0.001) (Figure 1E–F). Although subjects were asked to respond as quickly as possible, the observed reaction times were overall quite slow, reflecting the difficulty of the task. -->

<div class="figcenter">
<img src="/2026assets/elife-56603-fig1-v2.jpg" width="66%">
</div>
<div class="figcaption" style="width:88%">

**図 1. 実験プロトコルと行動結果**<br/>
**(A)** 実験 1: 8 人の被験者が，コンピュータ画面の中央で短時間点滅する，さまざまにあいまいな数字について知覚判断を行った。
(i) 円盤上の半径と (ii) 角度は，それぞれ (i) 主観的視認性と (ii) 主観的同一性を示す。<br/>
**(B)** 色分けされた各刺激の分布 (領域) と平均反応 (点) 位置。<br/>
**(C)** 上のプロットは，B と同じデータをモルフ・セットごとに分解したものである。x 軸は刺激の画素 (色分けされている) が与えられたときに予想される角度を示し，以下エビデンスと呼ぶ。Y 軸は，刺激の証拠に対する平均応答の角度を示す。下のプロットは同じデータをモルフごとにグループ化したものである。<br/>
**(D)** 実験 2：17 人の被験者が，短時間フラッシュされパラメトリックに操作されたモーフを，二者択一の強制選択を使って分類した。刺激と反応の対応付けはブロックごとに変化させた。<br/>
**(E)** カテゴリー証拠 (刺激が客観的に文字に対応する程度) の関数としての平均反応時間。<br/>
**(F)** カテゴリー的証拠の関数として，文字を報告する平均確率。<br/>
**(G)** dSPM を用いて推定された誘発活動，全試行，全被験者に渡って推定された。これらのデータは動画 1 にも表示されている。エラーバーは被験者間の標準誤差 (SEM) を示す。
<!-- Figure 1. Experimental protocol and behavioral results.
Experiment 1: eight human subjects provided perceptual judgments on variably ambiguous digits briefly flashed at the center of a computer screen (A).
Reports were made by clicking on a disk, where (i) the radius and (ii) the angle on the disk indicate (i) subjective visibility and (ii) subjective identity respectively.
(B) Distribution (areas) and mean response (dots) location for each color-coded stimulus.
(C) Top plots show the same data as B, broken down for each morph set.
The x-axis indicates the expected angle given the stimulus pixels (color-coded), hereafter referred to as evidence.
The y-axis indicates the angle of the mean response relative to stimulus evidence.
The bottom plot shows the same data, grouped across morphs.
(D) Experiment 2: seventeen subjects categorized a briefly flashed and parametrically manipulated-morph using a two-alternative forced-choice.
Stimulus-response mapping changed on every block. (E) Mean reaction times as a function of categorical evidence (the extent to which the stimulus objectively corresponds to a letter).
(F) Mean probability of reporting a letter as a function of categorical evidence.
(G) Evoked activity estimated with dSPM and estimated across all trials and all subjects.
These data are also displayed in Video 1.
Error-bars indicate the standard-error-of-the-mean (SEM) across subjects. -->
</div>

<center>
<video controls src="/2026assets/elife-56603-video1.mp4" muted="false" style="width:33%;float:center"></video>
<video controls src="/2026assets/elife-56603-video2.mp4" muted="false" style="width:49%;float:center"></video>
</center>

## 2.2 神経表象は時間と空間にわたって機能的に組織化される<!-- ## Neural representations are functionally organized over time and space-->

ここでは，被験者が生の視覚入力を知覚報告に変換する一連の決定を分解することを目的とした。この目的のため，動的統計的パラメータ写像法 (dSPM, Dale+2000) を用いて MEG 信号を被験者の構造 MRI 上に局在化し，これらの信号源推定値を共通の脳座標上に変換 (モーフィング) した (Fischl2012, Gramfort+2014)。その結果，刺激は平均して 70 ミリ秒前後に一次視覚野で鋭い反応を引き起こし，続いて最初の 150～200 ミリ秒以内に腹側および背側の視覚経路に沿って速いフィードフォワード反応を引き起こすことが確認された。200 ミリ秒後，刺激開始後 500-600 ミリ秒まで，活動は持続し，連合皮質全体に広く分布した (図1G および動画 1)。
<!--Here, we aimed to decompose the sequence of decisions that allow subjects to transform raw visual input into perceptual reports. To this aim, we localized the MEG signals onto subjects’ structural MRI with dynamic statistical parametric mapping (dSPM, Dale+2000), and morphed these source estimates onto a common brain coordinate (Fischl2012, Gramfort+2014). The results confirmed that the stimuli elicited, on average, a sharp response in the primary visual areas around 70 ms, followed by a fast feedforward response along the ventral and dorsal visual pathways within the first 150–200 ms. After 200 ms, the activity appeared sustained and widely distributed across the associative cortices up until 500–600 ms after stimulus onset (Figure 1G and Video 1). -->

これらの神経反応の基礎となる処理段階を分離するために，本研究で変化させた 5 つの直交特徴 ((1)刺激の位置，(2) その同一性，(3) 知覚されたカテゴリー，(4) その不確実性，(5) 対応するボタン押下) に基づいて，(i) 全単一変量解析，(ii) 時間復号化解析，(iii) 空間復号化解析を適用した。
<!-- To separate the processing stages underlying these neural responses, we applied (i) mass-univariate; (ii) temporal decoding and (iii) spatial decoding analyses based on the five orthogonal features varying in our study: (1) the position of the stimulus, (2) its identity, (3) its perceived category, (4) its uncertainty and (5) its corresponding button press. -->

### 2.2.1 全体の単一変量解析<!--Mass-univariate-->

まず，時間と空間にわたるソース局在神経応答を，注目する 5 つの予測因子の関数としてモデル化した (特徴空間では多変量，ソース空間では単一変量)。回帰式の $\beta$ 係数を被験者ごとに別々に推定し，時空間クラスター検定にかけた (図 2A 詳細は材料と方法節に記載)。刺激位置については 2 つのクラスターが見つかった。1 つは左半球 (源数=2562，平均 t 値=2.87, 20-1560ms, p=0.001)，もう 1 つは右半球 (源数=2562, 平均 t 値=2.92, 40-1560ms, p=0.0005) であった。刺激の同一性にも 2 つのクラスターが生じた。1 つは左半球で (源数=1946，平均 t 値=2.54, 100-840 ミリ秒, p=0.0005)，もう 1 つは右半球で (音源数=2118，平均 t 値=2.48，120-860 ミリ秒，p=0.001) であった。決定については有意なクラスターは認められなかったが，最大のクラスターは 210～320 ms であった (平均 t 値=1.79，p=0.21)。不確実性は 2 つのクラスターを誘発した。1 つは左半球 (情報源数=2485，平均 t 値=2.42，280-1560，p=0.001)，もう 1 つは右半球 (情報源数=2319，平均 t 値=2.4，340-1560 ms，p=0.008) であった。運動側では 2 つのクラスターが生じた。1 つは左半球 (情報源数=2523，平均 t 値=2.56，280-1560，p=0.0005)，もう 1 つは右半球 (情報源数=2525，平均 t 値=2.66，280-1560 ms，p=0.0005) であった。これらの結果の完全な表示については，図 2, 補足図 4-8 参照。
<!-- First, we modeled the source localized neural responses over time and space as a function of the five predictors of interest (multivariate in feature space, univariate in source space). Regressor beta coefficients were estimated for each subject separately, then submitted to a spatio-temporal cluster test (Figure 2A, details provided in Materials and methods). For stimulus position two clusters were found. One in the left hemisphere (number of sources=2562, mean t-value=2.87, 20–1560 ms, p=0.001); and one in the right (number of sources=2562, mean t-value=2.92, 40–1560 ms, p=0.0005). Stimulus identity also elicited two clusters. One in the left hemisphere (number of sources=1946, mean t-value=2.54, 100–840 ms, p=0.0005); and one in the right (number of sources=2118, mean t-value=2.48, 120–860 ms, p=0.001). No significant clusters were found for decision, but the largest cluster ranged from 210 to 320 ms (mean t-value=1.79, p=0.21). Uncertainty elicited two clusters. One in the left hemisphere (number of sources=2485, mean t-value=2.42, 280–1560, p=0.001); and one in the right (number of sources=2319, mean t-value=2.4, 340–1560 ms, p=0.008). Motor side resulted in two clusters. One in the left hemisphere (number of sources=2523, mean t-value=2.56, 280–1560, p=0.0005); and one in the right (number of sources=2525, mean t-value=2.66, 280–1560 ms, p=0.0005). See Figure 2 — figure supplements 4–8 for a full display of these results. -->

知覚カテゴリでは，多重比較で補正しても有意な結果は得られなかった。従って，残りの分析は多変量解析手法 (特徴空間では一変量，音源空間では多変量) に基づき，実験操作に対して非常に優れた統計的感度を提供する。全体単一変量アプローチと多変量アプローチの感度の直接比較を図 2 に示す。
<!-- The perceived category did not yield significant results after correction for multiple comparisons. Thus, the rest of our analyses are based on multivariate techniques (univariate in feature space, multivariate in source space), which provide highly superior statistical sensitivity to our experimental manipulations. The direct comparison between the sensitivity of the mass-univariate versus multivariate approaches are shown in Figure 2. -->

<div class="figcenter">
<img src="/2026assets/elife-56603-fig2-v2.jpg" width="66%">
</div>
<div class="figcaption">

**図 2. 時空間階層**<br/>
**(A)** 全体の単一変量統計量。<br/>
各行は，単回誘発活動と本研究で直交的に変化させた 5 つの特徴量のそれぞれとの回帰から得られた被験者間の平均ベータ係数をプロットしたものである。これらの結果は動画 2 に表示されている。色は，補正前の p<0.1 を超える t 値に基づいて閾値が設定されている。この閾値を選んだのは，単変量検定で知覚カテゴリーが有意閾値を超えなかったからである。<br/>
**(B)** 空間復号化器は，各音源について別々にすべての時間標本にわたって適合させた線形モデルで構成され，各特徴がどこで復号化できるかを要約している。線は，被験者間の復号化得点の有意なクラスターを示す。<br/>
**(C)** 時間復号化は，すべての MEG チャンネルにわたってフィットした線形モデルで構成され，各時間サンプルについて別々に，各特徴がいつ復号化できるかを要約している。各表現の連続的な生成を強調するために，復号化得点はそれぞれのピークで正規化されている。その他の非正規化復号化タイムコースは，図 2 の補遺 1 および 2 にある。<br/>
**(D)** 各被験者 (点) と各特徴 (色) について，時間的復号化のピークと開始をプロットした。<br/>
**(E)** 空間復号化のピークを各被験者 (点) と各特徴 (色) でプロットしたもの。この論文のオンライン版には，図 2 の補足図が含まれている：
<!-- Figure 2. Spatio-temporal hierarchy.
(A) Mass-univariate statistics.
Each row plots the average-across-subjects beta coefficients obtained from regression between single-trial evoked activity and each of the five features orthogonally varying in this study.
These results are displayed in Video 2.
Colors are thresholded based on t-values that exceed an uncorrected p< 0.1.
We chose this threshold because the perceptual category did not exceed the significance threshold in the univariate tests.
(B) Spatial-decoders, consisting of linear models fit across all time sample for each source separately, summarize where each feature can be decoded.
Lines indicate significant clusters of decoding scores across subjects cluster-corrected p< 0.05.
(C) Temporal-decoders, consisting of linear models fit across all MEG channels, for each time sample separately, summarize when each feature can be decoded.
To highlight the sequential generation of each representation, decoding scores are normalized by their respective peaks. Additional non-normalized decoding timecourses are available in Figure 2—figure supplements 1 and 2.
(D) The peak and the start of temporal decoding plotted for each subject (dot) and for each feature (color).
(E) The peak spatial decoding plotted for each subject (dot) and for each feature (color).
The online version of this article includes the following figure supplement(s) for figure 2: -->
</div>

<div class="figcenter figpair">
<img src="/2026assets/elife-56603-fig2-figsupp1-v2.jpg" style="width:24%;float:center;">
<img src="/2026assets/elife-56603-fig2-figsupp2-v2.jpg" style="width:24%;float:center;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img src="/2026assets/elife-56603-fig2-figsupp3-v2.jpg" style="width:33%;float:center;">
</div>
<div class="figcaption">

左: 補図1，中央: 補図 2, 右: 補図 3<br/>
**補図 1**: 刺激のさまざまな特徴を復号化した結果の網羅的なセット (刺激開始時 に時間ロック)。<br/>
**補図 2**: 刺激の異なる特徴を復号化した結果の網羅的なセット (運動開始時 に時間ロック)。<br/>
**補図 3**: 被験者が受動的に記号を見る能動的条件では，提示されなかった記号の文字／数字コントラストを解読。<br/>
この条件では，被験者は受動的に記号を見ており，運動反応を起こす必要はなかった。
<!-- **補足 1**. 刺激のさまざまな特徴をデコードした結果の網羅的なセット（刺激のオンセットに時間同期している）。 -->
<!-- Figure supplement 1. Exhaustive set of results for decoding different features of the stimulus, time-locked to stimulus onset.-->
<!-- **補図 2**.  刺激の異なる特徴をデコーディングした結果の網羅的なセット（運動開始にタイムロック）。 -->
<!-- Figure supplement 2. Exhaustive set of results for decoding different features of the stimulus, time-locked to motor onset. -->
<!-- **補図 3**.  能動的条件（被験者は受動的にシンボルを見ており，運動反応を起こす必要はない）で提示されなかったシンボルについて，文字／数字コントラストを解読した。 -->
<!--Figure supplement 3. Decoding letter/digit contrast for symbols not presented in the active condition, where subjects viewed the symbols passively and did not have to make a motor response. -->
<!-- <div class="figcenter" style="block">
<img src="/2026assets/elife-56603-fig2-figsupp1-v2.jpg" style="width:19%;float:left;">
<img src="/2026assets/elife-56603-fig2-figsupp2-v2.jpg" style="width:19%;float:left;">
<img src="/2026assets/elife-56603-fig2-figsupp3-v2.jpg" style="width:29%;float:left;">-->
</div>

<div class="figcenter figpair">
<img src="/2026assets/elife-56603-fig2-figsupp4-v2.jpg" style="width:24%;float:center;">
<img src="/2026assets/elife-56603-fig2-figsupp5-v2.jpg" style="width:24%;float:center;">
<img src="/2026assets/elife-56603-fig2-figsupp6-v2.jpg" style="width:24%;float:center;">
</div>
<div class="figcaption">

左: 補図 4, 中央: 補図 5, 右: 補図 6<br/>
**補図 4**. 「刺激位置」の一変量有意マスク<br/>
**補図 5**. 「刺激同一性」の一変量有意マスク<br/>
**補図 6**. 「不確実性」の一変量有意マスク<br/>
<!-- **Figure supplement 4**. Univariate significance mask for ‘Stimulus Position’.
Localized sources that are contained in a significant (p< 0.05) cluster and the specified time-points are highlighted in black.<br/>
**Figure supplement 5**. Univariate significance mask for ‘Stimulus Identity’.<br/>
**Figure supplement 6**. Univariate significance mask for ‘Uncertainty’.<br/> -->
<!--<div class="figcenter">
<img src="/2026assets/elife-56603-fig2-figsupp1-v2.jpg" style="width:23%;float:left">
<img src="/2026assets/elife-56603-fig2-figsupp2-v2.jpg" style="width:23%;float:center">
<img src="/2026assets/elife-56603-fig2-figsupp3-v2.jpg" style="width:23%;float:right">
</div> -->
</div>

<div class="figcenter figpair">
<img src="/2026assets/elife-56603-fig2-figsupp7-v2.jpg" style="width:24%;float:center">
<img src="/2026assets/elife-56603-fig2-figsupp8-v2.jpg" style="width:24%;float:center">
<img src="/2026assets/elife-56603-fig2-figsupp9-v2.jpg" style="width:24%;float:center">
</div>
<div class="figcaption">

左: 補図 7, 中央: 補図 8, 右: 補図 9<br/>
**補図 7**. 「運動側」の一変量有意マスク。<br/>
**補図 8**.  4 つの有意な特徴における単一変量有意性。<br/>
**補図 9**.  5 つの有意な特徴における多変量検定の有意性。<br/>
<!-- Figure supplement 7. Univariate significance mask for ‘Motor Side’.<br/>
Figure supplement 8. Univariate significance across the four significant features.<br/>
Figure supplement 9. Significance of multivariate tests across the five significant features.<br/> -->
</div>

<div class="figcenter figpair">

<img src="/2026assets/elife-56603-fig2-figsupp10-v2.jpg" style="width:33%;float:center">
<img src="/2026assets/elife-56603-fig2-figsupp11-v2.jpg" style="width:33%;float:center">
</div>
<div class="figcaption">

**図 10**. 全単一変量検定の補正なしの対数変換 (10進数) p 値を 5 つの特徴ごとにプロット<!-- Figure supplement 10. Non-corrected log-transformed (base 10) p-values for the mass univariate tests, plotted for each of the five features.--><br/>
**図 11**.  5 つの特徴量の平均解読タイムコース<!-- Figure supplement 11. Average decoding timecourses for each of the five features. --><br/>
<!-- **図 2-アニメーション 1**.  注目する 5 つの特徴量の復号化精度の経時的バイオリンプロット-->
<!--Figure 2—animation 1. Violin plot of decoding accuracy for the five features of interest over time. -->
<!--**補図 10**.  大量の単変量検定の非補正対数変換 (10 進数) p 値を 5 つの特徴ごとにプロット<br/>
**補図 11**.  5つの特徴量の平均解読タイムコース。<br/>
**図 2- 動画 1**. 注目する 5 つの特徴量の復号化精度の経時的バイオリンプロット -->
</div>

### 2.2.3 時間的および空間的復号化<!-- ### Temporal and spatial decoding-->

単一試行の MEG 反応の低い SNR を克服するために，次に，低次視覚的特徴が脳活動にいつ，どこで表れるかを特定するために，多変量復号化分析を適用した。
各時間サンプルごとに，すべての MEG センサーから，関心のある 5 つの刺激特徴を予測する l2 正則化回帰の能力を推定した。
全体として，多変量分析は単変量検定よりもはるかに感度が高かった。
<!--To overcome the poor SNR of single-trial MEG responses, we next applied multivariate decoding analyses to identify when and where low-level visual features are represented in brain activity.
We estimated, at each time sample separately, the ability of an l2-regularized regression to predict, from all MEG sensors, the five stimulus features of interest.
Overall, the multivariate analyses were far more sensitive than the univariate tests. -->

刺激位置 (コンピュータ画面上の刺激の位置：左対右) は，41～1500 ミリ秒の間で解読可能であり，120 ミリ秒でピークに達した(AUC=0.94; SEM=0.007; 被験者全体を対象とした 2 次ノンパラメトリック時間クラスター検定による推定値 p<0.001，図2C)。
刺激位置が脳のどの部分で表現されているかを要約するために，「空間復号化器」を実装した。
すなわち，各推定された脳のソースについて，すべての時間サンプル (0～1500 ミリ秒) にわたって適合する l2 正則化ロジスティック回帰を個別に実施した。
空間復号化は初期視覚野でピークに達し，被験者全体を対象とした第 2 次のノンパラメトリック空間クラスター検定で推定されたように，さまざまな視覚および関連皮質全体で有意であった (図 2B)。
刺激の位置は，左半球 (平均 t 値=9.42, p=0.0005) と右半球 (平均 t 値=9.97, p=0.0005) の両方において，すべての信号の時間経過で符号化されていた。
これらの信号は初期視覚野 (平均 MNI [x=27.59,  y=-74.15,  z=-1.07]) でピークに達し，最初の 200 ミリ秒間は腹側および背側経路に沿って伝播した (図 2A，ビデオ 2)。
これは，視覚階層の網膜地図的構成 (Hagler&Sereno2006, Wandell+2007) を確認するものである。
<!-- Stimulus position (the location of the stimulus on the computer screen: left versus right) was decodable between 41 and 1500 ms and peaked at 120 ms (AUC=0.94; SEM=0.007; p<0.001 as estimated with second-level non-parametric temporal cluster test across subjects, Figure 2C).
To summarize where stimulus position was represented in the brain, we implemented ‘spatial decoders’: l2-regularized logistic regressions fit across all time samples (0–1500 ms) for each estimated brain source separately.
Spatial decoding peaked in early visual areas and was significant across a large variety of visual and associative cortices as estimated with a second-level non-parametric spatial cluster test across subjects (Figure 2B).
Stimulus position was encoded in the timecourse of all sources, in both the left hemisphere (mean t-value=9.42, p=0.0005) and the right (mean t-value=9.97, p=0.0005).
These signals peaked in the early visual cortex (mean MNI [x=27.59; y=-74.15; z=-1.07]), and propagated along the ventral and dorsal streams during the first 200 ms (Figure 2A, Video 2); confirming the retinotopic organization of the visual hierarchy (Hagler&Sereno2006, Wandell+2007). -->

二番目に，刺激の同一性に関連するより抽象的な表現を分離することを目指した。
刺激の同一性は，客観的な参照 (客観的に提示された刺激は何か) または主観的な参照 (すなわち，被験者が見たと報告した刺激は何か) のいずれかから分析することができる。
まず，主観的および客観的な表現が混同されるような，あいまいではない刺激の特徴の解読に焦点を当てた。
この目的のために，私たちは共通の連続体 (例えば 4-H 連続体上の 8 つの刺激は同一の形質に属し，ここでは同一のアイデンティティを持つとみなされる) に沿って刺激を群化し，形質全体にロジスティック回帰分類器を適合させた (すなわち E-6 対 4-H)。
対応する刺激の同一性は 120 ミリ秒から 845 ミリ秒の間に解読可能となり，225 ミリ秒でピークに達した (AUC=0.59; SEM=0.01; p<0.001)。
空間的解読により，すべてのソースからの解読可能性が明らかになった (平均 t 値=7.9, p<0.0001)。
これらの効果は刺激の位置によるものよりも前方でピークに達した (平均 MNI: x=27.75; y=-62.75; z=-1.55; p<0.001)。
<!-- Second, we aimed to isolate more abstract representations related to stimulus identity.
Stimulus identity can be analyzed either from an objective referential (what stimulus is objectively presented?) or from a subjective referential (i.e. what stimulus did subjects report having seen?).
We first focus on decoding features of the stimulus that are not ambiguous, such that subjective and objective representations are confounded.
To this aim, we grouped stimuli along common continua (e.g. The eight stimuli along the 4-H continuum belong to the same morph and are here considered to share a common identity) and fit logistic regression classifiers across morphs (i.e. E-6 versus 4-H).
The corresponding stimulus identity was decodable between 120 and 845 ms and peaked at 225 ms (AUC=0.59; SEM=0.01; p<0.001).
Spatial decoding revealed decodability from all sources (mean t-value=7.9, p<0.0001).
These effects peaked more anteriorly than those of stimulus position (mean MNI: x=27.75; y=-62.75; z=-1.55; p<0.001). -->

第三に，我々は主観的な知覚によるカテゴリー化の神経学的特徴を分離し，曖昧な画素の解読に焦点を当てることを目指した。
この目的のために，被験者が数字または文字のカテゴリを報告したかどうかに基づいて刺激を群分けした。
時間復号化器は，刺激提示後 150 ミリ秒から 940 ミリ秒の間に弱いが有意に知覚カテゴリを分類し，370 ミリ秒でピークに達した (AUC=0.55; SEM=0.01; p<0.001，図 2C)。
対応するソースもまた，刺激の同一性よりも前方の視覚野でピークに達した (x=30.89; y=-35.64; z=21.41; p<0.01)。
上述の通り，全単ー変量効果は多重比較の補正を適用しても有意差は認められなかった (例えば 210–320 ms; 平均 t 値=1.79, p=0.21)。
しかし，時間的特異性と統計的推定値の多重比較補正の必要性との間のトレードオフを緩和する空間復号化器は，知覚カテゴリが多数の脳領域から確実に復号化されたことを示した (平均 t 値=4.82, p<0.001, 594 の有意な頂点) (図 2B)。
<!-- Third, we aimed to isolate the neural signatures of subjective perceptual categorization and thus focus on decoding ambiguous pixels.
To this aim, we grouped stimuli based on whether the subject reported a digit or a letter category.
Temporal decoders weakly but significantly classified perceptual category from 150 to 940 ms after stimulus onset and peaked at 370 ms (AUC=0.55; SEM=0.01; p<0.001, Figure 2C).
The corresponding sources also peaked in the inferotemporal cortex but more anteriorly than stimulus identity (x=30.89; y=-35.64; z=21.41; p<0.01).
As reported above, the mass-univariate effects did not survive correction for multiple comparisons (e.g. 210–320 ms: mean t-value=1.79, p=0.21).
Nonetheless, spatial decoders, which mitigate the trade-off between temporal specificity and the necessity to correct statistical estimates for multiple comparisons, showed that perceptual category was reliably decoded from a large set of brain areas (mean t-value=4.82; p<0.001; 594 significant vertices) (Figure 2B). -->

<!-- <div class="figcenter">
<img src="https://blog.kikagaku.co.jp/wordpress/wp-content/uploads/2022/01/hist-to-roc.gif"><br/>
出典: https://www.kikagaku.co.jp/kikagaku-blog/roc-auc/
</div> -->

重要なのは，文字 (E/H) と数字 (4/6) を区別するために，すべてのアクティブな試行で分類器を訓練したところ，試行が受動的に提示された (ボタンを押す必要がない) 場合，異なる明確なトークン (A/C 対 9/8) に対して，このコントラストを有意に (最大 AUC=0.55; SEM=0.011; p<0.01; 200–550 ms) 復号化することができたことである。
これらの受動的試行に対する反応の時間経過は，350 ミリ秒までは統計的に区別できなかった。
その後，能動的試行は受動的試行への一般化よりもはるかに高い復号化精度につながった。
これは，復号化器が画素の配置とは無関係に，文字/数字表現を特に追跡していることを示唆している (受動的復号化の成績については，図 6 の補足資料 2 参照)。
<!-- Importantly, when training the classifier on all active trials to distinguish letters (E/H) and digits (4/6), we could significantly (max AUC=0.55; SEM=0.011; p<0.01; 200–550 ms) decode this contrast for different unambiguous tokens (A/C versus 9/8) when trials were presented passively (no button press required).
The time-course of responses to these passive trials was statistically indistinguishable until 350 ms.
Thereafter, active trials lead to significantly higher decoding accuracy than the generalization to passive trials.
This suggests that the decoders specifically track the letter/digit representation, independently of pixel arrangements (see Figure 6—figure supplement 2 for passive decoding performance). -->

第 4 に，試行の不確実性 (すなわち，提示された刺激と最も近い明確な文字との間の客観的な距離) は，270 ミリ秒から 1485 ミリ秒の間で解読され，590 ミリ秒でピークに達した (センサ全体にわたる L2 正則化リッジ回帰適合，R=0.12, SEM=0.024, p<0.01)。
不確実性の信号は，刺激カテゴリの信号よりも前方に局在していた (x=12.58; y=-91.44; z=-1.23; p<0.01)。
空間的復号化では，側頭部，頭頂部，前頭前野に有意なクラスタが認められた (平均 t 値=2.91, p=0.002)(図 2B) 一方で，刺激の不確実性のピーク位置は被験者間で大きく異なり，背側頭頂皮質，側頭頭頂接合部，前帯状皮質を含んでいた (図 2E)。
<!-- Fourth, trial uncertainty (i.e. the objective distance between the presented stimulus and the closest unambiguous character) could be decoded between 270 and 1485 ms and peaked at 590 ms (l2-regularized Ridge regression fit across sensors, R=0.12; SEM=0.024; p<0.01).
Uncertainty signals were localized more anteriorly than those of stimulus category (x=12.58; y=-91.44; z=-1.23; p<0.01).
While spatial decoding led to significant clusters in the temporal, parietal and prefrontal areas (mean t-value = 2.91, p=0.002) (Figure 2B), the peak location of stimulus uncertainty was highly variable across subjects and included the dorso-parietal cortex, the temporo-parietal junction and the anterior cingulate cortex (Figure 2E). -->

最後に，被験者のボタン押し (左の人差し指と右の人差し指) の時間的復号化器は，刺激開始後 458 ミリ秒から有意となり，604 ミリ秒でピークに達した (AUC=0.85; SEM=0.011; p<0.001)。
単変量変量解析では，590～840 ミリ秒の間に感覚運動野の周辺で運動信号の有意なクラスタが検出された(平均 t 値=4.98, p<0.001, 図 2A)。
空間復号化でもこの結果が裏付けられた (平均 t 値=4.1, p<0.0001)。
レスポンスに同期した解析では，質的には類似しているがより強い結果が明らかになった。
例えば，時間的復号化器は反応の 350 ミリ秒前から反応後 500 ミリ秒まで有意であり，反応時間におけるAUC は 0.94 に達した (p<0.001)。
反応に同期した復号化の成績は，図 2 補図 2 に示されている。
<!-- Finally, temporal decoders of subjects’ button press (left versus right index fingers) were significant from 458 ms after stimulus onset and peaked at 604 ms (AUC=0.85; SEM=0.011; p<0.001).
A significant cluster of motor signals could be detected around sensorimotor cortices between 590 and 840 ms in the univariate analysis (mean t-value=4.98, p<0.001, Figure 2A).
Spatial decoding corroborated this result (mean t-value 4.1, p<0.0001).
Response-locked analyses revealed qualitatively similar but stronger results.
For example, temporal decoders were significant from 350 ms prior to the response and up to 500 ms after the response reaching an AUC of 0.94 at response time (p<0.001).
Response-locked decoding performance is shown in Figure 2—figure supplement 2. -->

全体として，表象が最大限に復号化可能となった時間は，後方-前方軸に沿ったピーク位置と相関していた(図 2D-E) (r=0.57, p<0.001)。
刺激の特徴の特定の階層的組織は，いくつかのケースでは驚くべきものであった。
例えば，文字/数字のコントラストは，驚くほど遅い時期 (約 400 ミリ秒) にピークに達した。
さらに，「不確実性」は最も遅くにオンライン化される特徴のひとつであり，その後の試行に対する反応にまで及んだ。
これらの結果は，知覚処理が空間，時間，機能にわたって階層的に組織化されているという古典的な考え方を強化するものである。
しかし，重要なのは，この表象の連鎖が 600 ミリ秒以上続き，主にフィードフォワード反応が腹側および背側経路に点火するまでの時間を上回っていることである (図 1G および動画 1)。
<!-- Overall, the time at which representations became maximally decodable correlated with their peak location along the postero-anterior axis (Figure 2D–E) (r=0.57, p<0.001).
The specific hierarchical organization of the stimulus features was in some cases surprising.
For example, the letter/digit contrast peaked remarkably late (~400 ms).
Furthermore, Uncertainty was one of the latest features to come online, and extended into responses to the subsequent trial.
These results thus strengthen the classic notion that perceptual processes are hierarchically organized across space, time and function.
Importantly, however, this cascade of representations spreads over more than 600 ms and largely exceeds the time it takes the feedforward response to ignite the ventral and dorsal pathways (Figure 1G and Video 1). -->

## 2.3 再帰層の階層が神経表現の時空間力学を説明する<!--## A hierarchy of recurrent layers explains the spatio-temporal dynamics of neural representations-->

上記の研究結果は，脳が長時間にわたって段階的に表現の階層構造を生成し，最終的に知覚報告を説明することを示している。
<!--The above results show that the brain sequentially generates, over an extended time period, a hierarchy of representations that ultimately account for perceptual reports. -->

この表現の連鎖が脳の活動からどのように生じるかを理解するために，我々は上記の結果と互換性があり，なおかつ各表現の異なる空間的・時間的力学を予測する 4 つの神経構造を形式化する (図 3)。
これらのモデルでは，空間復号化器の組織化を説明するために，各「層」が新たな階層的特徴を生成すると仮定する (図 2E)。
さらに，時間復号化器の得点が重複する理由を説明するため (図 2C)，すべての表現を同時に符号化できるアーキテクチャのみを考察する。
最後に，より微妙な変種は信号対雑音比の考察によって簡単に説明できるため，離散的な活性化(すなわち，表現は符号化されているか，されていないか) のみをモデル化する。
<!-- To understand how this cascade of representations emanates from brain activity, we formalize four neural architectures compatible with the above results, and which nonetheless predict distinct spatio-temporal dynamics of each representation (Figure 3).
In these models, we assume that each ‘layer’ generates new hierarchical features, in order to account for the organization of spatial decoders (Figure 2E).
Furthermore, we only discuss architectures which can code for all representations simultaneously, in order to account for the overlapping temporal decoding scores (Figure 2C).
Finally, we only model discrete activations (i.e. a representation is either encoded or not) as any more subtle variation can be trivially accounted for by signal-to-noise ratio considerations. -->

各モデルは (1)「ソース」の復号化時間経過 (すなわち各層内で復号可能なもの) と，(2)「時間的汎化(TG: temporal generalization)」地図を予測する。
TG は神経表現の動態を特徴づけるために用いられ，ある時間サンプルで訓練された時間復号化器が他の時間サンプルにどの程度汎化するかを評価することからなる (King&Dehaene2014b; 図3D)。
<!-- Each model predicts (1) ‘source’ decoding time courses (i.e. what is decodable within each layer) and (2) ‘temporal generalization’ (TG) maps.
TG is used to characterize the dynamics of neural representations and consists in assessing the extent to which a temporal decoder trained at a given time sample generalizes to other time samples (King&Dehaene2014b; Figure 3D). -->

我々の空間的および時間的デコーディングの結果は，フィードフォワード型アーキテクチャによって説明できる。
このアーキテクチャは，(i) 各層で新しい表現を生成し，(ii) 低次表現を層全体に伝播する (図 3 モデル1：「ブロードキャスト」)。
このアーキテクチャでは，表現が脳の領域内に維持されることはないと予測される。
しかし，この維持の欠如は，我々のデータの追加分析では裏付けられていない。
第一に，視覚野では，刺激の位置は 80 ミリ秒から 320 ミリ秒の間 (平均 t値=5.18, p<0.001) で復号化可能であり，刺激提示時間よりも長かった。
第二に，ほとんどの時間復号化器は，数百ミリ秒にわたって有意に一般化された (図 4A-B)。
例えば，t=100 ミリ秒から刺激の位置を予測するように訓練された時間復号化器は，被験者全体にわたる時空間クラスター検定で評価したところ，500 ミリ秒まで正確に一般化することができた (図 4A)。
同様に，知覚カテゴリとボタン押下の時間的復号化器は，それぞれ平均で 287 ミリ秒 (SEM=12.47, p<0.001) と 689 ミリ秒 (SEM=30.94, p<0.001) まで一般化された。
解読された表現の基礎となる神経活動は，数百ミリ秒にわたって部分的に安定していることを考えると，再帰接続は，我々のデータ (図 4 モデル 2-4) を説明するために必要であると思われる。
<!-- Our spatial and temporal decoding results can be accounted for by a feedforward architecture that both (i) generates new representations at each layer and (ii) propagates low-level representations across layers (Figure 3 Model 1: ‘broadcast’).
This architecture predicts that representations would not be maintained within brain areas.
However, this lack of maintenance is not supported by additional analyses of our data.
First, the position of the stimulus was decodable in the early visual cortex between 80 and 320 ms (mean t-value=5.18, p<0.001) and thus longer than the stimulus presentation.
Second, most temporal decoders significantly generalized over several hundreds of milliseconds (Figure 4A–B).
For example, the temporal decoder trained to predict stimulus position from t=100 ms could accurately generalize until ~500 ms as assessed with spatio-temporal cluster tests across subjects (Figure 4A).
Similarly, temporal decoders of perceptual category and button-press generalized, on average, for 287 ms (SEM=12.47; p<0.001) and 689 ms (SEM=30.94; p<0.001), respectively.
Given that the neural activity underlying the decoded representations is partially stable over several hundreds of milliseconds, recurrent connections seem necessary to account our data (Figure 4 Model 2–4). -->

その結果，我々はリカレント層の単純な階層を考え，そこではリカレントは活性化された素子を維持するだけとした (図 3 のモデル2: 「維持」)。
このアーキテクチャは厳密に正方形の TG 行列を予測し (つまり，時間復号化器は性能の点で互いに等価である)，したがって経験的に観察された大部分対角の TG 行列とは相反する (図 4A)。
具体的には，有意な時間復号化 (各時間サンプルで新しい復号化器のフィッティング) の持続時間は，単一の復号化器の後続の時間サンプルへの汎化よりも有意に長かった (例えば，知覚カテゴリでは 1239 対 287 ミリ秒 (t=-61.39; p<0.001)，ボタン押しでは 1215 対 689 ミリ秒 (t=-16.26; p<0.001)，図 4B)。
これらの結果は，復号化された表現が動的に変化する活動に依存していることを示唆している：つまり，各特徴は異なる時間サンプルで部分的に異なる脳活動パターンによって線形に符号化される。
<!-- Consequently, we then considered a simple hierarchy of recurrent layers, where recurrence only maintains activated units (Figure 3 Model 2: ‘maintain’).
This architecture predicts strictly square TG matrices (i.e. temporal decoders would be equivalent to one another in terms of their performance) and is thus at odds with the largely diagonal TG matrices observed empirically (Figure 4A).
Specifically, the duration of significant temporal decoding (fitting a new decoder at each time sample) was significantly longer than the generalization of a single decoder to subsequent time samples (e.g. 1239 versus 287 ms for perceptual category (t=􀀀61.39; p<0.001) and 1215 versus 689 ms for button-press (t=􀀀16.26; p<0.001), Figure 4B).
These results thus suggest that the decoded representations depend on dynamically changing activity: that is each feature is linearly coded by partially distinct brain activity patterns at different time samples. -->

MEG だけでは，このような動的な維持が，脳領域内の神経活動の変化によるものなのか，脳領域全体の神経活動の変化によるものなのかを判断することは難しい。
実際，モデル 1 とモデル 3 は対角線上の TG を同じように予測できる (図 3)。
しかし，これら 2 つのモデル，およびその組み合わせ (モデル 4) は，情報がどこで解読可能であるべきかという点で乖離している。
具体的には，刺激位置と知覚カテゴリーの両方が，モデル 4 と同様に，部分的に重複する多種多様な脳領域にわたって復号化可能であることが，ソース解析によって明らかになった (図 2B，ビデオ  2)。
それにもかかわらず，我々の MEG 研究では，脳領域内のダイナミクスも対角 TG に寄与しているかどうかを評価するには限界があり，モデル 3 とモデル 4 の混合を示唆することになる。
<!-- It is difficult to determine, with MEG alone, whether such dynamic maintenance results from a change of neural activity within or across brain areas.
Indeed, Model 1 and Model 3 can equally predict diagonal TG (Figure 3).
However, these two models, and their combination (Model 4) diverge in terms of where information should be decodable.
Specifically, source analyses revealed that both stimulus position and perceptual category can be decoded across a wide variety of partially-overlapping brain areas (Figure 2B, Video 2), similarly to Model 4.
Nonetheless, our MEG study remains limited in assessing whether within brain regions dynamics also contribute to the diagonal TG, which would suggest a mixture between models 3 and 4. -->

このように，ソース分析と TG 分析から，抽象的な表象がゆっくりと順次生成されるのは，大脳皮質全体にわたって表象を生成し，維持し，放送するリカレント層の階層に依存していることが示唆される。
<!-- Together, source and TG analyses thus suggest that the slow and sequential generation of increasingly abstract representations depends on a hierarchy of recurrent layers that generate, main-tain and broadcast representations across the cortex. -->

<div class="figcenter">
<img src="/2026assets/elife-56603-fig3-v2.jpg" width="77%">
</div>
<div class="figcaption" style="width:88%">

**図 3. 様々なニューラル・アーキテクチャーの信号源と時間的汎化予測**<br/>
**(A)** 図 2 の空間復号化器と時間復号化器に適合する，複雑さを増した 4 つの神経アーキテクチャ。
各モデル (行) について，5 つの層 (L1, L2, …, L5) が新しい表現を生成する。
各モデルは, (i) 低レベルの表象を階層を越えて伝播する能力，(ii) 各層との情報を安定的または動的に保持する能力において異なる。<br/>
**(B)** 5つの異なる時間サンプルでプロットした各層内の活性化。
ドットスロットは同じ層内の異なる神経集合体を示す。
色はどの特徴が直線的に表現されているかを示す。
分かりやすくするため，異なる時間サンプル間では有効な結合のみをプロットしている。<br/>
**(C)** 各層で表現される情報の時間的な要約。<br/>
**(D)** 各モデルの処理ダイナミクスに基づく，時間的汎化分析の期待される結果。
<!-- Figure 3. Source and temporal generalization predictions for various neural architectures.
(A) Four increasingly complex neural architectures compatible with the spatial and temporal decoders of Figure 2.
For each model (rows), the five layers (L1, L2 . . . L5) generates new representations.
The models differ in their ability to (i) propagate low-level representations across the hierarchy, (ii) maintain information with each layer in a stable or dynamic way.
(B) Activations within each layer plotted at five distinct time samples. Dot slots indicate different neural assemblies within the same layer.
Colors indicate which feature is linearly represented.
For clarity purposes, only effective connections are plotted between different time samples.
(C) Summary of the information represented within each layer across time.
(D) Expected result for of the temporal generalization analyses, based on the processing dynamics of each model. -->
</div>

<div class="figcenter">
<img src="/2026assets/elife-56603-fig4-v2.jpg" width="66%">
</div>
<div class="figcaption" style="width:77%">

**図 4. 時間的汎化の結果**<br/>
**(A)** 本研究で直交的に変化させた 5 つの特徴量それぞれの時間的汎化。
色は復号化得点を示す (白＝偶然)。
等高線は被験者間で有意な復号化クラスタを示す。<br/>
**(B)** それぞれ 100, 200, 300, 400, 500 ミリ秒で訓練した時間復号化の累積時間汎化得点。
これらの復号化得点は，わかりやすくするために平均復号化ピークで正規化されている。<br/>
**(C)** A と同じデータを重ね合わせた。
わかりやすくするため，等高線は復号化性能の 25 パーセンタイルを強調している。
<!-- Figure 4. Temporal generalization results.
(A) Temporal generalization for each of the five features orthogonally varying in our study.
Color indicate decoding score (white = chance).
Contours indicate significant decoding clusters across subjects.
(B) Cumulative temporal generalization scores for the temporal decoders trained at 100, 200, 300, 400 and 500 ms, respectively.
These decoding scores are normalized by mean decoding peak for clarity purposes.
(C) Same data as A but overlaid.
For clarity purposes, contours highlight the 25th percentile of decoding performance. -->
</div>

## 2.4 階層的再帰は遅延の蓄積を引き起こす<!-- ## Hierarchical recurrence induces an accumulation of delays-->

リカレント過程の階層構造は，単一試行のダイナミクスのばらつきを説明できるだろうか？
この問題に対処するため，我々はリカレント過程が各中間表現に収束するまでにかかる時間は様々であるという仮説を立てた。
この考え方では，(i) 各特徴は異なる瞬間に脳領域を横切って伝播すると予測され，(ii) 解読可能な表象の連続的な上昇は，したがって反応時間と漸進的に相関すると予測される (図 5A-E)。
<!--Can a hierarchy of recurrent processes account for the variation in single-trial dynamics?
To address this issue, we hypothesized that recurrent processes would take variable amounts of time to converge to each intermediary representation.
In this view, (i) each feature is predicted to propagate across brain areas at distinct moments, and (ii) the successive rise of decodable representations is thus predicted to incrementally correlate with reaction times (Figure 5A–E). -->

<div class="figcenter">
<img src="/2026assets/elife-56603-fig5-v2.jpg" style="width:59%;float:center;"><br/>

<img src="/2026assets/elife-56603-fig5-figsupp1-v2.jpg" style="width:39%;float:center;">
</div>
<div class="figcaption">

**図 5. TG ピークと反応時間の相関**<br/>
**(A,B)** ある処理段階における再帰的処理は，適切な表象を生成するのに可変の時間を要すると仮説される。<br/>
**(C)** この仮説によれば，対応する表象とそれに続く表象の立ち上がりは反応時間と相関する。<br/>
**(D 左)** 処理の知覚段階によってのみ遅延が引き起こされる場合の予測。<br/>
**(D 中)** 遅延が運動処理の処理段階によってのみ誘発される場合の予測。<br/>
**(D 右)** すべての処理段階によって遅延が誘発される場合の予測。<br/>
**(E)** TG 得点を訓練時間に合わせ，反応時間の分位が最も速い試行と最も遅い試行に分け，反応時間のビンで平均したもの。<br/>
濃い線と薄い線は，それぞれ反応時間が最も速い試行と最も遅い試行の平均復号化性能を示す。<br/>
**(F)** 各被験者(点)の平均ピーク解読時間 (y 軸) を反応時間 (x 軸) の関数として，濃い (最も速い) から薄い (最も遅い) まで色分けした。
ベータ係数は平均遅延推定値を示す。<br/>
**(G)** 各特徴の処理遅延と反応時間の平均勾配。
エラーバーは SEM を示す。
本論文のオンライン版には，図 5 の補足図が含まれている：
<!-- Figure 5. Correlation between TG peaks and reaction times.
(A, B) Recurrent processing at a given processing stage is hypothesized to take a variable amount of time to generate adequate representations.
(C) According to this hypothesis, the rise of the corresponding and subsequent representations would correlate with reaction times.
(D, left) Predictions when delays are only induced by the perceptual stage of processing.
(D, middle) Predictions when delays are only induced by the motor processing processing stage.
(D, right) Predictions when delays are induced by all processing stages.
(E) TG scores aligned to training time, split into trials within the fastest and slowest reaction-time quantile and averaged across reaction times bins.
Dark and light lines indicate the average decoding performance for trials with fastest and slowest reaction times respectively.
(F) Each subject (dot) mean peak decoding time (y-axis) as a function of reaction time (x-axis) color-coded from dark (fastest) to light (slowest).
The beta coefficients indicate the average delay estimate.
(G) The average slope between processing delay and reaction time for each feature.
Error-bars indicate the SEM.
The online version of this article includes the following figure supplement(s) for figure 5: -->
Figure supplement 1. Schematic of the processing delay analysis pipeline.
</div>

<!-- <div class="figcenter">
<img src="/2026assets/elife-56603-fig2-figsupp5-v2.jpg" width="19%">
</div>
<div class="figcaption">
Figure supplement 1. Schematic of the processing delay analysis pipeline.
</div> -->

この仮説を検証するために，各時間復号化器のピークが反応時間によってどのように変化するかを推定した。
わかりやすくするために，反応時間を 4 つの分位に分け，訓練時間に対する時間復号化器の時間経過を平均した。
この方法により，対角線軸で表される平均処理速度に対して，神経過程がどの程度「速く」または「遅く」なっているかを評価することができた (図 5 -補足図 1 がこの方法を要約している)。
これらの分析から，(i) 知覚カテゴリ(r=0.35, p=0.006),  (ii) 刺激の不確実性 (r=0.37, p=0.004), (iii) ボタン押下 (r=0.66, p<0.001) の潜時は，反応時間と次第に相関することが示された (図 5 F-G)。
<!-- To test this hypothesis, we estimated how the peak of each temporal decoder varied with reaction times.
For clarity purposes, we split reaction times into four quantiles, and averaged the time courses of temporal decoders relative to their training time.
This method allowed us to assess the extent to which neural processes are ‘sped up’ or ‘slowed down’ relative to the average processing speed, as represented by the diagonal axis (Figure 5—figure supplement 1 summarizes this method).
These analyses showed that the latencies of (i) perceptual category (r=0.35; p=0.006), (ii) stimulus uncertainty (r=0.37; p=0.004) and (iii) button press (r=0.66; p<0.001) increasingly corre-
lated with reaction times (Figure 5F–G). -->

全体として，これらの結果は，階層的リカレント過程によって生成される一連の決定を MEG で追跡できることを示している。
この神経構造は，被験者の反応時間が変化し，比較的遅いことを部分的に説明している。
<!-- Overall, these results show that we can track with MEG, a series of decisions generated by hierarchical recurrent processes.
This neural architecture partially accounts for subjects’ variable and relatively slow reaction times. -->

## 2.5 階層的再帰は一連の全か無かの決定を実行する<!-- ## Hierarchical recurrence implements a series of all-or-none decisions-->

逐次的な判断に基づくアーキテクチャでは，連続する処理段階において，全か無かの分類のようなあいまいな情報が失われることが予測される (図 6A)。
この予測を検証するために，「知覚カテゴリ」の復号化と「運動動作」の復号化が，それぞれ (i) カテゴリ証拠と (ii) 運動証拠 (すなわち，刺激が (i) 客観的に文字や数字のように見え，(ii) その pixel から左右のボタンを押すはずであった程度) に対して，どの程度線形的またはカテゴリ的に変化するかを定量化した。
実験デザインの制限により，刺激証拠の効果を評価できるのは，これら 2 つのレベルの表出だけであることに注意されたい：刺激証拠は，決定と運動反応の関数としてのみ変化するが，刺激位置と刺激同一性とは直交する。
<!--An architecture based on successive decisions predicts a loss of ambiguous information akin to all-or-none categorization across successive processing stages (Figure 6A).
To test this prediction, we quantified the extent to which the decoding of ‘percept category’ and of ‘motor action’ varied linearly or categorically with (i) categorical evidence and (ii) motor evidence respectively (i.e. the extent to which the stimulus (i) objectively looks like a letter or a digit and (ii) should have led to a left or right button press given its pixels).
Note that due to the limitations of our experimental design, we can only assess the effect of stimulus evidence at these two level of representations: stimulus evidence only varied as a function of decision and motor response but was orthogonal to stimulus evidence only varied as a function of decision and motor response but was orthogonal to stimulus position and stimulus identity. -->

<div class="figcenter">
<img src="/2026assets/elife-56603-fig6-v2.jpg" width="66%">
</div>
<div class="figcaption" style="width:77%">

**図 6. 運動と知覚決定**<br/>
**(A)** いつ反応がカテゴリー化されるかの仮説空間：感覚，知覚，運動の処理中。<br/>
**(B 上)** 知覚的決定の復号化の時間経過。<br/>
**(B 下)** 分類器の予測は感覚的証拠の異なるレベルに分割される。<br/>
**(C)** 異なる時間窓で確率を平均化すると，情報がどのように表現されるかが線形範疇的に変化することがわかる。<br/>
**(D 上)** 運動決定の復号化の時間経過。<br/>
**(D 下)** 分類器の予測を不確実性のレベルごとに分割する。<br/>
**(E)** 分類器予測の異なる窓。処理全体を通してのカテゴリー的反応を示している。
本論文のオンライン版には，図 6 の補足図が含まれている：
<!-- Figure 6. Motor and perceptual decisions.
(A) Hypothesis space for when responses become categorical: during sensory, perceptual or motor processing.
(B, top) Time course of decoding the perceptual decision.
(B, bottom) Classifier predictions split into different levels of sensory evidence.
(C) Averaging probabilities in different time-windows shows the linear-categorical shift in how information is represented.
(D, top) Time course of decoding the motor decision.
(D, bottom) Splitting classifier predictions into different levels of uncertainty.
(E) Different windows of classifier predictions, showing the categorical responses throughout processing.
The online version of this article includes the following figure supplement(s) for figure 6: -->
</div>

<div class="figcenter">
<img src="/2026assets/elife-56603-fig6-figsupp1-v2.jpg" style="width:44%;float:center;">
<img src="/2026assets/elife-56603-fig6-figsupp2-v2.jpg" style="width:44%;float:center;">
</div>
<div class="figcaption" style="width:81%">

**補足図 6-1.** 曖昧さのない終点と，異なるステップ距離で離れた刺激との区別を解読する。<!-- Figure supplement 1. Decoding the distinction between the unambiguous end-points and stimuli at different step distances away. --><br/>
**補足図 6-2.** ボタンを押す必要のある能動的な試行 (青線) と，何も反応する必要のない受動的に提示された非曖昧試行 (赤線) における，文字／数字コントラストの復号化性能。<!-- Figure supplement 2. Decoding performance for the letter/digit contrast in active trials requiring a button press (blue line), and passively presented non-ambiguous trials requiring no response (red line). -->
</div>

知覚カテゴリの確率的復号化予測は，210～530 ms の感覚証拠と線形相関を示した (r=0.38±0.03，時間的クラスタ p<0.001)。
200～400 ms の空間復号化器は，VWFA 周辺に集まった (平均 t 値=4.6, p=0.02, 224 頂点)。
これらの結果は，この領域がまず刺激を客観的に (すなわち完全な曖昧性で) 表現することを示唆している。
<!-- The probabilistic decoding predictions of percept category correlated linearly with sensory evidence between 210 and 530 ms (r=0.38 ±0.03, temporal-cluster p<0.001).
The spatial decoders fit from 200 to 400 ms clustered around the VWFA (mean t-value=4.6; p=0.02; 224 vertices).
These results suggest that this region first represents the stimulus objectively (i.e. in its full ambiguity). -->

400 ms から 810 ms の間，「知覚カテゴリ」復号化器の予測は，線形傾向 (r=0.7±0.03, p<0.001) よりもシグモイド (r=0.77±0.03, p<0.001) の方がよく説明された。
このことは，後の反応は，直線的に変化する入力よりもむしろカテゴリ知覚に追従することを示唆している。
500-700 ミリ秒の時間窓に限定した空間復号化分析では，より分布が見られた (平均 t 値=4.4, p=0.022,  110 頂点)。
最後に，曖昧な刺激 (連続体上のステップ 5 と 6) は，曖昧でない刺激 (ステップ 1 と 8) よりも 205 ミリ秒遅れて最大復号可能性に達した (p<0.001) (図 6B)。
傾向 (線形またはシグモイド) と窓潜時の交互作用は被験者間で有意であった (r=0.07, SEM=0.01, p=0.002)。
<!-- Between 400 and 810 ms, the predictions of ‘perceptual category’ decoders were better accounted for by sigmoidal (r=0.77 ±0.03, p<0.001) than by linear trends (r=0.7 ±0.03, p<0.001).
This suggests that later responses track the categorical perception rather than the linearly varying input.
Spatial decoding analyses restricted to the 500–700 ms time window was more distributed (mean t-value=4.4; p=0.022; 110 vertices).
Finally, ambiguous stimuli (steps 5 and 6 on the continuum) reached maximum decodability 205 ms later than unambiguous stimuli (steps 1 and 8) (p<0.001) (Figure 6B).
The interaction between trend (linear or sigmoidal) and window latency was significant across subjects (r=0.07; SEM = 0.01; p=0.002). -->

このような文字／数字表象の漸進的な分類は，運動信号の全か無かのパターンと対照的である。
具体的には，ボタンを押す復号化器の確率的予測は，440 ミリ秒から 1290 ミリ秒の間，反応の証拠によってカテゴリ的に変化した (シグモイド＞線形クラスタ，平均 t 値=3.17, p<0.001)。
また，410 ms から 580 ms にかけては，より一過性の線形傾向が見られた (平均 t 値=3.69, p<0.001)。
このことは，知覚的カテゴリとは異なり，運動信号はカテゴリ入力に由来するところが大きいことを示唆している。
<!-- This progressive categorization of the letter/digit representations contrasts with the all-or-none pattern of motor signals.
Specifically, the probabilistic predictions of button-press decoders varied categorically with response evidence from 440 to 1290 ms (sigmoid > linear cluster, mean t-value=3.17; p<0.001).
There was also a more transient linear trend from 410 to 580 ms (mean t-value=3.69, p<0.001).
This suggests that, unlike perceptual category, motor signals largely derive from categorical inputs. -->

このように，遅延分析 (図 5) とカテゴリ化分析 (図 6) を合わせると，知覚表象は徐々にカテゴリ化され，その後に全か無かの運動表象が続くことがわかる。
<!-- Together, delay (Figure 5) and categorization (Figure 6) analyses thus show that perceptual representations slowly become categorical and are subsequently followed by all-or-none motor representations. -->




# 系列予測モデル


## 自己相関 (AR) 和分 (I) 移動平均 MA モデル

ARIMA モデルとは自己相関 AR, 移動平均 MA, およびその和分 I をあわせた系列予測モデルである。

教科書には $p, d, q$ としてそれぞれ AR, I, MA の次数を決める。
$(p,d,q) = (1,0,0)$ であれば，1 次の自己相関となる。すなわち次式である：
$$
AR(1): y_{t} = \alpha y_{t-1} + c + \epsilon
$$
ここで時刻 $t$ の値 $y_{t}$ を予測する際に，直前の時刻 $t-1$ の値 $y_{t-1}$ の値から予測することになる。
$c$ は切片，$\alpha$ は回帰係数，$\epsilon$ は誤差である。

AR(2) すなわち 2 次の自己相関モデルであれば次式となる。
$$
AR(2): y_{t} = \alpha_{1}y_{t-1} + \alpha_{2}y_{t-2} + c + \epsilon
$$

ただし以下のような制約が存在する。
* AR(1)モデル: $−1<\phi_1<1$<br/>
* AR(2)モデル: $−1<\phi_2<1,\phi_1+\phi_2<1,\phi_2−\phi_1<1$

AR(m) m > 2 の場合制約は複雑になる。

$m$ 次の自己相関モデル AR(m) であれば，次式となる：
$$
y_{t} = \sum_{i=1}^{m}\alpha_{i}y_{i} + c + \epsilon 
$$

ARIMA モデル，$d$ 階差分系列, $y_t-y_{t-d}$ を ARMA モデルで表現するのが ARIMA モデルである。
$$
ARIMA(p,d,q):y_{t} - y_{t-d} = c + \sum_{i=1}^{p}\phi_{i}y_{t-i} + \sum_{i=1}^{q}\theta_{i}\epsil
on_{t-1}
$$


## 移動平均モデル

$$
y_t = c + \epsilon_t + \theta_1\epsilon_1+\cdots+\theta_{t-q}\epsilon_{t-q} = c + \epsilon_t + \sum_{i=1}^{q}\theta_{i}\epsilon_{t-i},
$$
ここで $\epsilon_{t}$ は白色雑音である。上式を q 次の移動平均モデル MA(q) と呼ぶ。

MA(1) であれば次式となる：
$$
MA(1):y_t = c + \epsilon + \theta_1\epsilon_{t-1}.
$$

## ARIMA

差分化に自己回帰モデルや移動平均モデルを組み合わると、ARIMA モデルとなる。
ARIMA は AutoRegressive Integrated Moving Average の略語である。(integration は差分化の逆の意味) 完全なモデルは以下のように書ける：

$$
y^{\prime}_{t}=c+\phi_1 y^{\prime}_{t-1} +\cdots+\phi_{p}y^{\prime}_{t-p} + \theta_{1}\epsilon_{t-1}+\cdots+\theta_{q}\epsilon_{t-q}+\epsilon_{t},
$$

ただし、$y_{t}^{\prime}$ は差分系列(1 回を超えて差分化されている場合もある)。右辺の「予測変数」には、$y_{t}$ のラグと誤差のラグの両方があある。これを ARIMA(p,d,q) モデルと呼ぶ。
ここで、

* p= 自己回帰の次数
* d= 1 つ目差分化の次数
* q= 移動平均の次数


##  フーリエ変換

以下の蛇足は覚える必要はないが，覚えておくべき重要な概念は，**関数の直交** である。

前期には，相関係数，一般にピアソンの積率相関係数と呼ばれる量は，２ 変数の共分散を，両変数の標準偏
差で除すことで得られる量であった。

$$
\text{相関係数} r_{xy} = \frac{\text{x と y との共分散}}{\text{x の標準偏差}\times\text{y の標準偏差}} = 
\frac{\sum_{i}\of{x_{i}-\bar{x}}\of{y_{i}-\bar{y}}}{\sqrt{\sum_{i}\of{x_{i}-\bar{x}}^{2}} \sqrt{\sum_{i}\of{y_{i}-\bar{y}}^{2}}}
= \frac{\mb{x}^{\top}\mb{y}}{\left|\mb{x}\right|\,\left|\mb{y}\right|}
$$

相関係数が 0 であるとは，共分散が 0 であることであり，このことは ２ 本の高次元ベクトルが直交することであった。

これを拡張して関数の直交を考える。
フーリへ変換とは，直行関数系での座標を考えることとなる。


## カルマンフィルタモデル (感覚運動統合の内部モデル, Wolpert+1995)

測定信号 $x(t)$ から推定しなければならない未知信号を $s(t+a)$ とする。
a は調整可能なパラメータである。
* a>0 は予測，
* a=0 はフィルタ，
* a<0 はスムージングと呼ばれる

<div class="figcenter">
<img src="/2024assets/1995WolpertGhahramaniJordan_fig2m.svg">
<img src="/2024assets/1995WolpertGhahramaniJordan_fig2a.svg">
<div class="figcaption">

**カルマンフィルタモデルの概要**<br/>
A: カルマンフィルタのモデルを模式的に示しており，2 つの処理過程で構成される。
1 つ目の処理 (上) は 運動指令と現在の状態推定値を用いて，順モデルによる状態推定値を実現し，腕のダイナミクスをシミュレートする。<br/>
2 つ目の処理 (下) は 期待される感覚フィードバックと実際の感覚フィードバックの差を利用して，順モデルの状態推定値を修正する。この 2 つの処理の相対的な重み付けは，カルマンゲインを介して行われる。<br/>
(B～E) センサー運動統合過程のカルマンフィルタモデルによる偏りと分散の伝播を，実データに即してシミュレートしたもの
</div></div>

カルマンフィルタは，ベイズ推論による推定値の逐次更新とみなしうる。


## カルマンフィルタ Kalman filter

<div class="figcenter">
<img src="/2025assets/residual_chart_with_h_jp.png" width="77%;">
<!-- <img src="/2025assets/04-One-Dimensional-Kalman-Filters_11_jp.png" width="77%;"> -->
</div>

状態方程式: $x_t = G_t x_{t-1} + w_t$,

観測方程式: $y_t = F_t x_{t} + v_t$,

ここで $w$ と $v$ はノイズであり以下の正規分布に従うものとする: $w_t\sim\mathcal{N}(0,W_t), v_t\sim\mathcal{N}(0,V_t)$ 

手順
1. 現在の状態 $x_t$ から，$y_t$ を $F_t x_t + v_t$ を用いて予測する
2. 現在の観測値 $y_t$ を得て，状態 $x_t$ を $x_t=G_t x_{t-1} + w_t$ 用いて更新する

詳しくは [カルマンフィルタ詳説](/2025ai/kalman_filter){:target="_blank"} を参照


# トップダウン，ボトムアップネットワーク (Ullman lab)

* [原著論文 Able+(2023) Top-Down Network Combines Back-Propagation with Attention](https://arxiv.org/abs/2306.02415){:target="_blank"}
* [ソースコード GitHub](https://github.com/royabel/Top-Down-Networks){:target="_blank"}

* 生物学に着想を得たインストラクションモデルの学習法を提案
* ボトムアップ (BU)-トップダウン (TD) モデルを用い，1 つの TD ネットワークを学習と注意誘導の両方に使用
* 本論文の主な貢献は以下の通り

<!-- The paper propose a biologically-inspired learning method for instruction-models.
It uses a bottom-up (BU) - top-down (TD) model, in which a single TD network is used for both learning and guiding attention.
The key contributions of the paper are: -->

* 誤差信号からの学習とトップダウンの注意を組み合わせた新しいトップダウン機構を提案
* 従来研究を拡張し，より生物学的に妥当な学習モデルへの新たなステップを提供
* 生物学的学習のためのカウンター Hebb 学習機構の提案
* 従来のネットワークの中に，課題依存した独自の部分ネットワークを動的作成。生物学に着想を得た新しい Multi Task Learning (MTL) アルゴリズムの提示

<!-- * Propose a novel top-down mechanism that combines learning from error signals with top-down attention.
* Extending earlier work, offering a new step toward a more biologically plausible learning model.
* Suggest a Counter-Hebbian mechanism for biological learning.
* Present a novel biologically-inspired MTL algorithm that dynamically creates unique task-dependent sub-networks within conventional networks. -->


<div class="figcenter">
<img src="/2023assets/top_down_processing.png" width="33%">
</div>
<div class="figcaption" style="width:66%">

Bottom-up Top-down アプローチ<br/>
BU-TD アプローチは，双方向接続を持つ BU (青色) と TD (オレンジ色) ネットワークから構成される。
これらのネットワークは再帰的に動作できる。
1 つの TD ネットワークは，ダウン誤差信号の伝搬と TD 注意の両方に使用され，BU ネットワークは入力信号の処理を行う。
右図では，この概念をマルチタスク学習の設定で説明している。
I は入力信号 (例：視覚の場合の画像)，E はエラー信号 (例 損失勾配)，A は注意信号(例: 選択された物体，場所，課題) を示す。
</div>

### カウンター Hebb 学習<!--Counter-Hebbian Learning-->

<div class="figcenter">
<img src="/2023assets/update_rule.png" width="44%">
</div>
<div class="figcaption">
カウンター Hebb 学習

* 生物学的に動機づけられた学習機構。
* 古典的な Hebb 学習と同様に，カウンター Hebb 学習則はシナプスに接続されたニューロンの活動に基づいてシナプスを更新。
* 右図に示す Counter-Hebb 学習則は，古典的 Hebb 則 (左図) のように上流ニューロンからの逆発射ではなく，側方結合を介して接続された下流 (オレンジ色で示された) カウンターニューロンに依存する。
<!-- A biologically motivated learning mechanism.
Similar to the classical Hebbian learning, the Counter-Hebb learning rule update the synapse based on the activity of the neurons connected to the synapse.
However, the Counter-Hebb update rule, presented on the right, relies on the counterpart downstream (marked in  orange) counter neurons which is connected via lateral connections instead of a back firing from the upstream neuron as in the classical Hebb rule (on the left). -->
</div>

## 活性関数とバイアス<!--\label{section - activation functions}-->

活性化関数 $\sigma$, $\bar{\sigma}$ は，要素ごとの関数であれば何でもよい。
本研究では 2 つの関数に注目する。
1 つ目はニューラルネットワークでよく用いられる ReLU である。

$$
\text{ReLU}(x):=(x)_{+}=\begin{cases}
x & x > 0 \\
0 & x\leq 0
\end{cases}$$

もう 1 つは Gated-Linear-Unit(GaLU) で，BU-TD の構造を利用し，カウンターニューロンに応じてゲーティングを行う。
<!-- The activation functions $\sigma$, $\bar{\sigma}$, may be any element-wise functions.
In this work, we focus on two functions.
The first is ReLU which is commonly used for neural networks $ReLU(x):=(x)_+=\begin{cases} x & x > 0 \\ 0 & x
\leq 0\end{cases}$.
The second is Gated-Linear-Unit (GaLU), which exploits our BU-TD structure by gating according to the counter
neurons. -->

$$
\tag{Couter Gating Def}
\text{GaLU}(x):=\text{GaLU}(x, \bar{x}) := x \cdot I_{\bar{x} > 0} =
\begin{cases}
x & \bar{x} > 0 \\
0 & \bar{x} \leq 0
\end{cases}$$

ここで，$\bar{x}$ は $x$ のカウンターニューロン，$I$ は指標関数である。
<!-- Where $\bar{x}$ is the counter neuron of $x$, and $I$ is an indicator function. -->

GaLU には興味深い特性がある。
GaLU は，BU ネットワークと TD ネットワークの間に横方向の接続性を導入し，対になるニューロンの値に基づいて一時的にニューロンをオフにする。
その結果，各ネットワークは，特定の部分的なサブネットワークで動作するように，その対応するネットワークを効果的に誘導することができる。
ただし，この関数のゲート $\bar{x}$ に対する勾配は常にゼロである。
加えて，GaLU は $x$ と インジケータ $l_{\bar{x}>0}$ これは，ReLU 関数の勾配 $\frac{\partial}{\partial\bar{x}}\text{ReLU}\left(\bar{x}\right)=I_{\bar{x}>0}$ と正確に同じであるである。
この性質は，BP と等価なバックワードパスを構築するために，学習アルゴリズム で使われる。
<!-- GaLU has some interesting properties.
It introduces lateral connectivity between the BU and TD networks by temporarily turning off neurons based on the values of their counter neurons.
As a result, each network can effectively guide its counterpart to operate on a specific partial sub-network.
However, it is worth noting that the gradients of this function with respect to the gate $\bar{x}$ are always zero.
Additionally, GaLU applies a product of $x$ with the indicator $I_{\bar{x} > 0}$ which is exactly the gradient of the ReLU function: $\frac{\partial}{\partial \bar{x}} ReLU(\bar{x}) = I_{\bar{x} > 0}$.
This property will be used in section ~\ref{section: learning algorithm} to construct a backward pass that is equivalent to BP. -->


#### マルチタスク学習 $Multi-task Learning (MTL)

MTL アルゴリズムは，課題ごとに課題依存のサブネットワークを動的に学習する。
MTL アルゴリズムは 2 つのフェーズから構成される：予測のための TD パスと，それに続くBU パス，そして学習のためのもう 1 つの TD パスである。
選択された課題は TD ネットワークに入力を提供し，活性化は ReLU 非線形性を持つ下方への注意誘導信号を伝播する。
ReLU を適用することで，課題はニューロンの部分集合 (すなわち非ゼロ値) を選択的に活性化し，前ネットワーク内の部分ネットワークを構成する。
そして BU ネットワークは，ReLU と GaLU の合成を用いて入力画像を処理する。
GaLU 関数 (破線の矢印で示す) は，対応する TD 隠れ層によって BU 隠れ層をゲートする。
その結果，BU 計算は選択されたサブネットワーク上でのみ実行される。
最後に，予測ヘッドはトップレベルの BU 隠れ層に基づいて予測を生成する。
学習のために，同じ TD ネットワークが，予測ヘッドを起点として予測誤差信号を伝播するために再利用される。
この計算は GaLU のみで行われ (ReLU なし)，これにより負の値が許容される。
最後に，'Counter-Hebb’ 学習則は，隠れ層の活性化値に基づいて両方のネットワークの重みを調整する。
したがって，標準的モデルとは対照的に，すべての計算はネットワーク内のニューロンによって実行され，学習に外部計算 (例えば誤差逆伝播法) は使用されない。
あるいは，BU と TD の重みを共有するという制約のもとで，学習段階を標準的な BP で再現することもできる。
これにより同等の学習フェーズが得られる。
<!-- The MTL algorithm offers dynamically learning task-dependent sub-networks for each task.
The MTL algorithm comprises of two phases: a TD pass followed by a BU pass for prediction, and another TD pass for learning.
The selected task provides input to the TD network, and the activation propagates downward attention-guiding signals with ReLU non-linearity.
By applying ReLU, the task selectively activates a subset of neurons (i.e. non-zero values), composing a sub-network within the full network.
The BU network then processes an input image using a composition of ReLU and GaLU.
The GaLU function (denoted with dashed arrows) gates the BU hidden layers by their corresponding counter TD hidden layers.
As a result, the BU computation is performed only on the selected sub-network. Lastly, the prediction head generates a prediction based on the top-level BU hidden layer.
For learning, the same TD network is then reused to propagate prediction error signals, starting from the prediction head.
This computation is performed with GaLU exclusively (no ReLU), thereby permitting negative values.
Finally, the 'Counter-Hebb' learning rule adjusts both networks' weights based on the activation values of their hidden layers.
Therefore, in contrast with standard models, the entire computation is carried out by neurons in the network, and no external computation is used for learning (e.g. Back-Propagation).-->

<div class="figcenter">
<img src="/2023assets/MTL_schematic.png" width="49%">
</div>

**カウンター Hebbian 学習**<br/>

1. BU ネットワークを実行し，入力 $x$ を非線形活性化関数を用いて出力 $y$ へと写像
2. 誤差信号を計算
3. 誤差信号を用いて TD ネットワークを GaLu (非線形性なし) のバイアスブロックモードで実行
4. Counter-Hebb 学習則に従い，BU と TD パラメータの両方を更新

<!-- 1. Run BU network to map the input x to an output y with non-linear activation function.
2. Compute error signals.
3. Run the TD network using the error signals, in a bias-blocking mode with GaLu (no non-lineality).
4. Update both the BU and TD parameters according to the Counter-Hebb learning rule. -->

**マルチタスク学習**<!--Multi-task learning--><br/>

1. 課題ヘッドを使って，課題 $t$ を入力とする TD ネットワークを ReLU で実行する。
2. BU ネットワークを実行し，入力 $x$ を出力 $y$ に ReLU と GaLU の合成で対応付ける。
3. 誤差信号，すなわち BU 出力に対する損失 $L$ の勾配を計算： $\displaystyle -\frac{\partial L}{\partial y}$
4. 誤差信号を入力として，GaLU (非線形性なし) のバイアスブロックモードで TD ネットワークを実行
5. すべての重みを Counter-Hebb 学習則に従って更新する (課題ヘッドは除く，6 節参照)。

<!-- 1. Run the TD network with task t as input with ReLU, using the task head.
2. Run the BU network to map the input x to an output y with a composition of ReLU and GaLU.
3. Compute error signals, i.e. the gradients of a loss L with respect to the BU output: $\displaystyle -\frac{\partial L}{\partial y}$
4. Run the TD network using the error signals as inputs, in a bias-blocking mode with GaLU (no non-lineality).
5. Update all the weights according to th Counter-Hebb learning rule. (Excluding the task head, see section 6) -->

### Rao(1990) の世界モデル

<div class="figcenter">
<img src="/2024assets/1999Rao_Fig1.jpg" style="width:39%;">
<img src="/2024assets/1999Rao_fig2.jpg" style="width:44%;">
<div class="figcaption">

左 図 1. 内部世界モデルと隠れ状態の最適推定問題。
* (a): 環境の内部モデルに依存する生物が直面する一般的な問題の本質を伝えている(O'Reilly, 1996)。
その根底にある目標は，感覚的な測定値 $\mathbf{I}$ だけが与えられた環境の隠れた内部状態を，各時間瞬間に最適に推定することである。
* (b): 推定問題に対するカルマンフィルタに基づく解の例示。
内部モデルは状態遷移行列 $\bar{\mathbf{V}}$ と生成行列 $\bar{\mathbf{U}}$ によって共同で符号化され，フィルタはこの内部モデルを用いて環境の現在の内部状態$\mathbf{r}$ の最適推定値 $\hat{\mathbf{r}}$ を計算する。

<!-- Fig. 1. Internal world models and the problem of optimal estimation of hidden state.
(a) conveys the essence of the general problem faced by an organism relying on an internal model of its environment (from O’Reilly, 1996).
The underlying goal is to optimally estimate, at each time instant, the hidden internal state of the environment given only the sensory measurements mathbf{I}.
(b) depicts a Kalman filter-based solution to the estimation problem.
The internal model is encoded jointly by the state transition matrix bar{mathbf{V}} and the generative matrix bar{mathbf{U}}, and the filter uses this internal model to compute optimal estimates hat{mathbf{r}} of the current internal state mathbf{r} of the environment. -->

右 図 2. カルマンフィルタの概念図<!--Fig. 2. Schematic diagram of the Kalman filter.-->
</div>
</div>

<!-- ### 自由エネルギーモデル (Friston+2014 他)

<div class="figcenter">
<img src="/assets/2014Friston_Fig1.svg" style="width:44%">
<img src="/assets/2009Friston_box3.svg" style="width:44%">
</div> -->

<!-- <img src="/2023assets/2018Higgins_SCAN_fig1.svg" style="width:66%;">
<img src="/2023assets/2017Higgins_SCAN_fig1ja_.svg" style="widht:66%;">

<img src="/2024assets/1993Kawato_Fig1.svg" style="width:44%">
<img src="/2024assets/1993Kawato_fig2.svg" style="width:44%">
<img src="/2024assets/1993Kawato_fig3_.svg" style="width:44%"><br/>
<img src="/2024assets/1993Kawato_fig3all.jpg" style="width:66%"><br/> -->


## ERP モデル (Laszlo&Armstrong2014)
<!-- ## 1.1. The ERP model-->

下図は，先行モデルと同様，書記素入力の分散パターンを取り込み，隠れ層で複数の非線形変換を行った後，分散意味出力を生成するモデルの構造を示している。
<!-- In prior work, we began bridging the gap between computation and cognitive electrophysiology through development of the ERP model (Laszlo&Plaut, 2012).
The ERP model is heavily based on PDP models that preceded it (e.g., Harm&Seidenberg2004, Plaut+1996, Seidenberg&McClelland1989); Fig. 1 displays the architecture of the model, which, like its predecessors, takes a distributed pattern of orthographic input, and after multiple nonlinear transformations in hidden layers, producesa distributed semantic output. -->

<div class="figcenter">
<img src="/2024assets/2014Laszlo_Armstrong_PSP_fig1.svg" style="width:55%">
<div class="figcaption" style="width:66%">

**図 1.(A)** ERP モデルのアーキテクチャ。INH は 抑制性を表す。**(B)** シグモイド関数 (挿入図) と閾値上下のアルファ関数の形状。
$\alpha$ 素子では，$t\rightarrow\infty$ において $V\rightarrow\Theta$ となる。
<!-- Fig. 1.
(A) Architecture of the ERP model. INH stands for ‘‘inhibitory’’.
(B) The shape of the sigmoid function (inset), and of the alpha function above and below threshold. Note that
for alpha units, as $t\rightarrow\infty$, $V\rightarrow\Theta$. -->
</div>
</div>

ERP モデルと先行モデルとの重要な違いは，行動だけでなく ERP の構成要素の効果もシミュレーションする必要があることである。
具体的には，N400 (語彙的意味的アクセスを試みる構成要素と考えられている。Kutas&Federmeier2011 参照) に関連する効果である。
これを可能にするために，ERP モデルには PDP 読みモデルには典型的なものではない神経学的現実的な特性が与えられた。
まず，ERP モデルが先行するモデルと異なるのは，興奮と抑制の分離である。
この分離により，興奮性素子よりも抑制性素子の方が多いこと (EPSP が優勢であると考えられている ERP のシミュレーションには重要)，興奮と抑制の時間経過が別々であること，抑制には高速と低速の集団があることなど，神経学的には現実
的な特性がいくつか付与される。
しかし，ERP モデルには，真の皮質系にみられる数多くの特性が欠けている。
我々は，モデルにさらに神経の現実性を取り入れることで，より多くの N400 効果をシミュレートできるようになると考えた。
さらに，この現実性を提供することで，シミュレートされた効果の神経機構に関する洞察が得られる可能性がある。
これは，N400 の研究では基本的に未開拓の分野である。

#### アルファモデル
<!-- ## 1.2. The alpha model-->

ERP モデルでは，平均的な意味活性化は平均的な N400 振幅と関連している (脚注 2)。
したがって，繰り返しによって減少した N400 をシミュレートするモデルでは，反復が発生した際に平均的な意味活性化が減少することが示されなければならない。
つまり，素子には疲労する能力が備わっていなければならない。
この疲労は，意味層全体ではなく，単一素子に作用する形で選択的に発生することが重要である。
なぜなら，最近活性化していない素子は，反復ではなく新しい項目が提示された場合のように，最大限に活性化できなければならないからである。
したがって，個々の意味単位の活性化の望ましい動態は，活性化のピーク (最初の提示に対する反応) が徐々に減衰していくというものである。
これは，N400 反復効果の認知理論が提唱しているものであり，また反復による N400 振幅の減少にも必要である。
	重要なのは，この動態は $\alpha$ 関数によって正式に表現できるということである。
これは、神経計算において PSP をシミュレートするために使用される。
<!--In the ERP model, mean semantic activation is linked to mean N400 amplitude.(footnote 2)
Thus, for the model to simulate reduced N400s with repetition, it must display reduced mean semantic activation when repetitions occur.
That is, units must have the capacity to become fatigued. It is important that this fatigue occur selectively, acting on single units as opposed to the entire semantic layer, because units that have not recently been active must be able to activate to maximum, as when a novel item is presented instead of a repetition.
The desired dynamic of activation for individual semantic units is thus one where a peak of activation (response to a ﬁrst presentation) is followed by gradual decay, as posited by the cognitive theory of N400 repetition effects and also as necessary to reduce N400 amplitude with repetition.
Crucially, this dynamic can be formally expressed by the alpha function; used in neural computation to simulate PSPs: -->

$$\tag{1:アルファ関数}
V=\alpha t e^{-t/T}
$$
従来から用いられてきた $\alpha$ 関数 (例: Bugmann1997) では，V は膜電位 (電圧) の測定値，$\alpha$ はスケーリング定数，$t$ は単位が活性化してからの時間ステップ数，$T$ は $V$ がピークに達するタイミングを決定する自由パラメータである (例: David+2006)。
$\alpha$ 関数の形状は，式(1) で定義され，シミュレーションで使用される。
<!-- Eq. (1): The alpha function.
In the alpha function as used classically (e.g., Bugmann1997), V is a measure of membrane potential (voltage), a a scaling constant, t the number of time steps since a unit became active, and T a free parameter that determines when V peaks (e.g., David+2006).
The shape of the alpha function, as deﬁned in Eq. (1) and as used in our simulations, is displayed in Fig. 1. -->

$\alpha$ 関数が事象関連電位のシミュレーションで使用されていることから，我々のモデルでの使用に特に適している。
それは，所望の動作が生成されるからだけでなく，皮質事象関連電位が ERP 信号のソースであるためである (Fabiani+2007)。
$\alpha$ 関数の結果である $V$ は，意味素子の活性化がリンクされている N400 と同様に，電圧を表している。
実際，この関数の妥当性は，誘発反応の動的因果モデリングにおける類似の関数の使用によって裏付けられている (Dauizeau+2011 参照)。
この種の関数は，実際のニューロンにおける活性化の動力学に近似することが示されている (David+2006)。
したがって，N400 反復効果を実装するために必要な機能の動態に関する独立した観察結果，その効果の神経源，および $\alpha$ 関数の計算特性が，シミュレーションの機序を示唆する方向に収束している。
したがって，ERP モデルを N400 反復効果のシミュレーションに拡張しようとする試みにおいて，我々は興奮性素子の活性化を $\alpha$ 関数の包絡線 (式(1) で指定) に制限した。
<!-- That the alpha function is used in simulation of PSPs makes it especially appropriate for use in our model, not only because it produces the desired dynamic, but also because cortical PSPs are the source of the ERP signal (Fabiani+2007).
The result, V,of the alpha function represents a voltage, as does the N400, to which semantic unit activations are linked. Indeed, the appropriateness of this function is supported by use of an analogous function in dynamic causal modeling of evoked responses (see Dauizeau+2011), where this type of function has been shown to approximate activation dynamics in actual neurons (David+2006).
Thus, independent observations about the dynamics of the function needed to implement N400 repetition effects, the neural source of those effects, and the computational properties of the alpha function converge to suggest a mechanism for simulation. Therefore, in our attempt to extend the ERP model to simulation of N400 repetition effects, we constrained excitatory unit activations to the envelope of the alpha function (as speciﬁed in Eq. (1)). -->

<!-- 以下では，Laszlo&Plaut(2012) のモデルを ERP モデルと呼び続けるが，$\alpha$ 関数で制約されたモデルを $\alpha$ モデルと呼ぶ。 -->
$\alpha$ モデルにおける興奮性素子の活性化に $\alpha$ 関数 (上式) を適用することが，2 つのモデル間の唯一の違いである。(脚注 3)
以下に紹介するシミュレーションの目的は，$\alpha$ 関数で実装された選択的疲労要因が，N400 反復効果に対する正式に十分な機構的説明となるかどうかを判断することである。
<!-- In what follows, we will continue to refer to the Laszlo&Plaut(2012) model as the ERP model, but we will refer to the model constrained with the alpha function as the alpha model.
Application of the alpha function (Eq. (1)) to excitatory unit activation in the alpha model is the only distinction between the two models.(footnote 3)
The goal of the simulations presented below was to determine whether a selective fatigue factor, as implemented with the alpha function, constitutes a formally sufﬁcient mechanistic explanation for N400 repetition effects. -->

<div class="footnote">

2. 多数の皮質内抑制性電位 (IPSP) と興奮性電位 (EPSP) の遠心性和によって決定される電圧。
3. モデルの構造は他のすべての点で同一であるため，$\alpha$ モデルは，ERP モデルがシミュレーション可能なあらゆる現象をシミュレーションする能力を形式的に保持していることに留意されたい。

<!-- 2. A voltage determined by distal summation of numerous cortical IPSPs and EPSPs.
3. Note that, because the architecture of the models is in all other ways identical, the alpha model formally retains the ability to simulate any phenomenon the ERP model can simulate. -->
</div>


```python
import numpy as np
import matplotlib.pyplot as plt


def alpha_f(
    alpha: float = 1.0,
    # steps=np.array([t for t in range(0,100,1)], dtype=np.float32),
    steps=np.linspace(0, 100, 1000),
    T=20.0,
):

    V = alpha * steps * np.exp(-steps / T)
    return V

alpha = 0.4
V10 = alpha_f(T=10, alpha=1.0)
V20 = alpha_f(T=20, alpha=alpha)
plt.plot(range(len(V10)), V10, label=f"T=10, alpha={alpha}")
plt.plot(range(len(V20)), V20, label=f"T=20, alpha={alpha}")
plt.legend()
plt.show()
```

### 結果 (ERP)

各項目型について，第 1 回および第 2 回提示時の中央頭頂電極における ERP の平均値 (図 2) を計算した。
このデータセットにおける N400 効果に対応する時間ウィンドウに合わせてデータをトリミングした: 250ー450ミリ秒 (Laszlo&Federmeier2011)。
ERP とシミュレーション分析の一貫性を最大限に高めるため，これらのデータは，統計的に定義された関心領域，すなわち N400 窓の半値全幅 (FWHM) に再びトリミングされた。
<!--Grand-averaged ERPs (Fig. 2) were computed over the middle parietal electrode for each item type on ﬁrst and second presentation.
Data were trimmed to the time-window corresponding to N400 effects in this data set: 250–450 ms (Laszlo&Federmeier2011).
To maximize the consistency of ERP and simulation analyses, these data were again trimmed to a statistically-deﬁned window of interest, the full width at half-maximum (FWHM) of the N400 window. -->

<div class="figcenter">
<img src="/2024assets/2014Laszlo_Armstrong_PSP_fig2.svg" style="width:77%">
<div class="figcaption" style="width:77%">

**図 2. ERP とモデル (sERP) の時間および周波数領域のデータ**<br/>
時間領域の ERP データは，頭頂葉中央の電極部位における単語，頭文字語，擬似語，および非単語文字列の提示 1 回目と 2 回目に対する全体平均反応からなる。
同じデータが周波数領域で提示される。
時間領域の sERP データは，同じ種類の項目の提示 (1 回目と 2 回目) に対するすべての意味単位の平均反応からなる。
同じデータが周波数領域で提示される。
反復効果のシミュレーションに $\alpha$ 関数の適用が必要かどうかを評価するために実施された制御シミュレーションも，オリジナルの ERP モデルを使用して実施された。
このシミュレーションでは，すべての方法は上記で説明したものと同じであったが，$\alpha$ 関数は適用されなかった。
<!-- Fig.2. ERP and model (sERP) data in the time and frequency domains.
Time-domain ERP data consists of grand-averaged responses to ﬁrst and second presentations of words, acronyms, pseudowords, and illegal strings, over the middle parietal electrode site; the same data is presented in the frequency domain.
Time-domain sERP data consists of responses, averaged over all semantic units, to ﬁrst and second presentations of the same item types.
The same data is presented in the frequency domain.
A control simulation, performed in order to assess whether application of the alpha function is necessary for simulation of repetition effects, was also conducted using the original ERP model—in this simulation, all methods were identical to those described above, but the alpha function was not applied. -->
</div></div>


### N400 成分 (Federmeier&Laszlo(2009))

ERP 信号の特定の部分 (ERP `成分`と呼ばれることもある) は，意味情報の処理と特に関連している。
N400 は，刺激開始後 400ms 付近にピークを持つ負の電圧変動であることから呼ばれ，文の文脈において意味的に異常な単語 (例えば，「彼は靴下で温かいパンを広げた」Kutas&Hillyard1980b）に反応して最初に観察された。
Kutas&Hillyard は，このような変則的な単語が，さまざまな型の予期せぬ出来事の処理に広く関連している (例えば Duncan-Johnson&Donchin1977, Ruchkin+1975) 正の going ERP 成分である P300 を誘発すると予想した。
その代わりに，意味的に予期しない文末に対しては，予期した文末と比較して，より大きな陰性が観察された。
図 1 にその例を示す。
しかし，他の理由で予期せぬ単語，たとえば予期せぬ大きさで現れた単語は，予期した P300 反応を引き起こした(Kutas&Hillyard1980a)。
このように，意味に影響を与える操作とそうでない操作とでは，脳の扱いが異なることを示す最初のヒントとなった。
<!--A particular part of the ERP signal, sometimes called a `component` of the ERP, has been specifically associated with the processing of semantic information.
The N400—so-called because it is a negative-going voltage fluctuation that tends to peak around 400 ms after stimulus-onset—was first observed in response to words that were semantically anomalous in their sentence contexts (e.g., `He spread the warm bread with socks`; Kutas&Hillyard1980b).
Kutas and Hillyard anticipated that these anomalous words would elicit a P300, a positive-going ERP component that had been broadly linked to the processing of unexpected events of a wide variety of types (e.g., Duncan-Johnson&Donchin1977, Ruchkin+1975).
Instead, they observed a larger negativity to the semantically unexpected, as compared with the expected, sentence endings.
Figure 1 shows an example. However, words that were unexpected for other reasons—for example, because they appeared in an unexpected size— did elicit the anticipated P300 response (Kutas&Hillyard1980a).
This was thus the first hint that the brain treats manipulations that impact meaning differently from those that do not. -->


<div class="figcenter">
<img src="/2024assets/2009Federmeier_Laszlo_fig1.svg" style="width:55%;">
<div class="figcaption">

**図 1 N400文意一致効果**<br/>
N400 反応は，文の文脈で予期される単語では，予期されない単語に比べて振幅が小さくなる。
したがって，例えば dog という単語は `I take my coffee with cream and ...` という文の文脈の完了としての `suger` という単語よりも，刺激開始後 250ms から 500ms の間の平均振幅反応が小さくなる。
この図とそれ以降の図では，応答は中央から後方のチャンネルで示され，負の電圧が上にプロットされている。
<!-- Figure 1 N400 sentential congruency effect.
N400 responses are reduced in amplitude for words that are expected in a sentence context relative to those that are not.
Thus, for example, the word `dog` elicits smaller mean amplitude responses between 250 and 500 ms poststimulus onset than does the word `sugar` as a completion for the sentence context "I take my coffee with cream and ...."
In this and all subsequent figures, responses are shown at a middle, centro-posterior channel, with negative voltage plotted up. -->
</div></div>

その後の研究で，N400 は実際には意味的な意外性のマーカーではないことが明らかになった。
むしろ，N400 は潜在的に意味のある刺激に対する正常な反応の一部であるようだ。
ある面では，N400 は，一般にそれに先行する「感覚的」ERP 成分に似ている。
これらの成分は，特定のモダリティで刺激を認知することによって必ず誘発され (感覚成分の異なるパターンは，各モダリティの刺激に対する反応を特徴づける; 総説は Munte+2000 参照)，その特性 (振幅，潜時，分布) は，誘発事象の物理的特性によって大きく制御される。
N400 の誘発も同様に義務的であるように思われるが，モダリティを超えて意味のある刺激に対して N400 が観察されることから，感覚処理との関連性は低い。
他の点では，N400 はより「認知的」な構成要素とも類似しており，一般にこれらの構成要素は時間的に遅れて発生し，モダリティにかなり依存しない。
認知的な成分は，課題環境による情報処理要求の影響を強く受ける。
したがって，異なる課題環境では，同じ刺激でも，これらの構成要素に対する反応パターンが大きく異なることがあり，実際，このような構成要素は，外的誘因となる事象がなくても，その不在が有益であれば，誘発されることさえある (例えば Ruchkin+1975)。
N400 は，誘発刺激の文脈設定に強く影響されるという点で，この種の成分と少なくとも1つの特徴を共有している (例えば，同じ単語がリストとして提示されるか，文の完成として提示されるかで，N400 の誘発は大きく異なる)。
<!-- Subsequent research has established that the N400 is not actually a marker for semantic unexpectedness as such. Instead, the N400 seems to be part of the normal response to potentially meaningful stimuli.
In some respects, the N400 resembles the `sensory` ERP components that generally precede it in time.
These components are obligatorily elicited by the apprehension of a stimulus in a particular modality (a different pattern of sensory components characterizes the response to stimuli in each modality; for a review, see Munte+2000), and their characteristics (amplitude, latency, and distribution) are largely controlled by the physical properties of that eliciting event.
The elicitation of the N400 seems similarly obligatory, but less yoked to sensory processing, as N400s are observed to meaningful stimuli across modalities. In other respects, the N400 is also similar to more `cognitive` components, which generally occur later in time and are fairly modality-independent.
Cognitive components are highly affected by the information processing demands placed upon the person by the task environment.
Thus, in different task environments, the same stimulus may elicit a very different response pattern on these components, and, indeed, such components can even be elicited in the absence of an external triggering event, if that absence is informative (e.g., Ruchkin+1975).
The N400 shares at least one characteristic with this type of component, in that it is strongly affected by the contextual setting of an eliciting stimulus (e.g., the same word presented in a list or as a sentence completion can elicit very different N400s). -->

このように，N400 は ERP の構成要素「型」の興味深い融合である。
詳細は後述するが，N400 はあらゆるモダリティにおいて，さまざまなタイプの刺激によって誘発され，変調される。
しかし，すべての刺激が明確な N400 活動を誘発するわけではなく，誘発される刺激には，言葉や絵などの意味に関連するものが多い傾向がある (例えば Ganis+1996, Kutas+1987)。
このような刺激は，睡眠中のある段階 (Brualla+1998)，マスキング (Deacon+2000, Kiefer2002, Misra&Holcomb2003)，注意の瞬き (Rolke+2001, Vogel+1998) のように，偶発的かつ/またはほとんど意識せずに処理される場合でも N400 を誘発する。
これらの刺激に対する N400 の振幅 (潜時ではなく) は，感覚成分に影響しがちな知覚パラメータではなく，これらの刺激に対する意味処理のしやすさに特に関連する因子によって調節される (総説は Kutas&Federmeier2000 参照)。
意味に影響しない物理的・言語的変数の操作 (文法的誤りなど; Kutas&Hillyard1983) は N400 を変調させないし，N400 の効果は，音楽など他の構造化領域における予期せぬ出来事に対しても見られない (例えば Besson+1998)。
このように，N400 は意味の処理に機能的に特異的であり，次に述べるように，多くの研究が N400 を分散型意味記憶系における処理の電気生理学的マーカとして指摘している。
<!-- N400s are thus an interesting blend of ERP component `types.`
As will be discussed in more detail, N400s are elicited and modulated by stimuli of a wide variety of types in all modalities.
However, not all stimuli elicit clear N400 activity; those that do tend to be associated with meaning, such as words and pictures (e.g., Ganis+1996, Kutas+1987).
Such stimuli elicit N400s even when they are processed incidentally and/or with little conscious awareness, as during some stages of sleep (Brualla+1998), with masking (Deacon+2000, Kiefer2002, Misra&Holcomb2003), or during the attentional blink (Rolke+2001, Vogel+1998).
The amplitude (but not the latency) of the N400 to these stimuli is modulated, not by the kind of perceptual parameters that tend to affect sensory components, but by factors specifically related to the ease of semantic processing for these stimuli (for a review, see Kutas&Federmeier2000).
Manipulations of physical and linguistic variables that do not affect meaning (such as grammatical errors; Kutas & Hillyard, 1983) do not modulate the N400, and N400 effects are also not seen to unexpected events in other structured domains, such as music (e.g., Besson+1998).
Thus, the N400 seems to be functionally specific to the processing of meaning, and, as described next, a large body of research points to the N400 as an electro-physiological marker of processing in the distributed semantic memory system. -->

### N400 の神経回路

N400 が意味記憶の処理を反映しているのであれば，その神経的起源は，機能画像や神経心理学的研究で強調された脳領域と一致すると予想される。
N400 は広い頭皮分布を持ち，ほとんどの頭皮部位で見られるが，頭の中心部で最も大きくなる傾向がある。
このようなパターンは，分散した発生源を示唆する傾向があり，実際，電気生理学的データをモデル化する試みは，皮質の発生源が広範囲に集まっていることを指摘している (Haan+2000)。
しかし，この逆問題，つまり特定の頭皮パターンに関与する神経源を特定しようとする試みは，数学的に定義が難しく，N400 のように多面的で拡散した神経源については，特に近似すら困難である。
そのため研究者たちは，大脳皮質の表面やその中に埋め込まれた電極から電気生理学的信号を測定する頭蓋内記録や，脳磁図 (MEG) や事象関連光信号 (EROS) の測定など，他の手法に目を向けてきた。
<!--If the N400 reflects processing in semantic memory, then its neural origins would be expected to line up with the brain areas highlighted by functional imaging and neuropsychological studies.
The N400 has a wide scalp distribution; it can be seen at most scalp sites, although it tends to be largest over the center of the head. This pattern would tend to implicate a distributed source, and, in fact, attempts to model the electrophysiological data have pointed to a wide-spread collection of cortical sources (Haan+2000).
However, the inverse problem—that is, attempting to determine the neural sources responsible for a particular scalp pattern—is mathematically ill-defined and is particularly difficult to even approximate for multifaceted, diffuse sources, as the N400 seems to be.
Therefore, researchers have turned to other techniques, such as the use of intracranial recordings, which measure electrophysiological signals from electrodes placed on the surface of the cortex or implanted within it, or the measurement of the magnetoencephalogram (MEG) or the event-related optical signal (EROS), which each also track correlates of brain electrical activity with high temporal resolution but provide better spatial sampling. -->

多くの MEG 研究 (例えば Halgren+2002, Helenius&Salmelin2002, Helenius+1998, 1999, Kwon+2005, Pylkkanen&McElree2007, Simos+1997, Uusvuori+2008) と 1 つの EROS 研究 (Tse+2007) が，N400 の原因となる活動の局在化を試みてきた。
これらの研究では，かなり一貫して上・中側頭回，側頭頭頂接合部，内側側頭葉に原因があると指摘されている。
いくつかの研究では，背外側前頭皮質領域も関与している (Helenius+1998)。
これらの研究のいくつかは，左半球の活動のみを記録しているが，両半球の活動を記録した研究では，両半球の活動を認める傾向がある(意味処理における右半球の重要な役割を指摘するデータの増加と一致する)。
このように，画像研究によってアモーダルな意味処理に関与することが示唆されている脳領域と同じネットワークが，頭皮に記録されたN400活動の重要な一部であるようだ。
<!-- A number of MEG studies (e.g., Halgren+2002, Helenius&Salmelin2002, Helenius+1998, 1999, Kwon+2005, Pylkkanen&McElree2007, Simos+1997, Uusvuori+2008) and one EROS study (Tse+2007) have attempted to localize the activity responsible for the N400.
These studies have fairly consistently pointed to sources in the superior/middle temporal gyrus, the temporoparietal junction, and the medial temporal lobe. Dorsolateral frontal cortical regions have also been implicated in some studies (Helenius+1998).
Although several of these studies have recorded only over the left hemisphere, studies that have recorded activity from both hemispheres have tended to find bilateral activity (consistent with growing data pointing to an important role for the right hemisphere in meaning processing; see, e.g., the review by Federmeier+2008), although the right hemisphere source is often found to be weaker.
Thus the same network of brain areas that have been implicated in amodal semantic processing by imaging studies seem to be an important part of the source of scalp-recorded N400 activity. -->

MEG と EROS 研究は，意味処理に関連する脳電気活動の発生源だけでなく，その時間経過に関する情報も提供できる。
例えば Halgren+(2002) のデータによると，頭皮記録 N400 は，左上側頭回の後半分で発症後 250ms 頃に始まる活動の波を反映しており，365ms までに前方と腹側に広がって左側頭葉の大部分を包含し，N400 反応のピーク (370～500ms の間) までに右半球の前側頭葉と両側の前頭葉に広がる。
唯一の EROS N400 研究 (Tse+2007) では，上側頭葉から前頭葉へ，そして再び前頭葉へと，同様の活動の進行が見られた。
これらの所見は，てんかん手術の術前評価を受ける患者の頭蓋内記録を用いた研究によって補完される。
EROS や MEG では (信号強度に対する様々な物理的制限のために) 皮質深部の発生源を確認することは困難であるが，N400 誘発パラダイムの頭蓋内データは，通常，内側側頭葉と下側頭葉 (てんかん発生源が最も多い) から収集されている。
頭蓋内研究では，意味プライミング，意味異常，反復，言語記憶に対する感受性において，頭皮記録N400と密接なパターンを示す前内側側頭葉の信号源が同定されている(Elger+1997，Fernandez+2001，Guillem+1996，Halgren+1994，Halgren+1994，McCarthy+1995，Nobre+1994, Nobre&McCarthy1994, Smith+1986）。
N400 様活動は，MEG/EROS で摘出された中側頭や上側頭，下側頭や前頭前野など，他の多くの脳領域からの頭蓋内記録でも観察されている。
頭蓋内記録から得られる空間的情報は，個人でサンプリングできる記録部位が比較的少ないという事実によって制限されている(また，それらの部位の配置は，研究上の関心よりもむしろ臨床上の関心によって決定されるため）。
しかし，このような研究のデータから，N400 は，高次知覚野，マルチモーダル処理野，さらには扁桃体のような情動・動機づけ関連野など，分散した脳領域の活動を反映していることが示唆される。
これらの領域はすべて，刺激開始後約250ミリ秒から500ミリ秒の間に，同じような時間スパンで活動を示す。
<!-- MEG and EROS studies can provide information not only about the source of brain electrical activity associated with semantic processing but also its timecourse.
Halgren+(2002) data, for example, suggest that the scalp-recorded N400 reflects a wave of activity beginning around 250 ms after-onset in the posterior half of the left superior temporal gyrus, spreading forward and ventrally to encompass most of the left temporal lobe by 365 ms, and then spreading to the anterior temporal lobe in the right hemisphere and to the frontal lobe bilaterally by the peak of the N400 response (between 370 and 500 ms).
The only EROS N400 study (Tse+2007) found a similar progression of activity from the superior temporal lobe to frontal areas and then back again.
These findings are complemented by work using intracranial recordings, typically from patients undergoing preoperative evaluation for epilepsy surgery.
Whereas deep cortical sources may be difficult to see with EROS and MEG (because of various physical limitations on the signal strength), intracranial data in N400-eliciting paradigms have typically been collected from the medial and inferior temporal lobe (where epileptic sources are most frequent).
Intracranial studies have identified a source in the anterior medial temporal lobe that patterns closely with the scalp-recorded N400 in its sensitivity to semantic priming, semantic anomaly, repetition, and verbal memory (Elger+1997, Fernandez+2001, Guillem+1996, Halgren+1994, Halgren+1994, McCarthy+1995, Nobre+1994, Nobre&McCarthy1994, Smith+1986).
N400-like activity has also been observed in intracranial recordings from a number of other brain areas, including the middle and superior temporal areas picked out by MEG/EROS, and inferior temporal and prefrontal cortical areas.
The spatial information available from intracranial recordings is limited by the fact that relatively few recording sites can be sampled in any individual (and because the placement of those sites is determined by clinical rather than research concerns).
However, data across such studies suggest that the N400 reflects activity in a distributed set of brain regions, including higher order perceptual areas, multimodal processing areas, and even emotion-and motivation-related areas, such as the amygdala.
These areas all show activity over a similar time span, between about 250 and 500 ms after stimulus onset. -->

もし N400 がアモーダル (またはマルチモーダル) な意味系の活動を反映しているのであれば，そのような活動は意味に関連するあらゆる刺激に反応するはずである。
実際，N400 は，話し言葉，書き言葉，手話による言葉，発音可能な偽単語 (例 pank) や親しみのある略語 (例 VCR) などの言葉に似たものなど，あらゆる種類の言語刺激に対して記録されている (Holcomb&Neville1990, Kutas+1987, Laszlo&Federmeier2008)。
N400 は環境音 (動物の鳴き声，電話の呼び出し音など)，線画や情景 (Ganis&Kutas2003, Ganis+1996, Nigam+1992)，顔 (Barrett&Rugg1989, Bobes+1994)，映画 (Sitnikova+2003)，ジェスチャー (Kelly+2004, Wu&Coulson2005) など，意味はあるが非言語的な刺激に対しても観察される。
N400 反応のモダリティ非依存性のもう 1 つの重要な側面は，N400 振幅が刺激のモダリティや種類に関係なく，刺激間の意味的関係によって調節されることである。
すなわち，例えば絵に対する N400 反応は，別の絵との意味的関係 (Barrett&Rugg1990b, McPherson&Holcomb1999) だけでなく，視覚的に提示された単語や文 (Federmeier&Kutas2002, Wich+2003)，聴覚的に提示された単語 (Pratarelli1994)，あるいは匂い(Grigor+1999, Sarfarazi+1999) でも影響を受ける。
このようなクロスモダリティ効果は，対応するイン・モダリティ効果よりも弱いことがあるが (Anderson&Holcomb1995)，刺激をマスクして戦略的な注意主導型処理の寄与を減らしても持続する (Eddy+2006, Kiyonaga+2007)。
このように，N400 は感覚モダリティや刺激の種類にかかわらず，共通の処理段階で生じるようである。
<!-- If the N400 reflects activity in an amodal (or multimodal) semantic system, then such activity should be seen in response to the full range of stimuli that are associated with meaning.
And, in fact, N400s have been recorded to all types of linguistic stimuli, including spoken, written, and signed words, and word-like items such as pronounceable pseudowords (e.g., pank) and familiar acronyms (e.g., VCR) (Holcomb&Neville1990, Kutas+1987, Laszlo&Federmeier2008).
N400s are also observed to meaningful but nonlinguistic stimuli such as environmental sounds (e.g., animal sounds, telephone ringing; Chao+1995, Van Petten&Rheinfelder1995), line drawings and scenes (Ganis&Kutas2003, Ganis+1996, Nigam+1992), faces (Barrett&Rugg1989, Bobes,+1994), movies (Sitnikova+2003), and gestures (Kelly+2004, Wu&Coulson2005).
Another important aspect of the modality-independence of the N400 response is that N400 amplitudes are modulated by semantic relationships between stimuli, irrespective of stimulus modality or type.
That is, the N400 response to a picture, for example, can be affected not only by its semantic relationship with another picture (Barrett&Rugg1990b, McPherson&Holcomb1999), but also with a visually presented word or sentence (Federmeier&Kutas2002, Wich+2003), an auditory word (Pratarelli1994)or even a smell (Grigor+1999, Sarfarazi+1999).
Such cross-modal effects are sometimes weaker than corresponding within-modality ones (Anderson&Holcomb1995) but persist even when stimuli are masked to reduce the contribution of strategic, attentionally driven processing (Eddy+2006, Kiyonaga+2007).
Thus, the N400 seems to occur at a processing stage that is common across sensory modality and stimulus type. -->

一方，もし意味系がモダリティ依存的な処理領域とモダリティ非依存的な処理領域を含んでいるならば，N400 の発生源は入力の種類や単語の種類によって変化することが予想される。
実際，異なる種類の刺激によって誘発される N400 の頭皮分布には信頼できる違いがある。
視覚的に提示された単語に対する N400 は，内側，中心-後方に焦点があり，左半球よりも右半球で大きくなることが多い (電気双極子の正確な方向によっては，左半球の刺激源が右半球の電極部位に極大を持つ電気活動を誘発することがあるので，右半球の関与が大きいことを示唆するものと考えるべきではない, Kutas&Hillyard1982)。
代わりに，聴覚的な単語に対する N400 は，より中心的な頭皮分布を示す (Holcomb&Anderson1993, McCallum+1984)。
環境音に対する N400 は，聴覚的な単語に対するN400と同様の頭皮分布を示すが，大脳半球の非対称性は異なる。
これは，言語刺激の処理には左半球の偏りがあるが，非言語刺激の処理には右半球の偏りがあるとする見解と一致している (Van Petten&Rheinfelder1995)。
絵や情景に対する N400 反応は，視覚的に提示された単語に対する反応よりも明らかに前方である (Ganis+1996，Holcomb&McPherson1994)。
興味深いことに，抽象的な単語と比較して具体的な単語に対する N400 反応でも同様の前方シフトが見られる (Holcomb+1999, Kounios&Holcomb1994, Lee&Federmeier2008)。
このような分布の違いの正確な性質は完全には理解されていないが，その存在は，意味処理が異なる種類の刺激に対して部分的に非重複な神経領域セットからサンプリングされることを示唆している (したがって，機能的にも非同一である可能性がある)。
<!-- On the other hand, if the semantic system contains modality-dependent as well as modality-independent processing areas, then the source of the N400 might be expected to shift for different kinds of inputs or different kinds of words.
In fact, there are reliable differences in the scalp distribution of the N400 elicited by different types of stimuli.
N400s to visually presented words have a medial, centro-posterior focus and are often larger over the right than the left hemisphere (which should not be taken to suggest greater involvement from the right hemisphere, as, depending on the precise orientation of the electrical dipole, a left hemisphere source can elicit electrical activity with a maxima over right hemisphere electrode sites) (Kutas&Hillyard1982).
N400s to auditory words, instead, manifest a more central scalp distribution (Holcomb&Anderson1993, McCallum+1984).
Environmental sounds elicit a scalp distribution similar to that seen for auditory words, but with a different pattern of hemispheric asymmetry.
This is consistent with views that posit a left hemisphere bias for the processing of verbal stimuli but a right hemisphere bias for the processing of nonverbal stimuli (Van Petten&Rheinfelder1995).
N400 responses to pictures and scenes are notably more anterior than those to visually presented words (Ganis+1996, Holcomb&McPherson1994), perhaps reflecting enhanced contributions from brain areas involved in visual-or imagery-related processing.
Interestingly, a similar anterior shift is seen for the N400 responses to concrete, as compared with abstract, words (Holcomb+1999, Kounios&Holcomb1994, Lee&Federmeier2008).
Although the precise nature of these distributional differences is not entirely understood, their existence suggests that semantic processing samples from partially nonoverlapping sets of neural areas for different types of stimuli (and may therefore be functionally nonidentical as well; see, e.g., Federmeier&Kutas2001), consistent with the Hebbian cell-assembly type of accounts of semantics that have already been discussed. -->

### N400 と概念構造と柔軟性

N400 が意味記憶の処理のマーカーであるならば，行動研究で明らかにされた概念レベルの構造を反映するはずである。
N400 は，文の検証に関する ERP 研究で見られるように，知識の分類学的構成に敏感である (All dogs are animals/furniture; Fischler+1983)。
N400 はまた，典型性によって段階的にカテゴリーメンバーシップに敏感であり (図 2)，カテゴリーラベルの手がかりの後では，典型的でないカテゴリーメンバーよりも典型的なカテゴリーメンバーにより大きな促進 (振幅の減少) が見られる (例えば `DOG` の手がかりの後では，`Bichon Frise` よりも `Collie` に反応する N400 が小さい; Harbin+1984, Heinze+1998, Polich1985, Stuss+1988)。
より一般的には，N400 振幅は，物理的，機能的，感情的，認知的特徴の共有を含む，刺激間の多くのタイプの意味的類似性によって調節される (例えば Barrett&Rugg1990a,b, Bentin+1985, Holcomb&Neville1990, Kellenbach+2000, Zhang+2006)。
このような感度は，類似性やカテゴリー関係に気づくよう指示されたときだけでなく，より暗黙的な条件下でも生じる。
例えば，文処理 (あからさまな行動課題なしに，参加者が単に理解のために読む場合) において，予想される語尾に対するカテゴリー的類似性は，文脈的に変則的な文の完成 (例えば「彼はパスをキャッチし，タッチダウンを決めた)。
このように，特定の課題状況にとって意味関係が無関係な場合でも，N400 の処理は概念知識の構造に影響されるようである。
最後に，N400 の効果は新しく学習したカテゴリーでも観察され，訓練セットと共通する特徴が多い新しい模範例に対する N400 は小さい (Gratton+2009)。
<!--If the N400 is a marker of processing in semantic memory, then it should reflect the kind of conceptual-level structure uncovered in behavioral studies.
The N400 is sensitive to the taxonomic organization of knowledge, as can be seen in ERP studies of sentence verification (with smaller N400s to `animals` than `furniture` in "All dogs are animals/furniture"; Fischler+1983).
The N400 is also sensitive to category membership in a manner graded by typicality (Figure 2), with greater facilitation (amplitude reduction) for more than less typical category members following a category label cue (e.g., smaller N400s in response to `Collie` than `Bichon Frise` after the cue `DOG`; Harbin+1984, Heinze+1998, Polich1985, Stuss+1988).
More generally, N400 amplitudes are modulated by semantic similarity of many types between stimuli, including shared physical, functional, affective, and cognitive features (e.g., Barrett&Rugg1990a,b, Bentin+1985, Holcomb&Neville1990, Kellenbach+2000, Zhang+2006).
This sensitivity arises not only when participants are directed to notice or judge similarity or categorical relations, but also under more implicit conditions.
For example, during sentence processing (when participants simply read for comprehension without any overt behavioral task), categorical similarity to an expected ending produces N400 facilitation for even contextually anomalous sentence completions (e.g., "He caught the pass and scored another touchdown.
There was nothing he enjoyed more than a good game of baseball"; Federmeier&Kutas1999, 2001).
Thus, even when semantic relationships are irrelevant for a particular task situation, N400 processing seems to be influenced by the structure of conceptual knowledge.
Finally, N400 effects can be observed even for newly learned categories, with smaller N400s to novel exemplars that share more features in common with the training set (Gratton+2009). -->

<div class="figcenter">
<img src="/2024assets/2009Federmeier_Laszlo_fig2.svg" style="width:49%">
<div class="figcaption">

**図 2 N400カテゴリー典型性効果**<br/>
「果物の一種」のようなカテゴリーラベルの手がかりに対して，N400 反応は，非メンバー (例えば 10 セント硬貨) に対してカテゴリーメンバー (例えば「リンゴ」や「さくらんぼ」）に対して振幅が減少し，低い典型性 (例えば「チェリー」) よりも高い典型性 (例えば「リンゴ」) に対してより減少する。
<!-- Figure 2 N400 category typicality effects.
In response to a category label cue, such as "A type of fruit," N400 responses are reduced in amplitude to category members (e.g., `apple` or `cherry`) relative to nonmembers (e.g., `penny`) and are more reduced to high typicality (e.g., `apple`) than to low typicality (e.g., `cherry`) category exemplars. -->
</div></div>


N400 は意味記憶における能動的な処理を反映すると仮定されているため，情報使用の動的特性，すなわち，概念情報にアクセスする頻度や直近の頻度，意味のある項目が出現する文脈や過去に出現した文脈などの要因にも敏感であるはずである。
図 3 からわかるように，N400 振幅は確かに単語頻度に影響され，頻度の高い単語に対する N400 反応は低い単語に対する反応よりも小さい (促進される) (Muente+2001, Rugg1990, Van Petten&Kutas1990)。
図 3 が示すように，N400 は反復にも敏感であり (Rugg1985, Van Petten+1991)，認識記憶によって調節される (Chao+1995, Friedman1990, Smith+1986)。
さらに，記憶による N400 へのこのような影響は，意味記憶ではなくエピソード記憶に障害のある健忘患者で保たれる (Olichney+2000)。
最後に，N400 は文脈に非常に敏感である。
実際，N400 の測定法として最も重要な用途の 1 つは，言語における文脈効果の研究である。
N400 の振幅は，文脈が 1 つの単語や絵であろうと，文，談話，映画であろうと，その文脈に対する意味項目の適合性によって調節される (言語的文脈については Kutas&Federmeier2000 の総説を，非言語的文脈については West&Holcomb2002, Sitnikova+2003 などを参照)。
N400 に対する文脈の効果は段階的であり，N400 の振幅は，文脈適合性の尺度である「クロース確率」(与えられた文の断片を特定の単語で完結させることを選択する人の割合; Taylor1953) などと強い負の相関を示す。
このように，N400 は，概念処理の行動研究が強調してきた構造と柔軟性の両方を指標化している。
<!-- Because the N400 is assumed to reflect active processing in semantic memory, it should also be sensitive to dynamic properties of information use—that is, to factors such as the frequency and recency with which conceptual information has been accessed and to the context in which a meaningful item occurs or has occurred in the past.
As can be seen in Figure 3, N400 amplitudes are indeed affected by word frequency, with smaller (facilitated) N400 responses to high than to low frequency words (Muente et al., 2001; Rugg, 1990; Van Petten & Kutas, 1990).
As Figure 3 shows, the N400 is also sensitive to repetition (Rugg1985, Van Petten+1991) and is modulated by recognition memory (Chao+1995, Friedman1990, Smith+1986).
Furthermore, such effects of memory on the N400 are preserved in amnesic patients (Olichney+2000), who are impaired in episodic—but not semantic—memory.
Finally, the N400 is highly sensitive to context; indeed, one of the most important uses of the N400 as a measure has been in studies of context effects in language. N400 amplitudes are modulated by the fit of a meaningful item to its context, whether that context is a single word or picture, or a sentence, discourse, or movie (for verbal contexts, see review by Kutas&Federmeier2000, for nonverbal contexts, see, e.g., West&Holcomb2002, Sitnikova+2003).
Context effects on the N400 are graded, with the amplitude of the N400 showing a strong negative correlation with measures of contextual fit, such as `cloze probability` (the percentage of people who would choose to complete a given sentence fragment with a particular word; Taylor1953).
Thus, the N400 indexes both the structure and the flexibility that behavioral studies of conceptual processing have highlighted. -->

<!-- A 5 mV  Repetition 400 ms Word: 1st presentation Word: 2nd presentation  B 5 mV  Frequency Low frequency word High frequency word  C Neighborhood size 5 mV High N string Low N string -->

<div class="figcenter">
<img src="/2024assets/2009Federmeier_Laszlo_fig3.svg" style="width:77%;">
<div class="figcaption">

**図 3 N400 に対する反復，頻度，書記近傍のサイズの効果**<br/>
**(A)** リスト形式の単語を 2 回目に提示したときに生じる N400 は，1 回目に提示したときに生じる N400 よりも小さい。<br/>
**(B)** 高頻度語は低頻度語よりも N400 が小さい。<br/>
**(C)** 無意味文字列は，書記近傍サイズが大きい場合，書記近傍サイズが小さい場合よりも N400 が大きくなる。
これらの因子は，意味的一致性とともに，N400 振幅の最も重要な決定因子である。
<!-- Figure 3 Effects of repetition, frequency, and orthographic neighborhood size on the N400.
In (A), the N400 elicited by the second presentation of a word in a list format is smaller than that to the first presentation.
In (B), higher frequency words elicit smaller N400s than lower frequency words.
In (C), meaningless strings with high orthographic neighborhood size elicit larger N400s than those with low orthographic neighborhood size.
These factors, along with semantic congruency, comprise the most important determinants of N400 amplitude. -->
</div></div>

