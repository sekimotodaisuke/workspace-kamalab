# CFを用いた暗号化

LED2つ使用


- LED座標2点$x_\mathrm{LED1}, y_\mathrm{LED2}$，干渉点座標2点$(u_1, v_1), (u_2, v_2)$を用いて暗号化

LEDのカメラ座標を$(X_\mathrm{LED}, Y_\mathrm{LED}, Z_\mathrm{LED})$としたとき，LEDの画像座標は
	$(x_\mathrm{LED},y_\mathrm{LED}) = \dfrac{u-c_x}{f_x z_c}, \dfrac{v-c_y}{f_y z_c}$
である．（ここで，$f_x, f_y$は焦点距離(pixel単位)$c_x, c_y$は主点）

![[image2camera3-1.jpg.webp]]

### 利用場面
- 交通やロボットの制御
	- 特定の位置，方向にいる受信機に対してのみ通信を行う
- 美術館の音声案内
	- 展示品を見てる時だけ，その展示品の紹介を受け取れる

### 評価
- 暗号化する領域の大きさによる推定誤り
- 角度を変えることで復号不可能になることを確認



- 受信機の位置を知るだけで，IS上のLED・干渉点座標が分かってしまう．
- 