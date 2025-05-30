# 静止LEDを用いた動的LEDの位置推定

> [!question]+ Idea
LED0: 基準信号として固定，常時点灯
> 受信機はLED0位置を既知とする．
> 
> 動的物体LED1が，LED0と干渉（2点）
> 
> これから位置推定できない？

> [!todo]+
>
> プログラム作成する
> 
> 閾値設定方法考える

---

- 三次元空間座標$(X, Y, Z)$→IS平面座標

	$$
		\begin{aligned}
			x =& f \frac{X}{Z} \\
			y =& f \frac{Y}{Z} \\
		\end{aligned}
		$$

- ISのサイズ

	$$
		\begin{aligned}
			h =& 4.5 \mathrm{[\mu m]} * 1200 \mathrm{[pixel]} = 5.4 \mathrm{[mm]}\\
			w =& 4.5\mathrm{[\mu m]} * 1600 \mathrm{[pixel]} = 7.2 \mathrm{[mm]}
		\end{aligned}
	$$
	
- 画角

	$$
		\begin{aligned}
			H =& f \frac{h}{Z} \\
			W =& f \frac{w}{Z}
		\end{aligned}
	$$

- mm→pixel変換

	$$
		\begin{aligned}
		x_\mathrm{pixel} =& f \frac{1600X}{Zw} \\
		y_\mathrm{pixel} =& f \frac{1200Y}{Zh}
		\end{aligned}
	$$
	
## LED1の奥行き

- LED0:  $Z_0=1000\mathrm{[mm]}, (x_0,y_0) = (200,600)$
	$$ \begin{aligned}
	\ell_1:&  y=x-x_0+y_0 \\
	\ell_2:& y = x_0-x+y_0 \\
	
	\end{aligned}  	$$
 
- LED1: $Z_1=\mathrm{?[mm]}, (x_1, y_1)$
	$$ \begin{aligned}
	m_1:&  y=x-x_1+y_1 \\
	m_2:& y = x_1-x+y_1
	\end{aligned}  	$$

	$$
	\begin{aligned}
		X_1 &= \frac{Z_1x_1}{f}\\
		Y_1 &= \frac{Z_1y_1}{f}
	\end{aligned}
	$$
	- $X_1, Y_1$が既知であるとき
			$Z_1 = \dfrac{fX_1}{x_1} = \dfrac{fY_1}{y_1}$


---

- 干渉点$q$: 
	$$ \begin{aligned}
	q_1 =& \frac{x_0-x_1+y_0+y_1}{2}\\
	q_2 =& \frac{x_1-x_0+y_0+y_1}{2}
	\end{aligned}  	$$

CFなしでは，撮影されたLED像のサイズと既知の物理サイズから奥行きを推定できた

CFありでは，それができない．
