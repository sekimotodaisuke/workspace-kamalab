# kamalab

クロスフィルターを用いたローリングシャッタカメラによる相対位置推定

Relative Position Estimation Using Cross Filter for Rolling-Shutter Cameras

[IEEE Xplore globecom](https://ieeexplore.ieee.org/document/10900951)

[IEEE Xplore photonics](https://ieeexplore.ieee.org/document/11155154/)

[Photonics 2025](photonics2025/photonics2025-index.md)

---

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
