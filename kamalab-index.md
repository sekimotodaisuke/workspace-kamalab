# kamalab

[修士論文ネタ](master_idea/master_idea-index.md)

[CS研2025](cs2025/cs2025-index.md)

---

### [MATLAB] 変数をすべて構造体にする
関数の戻り値に
```
% ローカル変数を構造体にする
vars = whos;
out = struct();
exclude = ["out","vars","exclude"];  % 自分自身や制御用は除外
for k = 1:numel(vars)
		name = string(vars(k).name);
		if ~ismember(name, exclude)
				out.(vars(k).name) = eval(vars(k).name);
		end
end
```

---

> [!NOTE]- Minecraft
> mserv.f5.si:5250

---

クロスフィルターを用いたローリングシャッタカメラによる相対位置推定

Relative Position Estimation Using Cross Filter for Rolling-Shutter Cameras

[IEEE Xplore globecom](https://ieeexplore.ieee.org/document/10900951)

[IEEE Xplore photonics](https://ieeexplore.ieee.org/document/11155154/)

[Photonics 2025](photonics2025/photonics2025-index.md)

```
@INPROCEEDINGS{10900951,
  author={Sekimoto, Daisuke and Kamakura, Koji and Kinoshita, Masayuki and Yamazato, Takaya},
  booktitle={GLOBECOM 2024 - 2024 IEEE Global Communications Conference}, 
  title={Relative Position Estimation Using Cross Filter for Rolling-Shutter Cameras}, 
  year={2024},
  volume={},
  number={},
  pages={2299-2304},
  keywords={Geometry;Estimation error;CMOS image sensors;Light emitting diodes;Cameras;Global communication;Lenses},
  doi={10.1109/GLOBECOM52923.2024.10900951}}


@ARTICLE{11155154,
  author={Sekimoto, Daisuke and Kamakura, Koji and Kinoshita, Masayuki and Yamazato, Takaya},
  journal={IEEE Photonics Journal}, 
  title={Relative Position Estimation Using Cross Filter for Rolling-Shutter Cameras}, 
  year={2025},
  volume={17},
  number={5},
  pages={1-9},
  keywords={Light emitting diodes;Estimation;Cameras;Lenses;Image edge detection;IP networks;Image sensors;Estimation error;Electronic mail;Optical transmitters;Position estimation;visible light communication;LED;rolling shutter camera;cross filter},
  doi={10.1109/JPHOT.2025.3608630}}

```

---