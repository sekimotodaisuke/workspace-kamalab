# CFを用いた暗号化

> [!todo]
> - [ ] 位置情報を用いた暗号化手法の研究を探す
> - [ ] 特定の位置でのみ復号できる利点，利用場面を考える
> 	- 光源，干渉点の位置から復号するため一度静止したらずっと同じ鍵である．
> 	- 多く移動する状況が適切？
> - [ ]  LED複数使用するとき，
> 	- それぞれをどのようにOOKで得るのか．
> 	- 干渉点の行はどうする？

---
### 背景
- VLCの特徴である空間的な制御を，利用した暗号方式が必要．
	- 鍵を空間的な位置情報とすることで，鍵の伝送や認証が低遅延・効率良くなる．
- クロスフィルタ
	- 光を拡散させるフィルタ，カメラに取り付ける
	- 十字方向に取り付け，SNR / 通信距離 / データレート向上[^1]
	- 斜め方向に取り付け，フレーム各行で位置推定できるように[^2]

### 応用場面
- ドローン間通信
	- 互いに移動する環境でも利用可
- 交通やロボットの制御
	- 特定の位置，方向にいる受信機に対してのみ通信を行う
- 美術館の展示品案内
	- 展示品を見てる時だけ，その展示品の紹介を受け取れる

### 理論
- LED座標2点$x_\mathrm{LED1}, y_\mathrm{LED2}$，干渉点座標2点$(u_1, v_1), (u_2, v_2)$を用いて暗号化

- 送信機
	1. IS上のLED座標を推定
   LEDのカメラ座標を$(X_\mathrm{LED}, Y_\mathrm{LED}, Z_\mathrm{LED})$としたとき，LEDの画像座標は
			$(x_\mathrm{LED},y_\mathrm{LED}) = \dfrac{u-c_x}{f_x z_c}, \dfrac{v-c_y}{f_y z_c}$
		である．（ここで，$f_x, f_y$は焦点距離(pixel単位)$c_x, c_y$は主点）
		![[image2camera3-1.jpg.webp]]
	2. LED座標から拡散光線を求め，干渉点２点を得る
	3. LED, 干渉点座標を元に暗号化
		
- 受信機
	  1. IS上のLED座標を推定
	  従来のCFを用いた位置推定
	  光源位置から拡散光線を求め，干渉点２点を得る
	  2. 各行の輝度値を読み取る（OOK）
	  3. LED，干渉点座標を元に復号

### 評価
- 暗号化する領域の大きさによる推定誤り
- 角度を変えることで復号不可能になることを確認


### 課題
- 受信機の位置を知るだけで，IS上のLED・干渉点座標が分かってしまう．
	- CFの取付角度を受信機によって変える？ ← 結局知られたら











<!-- reference -->

[^1]: R. Hamagami, T. Ebihara, N. Wakatsuki, Y. Maeda and K. Mizutani, "Rolling-Shutter Sensor-Based Visible Light Communication with Cross-Screen Filter: Communication and Positioning System Using a Commercial Camera," 2021 IEEE GCCE, pp. 386–390, Kyoto, Japan, 2021. 

[^2]: D. Sekimoto, K. Kamakura, M. Kinoshita and T. Yamazato, "Relative Position Estimation Using Cross Filter for Rolling-Shutter Cameras," IEEE GLOBECOM, Cape Town, South Africa, pp. 2299–2304, 2024. 
