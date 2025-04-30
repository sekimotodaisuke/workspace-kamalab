# 2025.02.25 Discussion

先生から

```
Reviewer2を怒らせてしまったかもですね........- Reviewer2が指摘する参考文献は引用していなかった？まずは，それを入れ  て，それとの違いを追加する必要があります．- 45degreeの仮定（前提条件）は，なしでもできるように改良していたね（こ  の論文でははずしたかもしれませんが....） その仮定なしで実装可能な説  明をわかりやすく書きましょう- minor remarksに対する修正は，しましょうReviewer1の指摘も考慮すると，内容をわかってもらうためにとった書き方が，原理提案にとどまると見られてしまった感があります．正確に理解させようと条件をしっかり書いたことで，非常に応用がないものと誤解されてしまったかもです．よって，もっと実用的なものを求めるコメントになってしまっている印象です．Reviewrに対する説明（反論）を準備してもらって，2.25火にDしましょう！IEEE Photonics Journalは，"....optical communications devices, systems, and technologies, ....”もカバーとあるので，そこへの投稿しましょう
```

[rejectメール要約](2025%2002%2025%20Discussion%201ca4eefe9fe38063bf39c2f9511f1c4e/reject%E3%83%A1%E3%83%BC%E3%83%AB%E8%A6%81%E7%B4%84%201ca4eefe9fe380fca864e02001204fca.md)

### 濱上さんの論文

R. Hamagami, T. Ebihara, N. Wakatsuki, Y. Maeda and K. Mizutani, "Rolling-Shutter Sensor-Based Visible Light Communication with Cross-Screen Filter: Communication and Positioning System Using a Commercial Camera," *2021 IEEE 10th Global Conference on Consumer Electronics (GCCE)*, Kyoto, Japan, 2021, pp. 386-390.

[https://ieeexplore.ieee.org/document/9621902](https://ieeexplore.ieee.org/document/9621902)

[Rolling-Shutter_Sensor-Based_Visible_Light_Communication_with_Cross-Screen_Filter_Communication_and_Positioning_System_Using_a_Commercial_Camera.pdf](2025%2002%2025%20Discussion%201ca4eefe9fe38063bf39c2f9511f1c4e/Rolling-Shutter_Sensor-Based_Visible_Light_Communication_with_Cross-Screen_Filter_Communication_and_Positioning_System_Using_a_Commercial_Camera.pdf)

- 国際会議で入れておらず，そのままにしていた．
- 従来の論文との違い: 従来の位置推定は1 time/frame
    - 十字方向（ISの水平，垂直方向）に光を拡散させていた．
    - 二つの光線の交点がLEDの位置であると分かる．
    - 垂直方向の光線を検出し，その後に水平方向を光線を検出する．そのとき，位置推定・出力を行える．
    - 今回の研究では，斜め方向に光を拡散させるため拡散光を検出する各行ごとに位置推定可能となった．

---

### 研究の目的

- 従来では十字方向に光を拡散させており，位置推定が1 time/frameとなっていた．
- CFによる拡散光を斜め方向にすれば，各行ごとに位置推定ができるのでは？
    - ISの水平方向に対して に拡散するよう取り付ける．

---

### CF取り付けの条件が厳しい

ISの水平方向から に拡散するよう，CFを正確に取り付けることは困難．

- 回帰直線を用いた位置推定を提案
    - 取り付け直後の1フレームで，拡散光の傾きを把握．
        - LED1つを点灯させたものを捉える．
        - 一度取り付ければフィルタが動かない限り，拡散光の傾きは変わらないため，以降このフレームで求めた傾きを用いて位置推定に使用する．
    - 2フレーム目から位置推定を行う．
1. [1フレーム目] 拡散光点の決定
    
    **↑ 中点で良いのか問題**
    
    拡散光の左端右端それぞれ取得
    
    1. 拡散光一つ目の左端を得る\ell_1
    2. \ell_1に垂直な直線mを求める
    3. 直線mと右端\ell_2の交点を求める
    4. 直線m の\ell_1と\ell_2上の点の中点を，拡散光点とする．
2. [1フレーム目] 拡散光線の傾き推定
3. [2フレーム目以降] 各行で位置推定
    1. 拡散交点の決定
        
        1. と同じ手法
        
        行 で初めて検出
        
    2. 現在の行と光源との位置関係を推定
        
        これまでの行の拡散光点からなる，回帰直線を求める
        
        傾き であれば，フレーム下向きに光源が存在
        
        であれば，フレーム上向きに光源が存在すると仮定
        
    3. 現在の行の拡散光点と光源との位置関係を用いて，位置推定・出力する

---

### 複数個のLEDを同時に点灯できないのか

同時に点灯できる変調方式を思いついていない．CSK？

- 同一平面上に複数個のLEDが存在すると仮定すれば，
LED1, 2の唯一無二の輝度値で表現できる
- しかし，奥行きが変動するため輝度値も距離によって変わってしまい，この手法は取れない．
- 色でなら識別可能であると考えるが，実用的に考えると白一色で統一させたい．

---

### 環境光の影響

現在，暗室環境で行っている．

---

### LED複数環境の有効性，正当性

2個だけではなく，3個以上の結果も示した方が良いのでは

---

### 列車の速度とフレームの取得速度

列車の速度: 約220 mm/s

フレームの取得速度:

フレームレート？→30fpsなので30msごとに撮影したものを取得する

---

### の実際の値

式(8): $T_p = \frac{m}{R_f y_h}$

$R_f=30, y_h=1200, m=60$より，

$T_p=1.66 \ldots \mathrm{[ms]}$ごとにLEDの点灯切り替えをしている

---

### 従来手法の初めて推定できる $y=654$ 行目

XXX行目から，LEDを捉え始める．（LEDの円の像の上端）

徐々に行ごとの非ゼロの輝度値のピクセル数が多くなる

654行目でピクセル数最大となり．655行目から減少していく．

LEDの座標はそれぞれ，
y座標は654行目，y座標は654行目における連続した非ゼロ輝度値のピクセルの中点となる．

---

### 今後の研究の方向性，展望

- 複数LEDが同時点灯していても対応可能に
- 環境光あり，屋外の場面で使えるか確認する

---