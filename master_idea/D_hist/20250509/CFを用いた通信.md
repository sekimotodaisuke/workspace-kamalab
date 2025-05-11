# CFを用いた暗号化

LED2つ使用


- LED座標2点$x_\mathrm{LED1}, y_\mathrm{LED2}$，干渉点座標2点$(u_1, v_1), (u_2, v_2)$を用いて暗号化

LEDのカメラ座標を$(X_\mathrm{LED}, Y_\mathrm{LED}, Z_\mathrm{LED})$としたとき，LEDの画像座標は
	$(x_\mathrm{LED},y_\mathrm{LED}) = \dfrac{u-c_x}{f_x z_c}, \dfrac{v-c_y}{f_y z_c}$
である．（ここで，$c_x, c_y$は主点）

![[image2camera3-1.jpg.webp]]