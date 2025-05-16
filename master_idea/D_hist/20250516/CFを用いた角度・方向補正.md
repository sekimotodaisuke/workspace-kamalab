# CFを用いた角度・方向補正

- 干渉点から何を活かせる？
	- 複数LEDの光源位置を求める場合と何が違う？

- 推定したLED座標から干渉点を求め，実際の干渉点との差異を補正に用いる
	- 移動するから干渉点の位置は変わるもの．推定と差が出て当たり前．

---

光源位置からCameraの傾きを求める（AoA）

$$
\mathrm{AoA} = \tan^{-1} \frac{x_\mathrm{LED}-x_\mathrm{center}}{f}
$$

---

LED: https://akizukidenshi.com/catalog/g/g108956/

抵抗: $10\,\mathrm{\Omega}$

5V, $10\,\mathrm{\Omega}$より，500mAの電流が流れる，（定格）
