# 2025.05.30(Fri)\_複数LEDにおけるCFを用いた通信

![](slide.pdf)
## 静止LEDを用いた動的LEDの位置推定
> [!todo]-
> - [x] 閾値の決定方法の検討 → [閾値決定方法](#閾値決定方法)
> - [ ] 適応閾値の検討も
> - [ ] 拡散光点の決定方法を検討 → [拡散光点決定方法](#拡散光点決定方法)
> - [ ] MATLABプログラムの作成
> 	- [x] 画像の読み込み（今回は，設定画像不要）
> 	- [ ] 左端右端の検出
> 	- [ ] 拡散光点の決定
> 	- [ ] Toolboxのインストール
> 		- Image Processing Toolbox
> 		- Computer Vision Toolbox
> 	- [ ] カメラ座標をシミュレーションで再現する
> - [ ] LED0を遠く配置し，LED1を近くして撮影してみる
> - [ ] Geogebraのを修正．幾何学的関係が得られないか．
>	- IS平面上でCFによる拡散を表せるように
>	- $Z$を変えた時の挙動
> - [ ] 入射光の角度によって，CFによる拡散は変わるのか
> 	- 光量
> 	- 線の長さ
> - [ ] $Z_1$を求められないか，幾何学的観点から検討
> 	- あと到来角を求めれば，$Z_1$を決定できるのでは？
> 	- IS上の位置から到来角を求める研究を見てみる

### 閾値決定方法

[大津の二値化法 - Wikipedia](https://ja.wikipedia.org/wiki/大津の二値化法)

[2値化(大津の2値化) \| 画像認識の技術ブログ \| マクセルフロンティア株式会社](https://frontier.maxell.co.jp/blog/posts/4.html)

1. 各ピクセルの輝度分布を求める
2. 閾値$t$を境目にクラスを分ける
3. 分離度を求める

### 拡散光点決定方法

- edge配列(行\*edge個数分)，使われていないときはNanで管理
- 非ゼロの輝度値が10pixel連続して現れたedgeに追加

### $Z_1$の推定方法

---

## CFを用いた6DoF推定

> [!todo]
> - [ ] 6DoF推定の論文見る

---

## CFの拡散シミュレーションプログラム（作成中）

```MATLAB
% パラメータ設定
sensor_width_px = 1600;
sensor_height_px = 1200;

pixel_size = 4.5e-3; % mm
focal_length = 35; % mm

cx = sensor_width_px / 2;
cy = sensor_height_px / 2;

% LEDの空間位置
led_pos = [0, 0, 1000]; % mm

led_diameter_mm = 5;
led_diameter_image_mm = (focal_length / led_pos(3)) * led_diameter_mm;
led_radius_px = (led_diameter_image_mm / 2) / pixel_size;

% カメラ内部パラメータによる投影（画像上の座標）
x_image_mm = focal_length * led_pos(1) / led_pos(3);
y_image_mm = focal_length * led_pos(2) / led_pos(3);

u = x_image_mm / pixel_size + cx;
v = y_image_mm / pixel_size + cy;

% センサ上でのmm位置に変換
x_proj = (u - cx) * pixel_size; % mm
y_proj = (v - cy) * pixel_size; % mm
z_proj = -focal_length; % ピンホールモデルではマイナス側

% IS平面のサイズ（実世界座標）
sensor_width_mm = sensor_width_px * pixel_size;
sensor_height_mm = sensor_height_px * pixel_size;

% IS面メッシュ（Z = -f）
[X_IS, Y_IS] = meshgrid( ...
linspace(-sensor_width_mm/2, sensor_width_mm/2, 10), ...
linspace(-sensor_height_mm/2, sensor_height_mm/2, 10));
Z_IS = ones(size(X_IS)) * (-focal_length);

%% ---
% 三次元描画
figure;
hold on; grid on; axis equal;
xlabel('X [mm]'); ylabel('Y [mm]'); zlabel('Z [mm]');
view(3);

% カメラ位置（原点）
plot3(0, 0, 0, 'ko', 'MarkerFaceColor', 'k');
text(0, 0, -10, 'Camera');

% IS平面（Z = -f）を表示
surf(X_IS, Y_IS, Z_IS, 'FaceAlpha', 0.2, 'EdgeColor', 'none', 'FaceColor', [0 0 1]);
text(0, 0, -focal_length + 10, 'IS Plane (Z = -f)');

% LED位置
plot3(led_pos(1), led_pos(2), led_pos(3), 'ro', 'MarkerFaceColor', 'r');
text(led_pos(1), led_pos(2), led_pos(3) + 20, 'LED');

% 視線（Camera → LED）
plot3([0 led_pos(1)], [0 led_pos(2)], [0 led_pos(3)], 'k--');

% 投影されたLED像の位置（IS面上）
plot3(x_proj, y_proj, z_proj, 'go', 'MarkerFaceColor', 'g');
text(x_proj + 2, y_proj + 2, z_proj, 'LED Image on IS');

% カメラ前面（仮想レンズ面）
rectangle_width = 10;
fill3([-1 1 1 -1]*rectangle_width, [1 1 -1 -1]*rectangle_width, [0 0 0 0], [0.5 0.5 0.5], 'FaceAlpha', 0.3);
title('3D Camera Model with IS Plane and LED Image');

% 拡散長（mm）
spread_len = 10;

% --- IS平面のX, Y範囲（mm）
x_min = -sensor_width_mm/2;
x_max = +sensor_width_mm/2;
y_min = -sensor_height_mm/2;
y_max = +sensor_height_mm/2;

% ±45度方向ベクトル（XY平面）
v1 = [1, 1] / sqrt(2); % +45°
v2 = [1, -1] / sqrt(2); % -45°

% 拡散線の中心（LED像位置）
p_center = [x_proj, y_proj];

% クロスラインをIS範囲内で切断
clip_line_on_rect = @(v) deal( ...
max(x_min, min(x_max, [p_center(1) - 1000*v(1), p_center(1) + 1000*v(1)])), ...
max(y_min, min(y_max, [p_center(2) - 1000*v(2), p_center(2) + 1000*v(2)])) ...
);

% +45°
[x1s, x1e] = clip_line_on_rect(v1);
[y1s, y1e] = clip_line_on_rect(v1);

% -45°
[x2s, x2e] = clip_line_on_rect(v2);
[y2s, y2e] = clip_line_on_rect(v2);

% Z座標はIS面上
z = z_proj;

% 3D線描画
plot3([x1s x1e], [y1s y1e], [z z], 'g-', 'LineWidth', 1.5);
plot3([x2s x2e], [y2s y2e], [z z], 'g-', 'LineWidth', 1.5);

%% ---
figure;

% LEDを表示（画像上）
image_frame = zeros(sensor_height_px, sensor_width_px); % 白黒画像
image_frame = insertShape(image_frame, 'FilledCircle', [u, v, led_radius_px], 'Color', 'white');

% 拡散線の長さ（pixel単位）
line_length = 100;

% 画像サイズ [px]
W = sensor_width_px;
H = sensor_height_px;

% 対角線方向に十分長く伸ばす
L = max(W, H) * 1.5;

% +45度線
x1 = u - L / sqrt(2);
y1 = v - L / sqrt(2);
x2 = u + L / sqrt(2);
y2 = v + L / sqrt(2);

% -45度線
x3 = u - L / sqrt(2);
y3 = v + L / sqrt(2);
x4 = u + L / sqrt(2);
y4 = v - L / sqrt(2);

% 拡散線とLEDを挿入（LEDは中央白丸）
image_frame = insertShape(image_frame, 'FilledCircle', [u, v, led_radius_px], 'Color', 'white');
image_frame = insertShape(image_frame, 'Line', [x1, y1, x2, y2], 'Color', 'white');
image_frame = insertShape(image_frame, 'Line', [x3, y3, x4, y4], 'Color', 'white');

% 表示
imshow(image_frame, []);
title('Simulated Image of 1cm LED on IS Plane');
```

スライダー付き(chatgpt作成)
```MATLAB
function crossfilter_simulation_gui()
    % IS / カメラのパラメータ
    sensor_width_px = 1600;
    sensor_height_px = 1200;
    pixel_size = 4.5e-3; % mm
    focal_length = 35;   % mm
    cx = sensor_width_px / 2;
    cy = sensor_height_px / 2;
    led_diameter_mm = 10;

    sensor_width_mm = sensor_width_px * pixel_size;
    sensor_height_mm = sensor_height_px * pixel_size;

    % GUI構成
    f = uifigure('Name', 'Cross-Filter LED Position Simulator');
    gl = uigridlayout(f, [2, 2]);
    ax3d = uiaxes(gl); % 3D表示
    ax3d.Layout.Row = 1; ax3d.Layout.Column = [1 2];
    view(ax3d, 3); axis(ax3d, 'equal'); grid(ax3d, 'on');
    xlabel(ax3d, 'X [mm]'); ylabel(ax3d, 'Y [mm]'); zlabel(ax3d, 'Z [mm]');

    % 2D画像表示
    ax2d = uiaxes(gl); ax2d.Layout.Row = 2; ax2d.Layout.Column = 1;
    title(ax2d, 'IS Plane Image');

    % パラメータスライダー
    sp = uipanel(gl, 'Title', 'LED Position [mm]');
    sp.Layout.Row = 2; sp.Layout.Column = 2;
    gl2 = uigridlayout(sp, [3, 2]);

    sliders = {};
    labels = {'X', 'Y', 'Z'};
    ranges = [-100 100; -100 100; 200 2000];

    for i = 1:3
        uilabel(gl2, 'Text', labels{i});
        sliders{i} = uislider(gl2, ...
            'Limits', ranges(i,:), ...
            'Value', [0, 0, 1000](i), ...
            'MajorTicks', ranges(i,1):diff(ranges(i,:))/2:ranges(i,2), ...
            'ValueChangedFcn', @(s, ~) redraw());
    end

    % 初回描画
    redraw();

    function redraw()
        % LED位置
        X = sliders{1}.Value;
        Y = sliders{2}.Value;
        Z = sliders{3}.Value;

        % 画像座標系変換
        x_img_mm = focal_length * X / Z;
        y_img_mm = focal_length * Y / Z;
        u = x_img_mm / pixel_size + cx;
        v = y_img_mm / pixel_size + cy;

        x_proj = (u - cx) * pixel_size;
        y_proj = (v - cy) * pixel_size;
        z_proj = -focal_length;

        % LEDサイズ
        led_diameter_image_mm = (focal_length / Z) * led_diameter_mm;
        led_radius_px = (led_diameter_image_mm / 2) / pixel_size;

        % 3D IS平面
        [X_IS, Y_IS] = meshgrid( ...
            linspace(-sensor_width_mm/2, sensor_width_mm/2, 10), ...
            linspace(-sensor_height_mm/2, sensor_height_mm/2, 10));
        Z_IS = ones(size(X_IS)) * z_proj;

        % 3D可視化
        cla(ax3d); hold(ax3d, 'on');
        surf(ax3d, X_IS, Y_IS, Z_IS, 'FaceAlpha', 0.1, 'EdgeColor', 'none', 'FaceColor', 'blue');
        plot3(ax3d, X, Y, Z, 'ro', 'MarkerFaceColor', 'r');
        plot3(ax3d, [0 X], [0 Y], [0 Z], 'k--');
        plot3(ax3d, x_proj, y_proj, z_proj, 'go', 'MarkerFaceColor', 'g');

        % クロスフィルタ方向（IS内に制限）
        v1 = [1 1] / sqrt(2);
        v2 = [1 -1] / sqrt(2);
        len = min(sensor_width_mm, sensor_height_mm);
        for v = {v1, v2}
            dir = v{1};
            p_start = [x_proj, y_proj] - len * dir;
            p_end = [x_proj, y_proj] + len * dir;
            p_start = limit_to_IS(p_start);
            p_end = limit_to_IS(p_end);
            plot3(ax3d, [p_start(1), p_end(1)], [p_start(2), p_end(2)], [z_proj, z_proj], 'g', 'LineWidth', 1.5);
        end
        title(ax3d, sprintf('LED = (%.1f, %.1f, %.1f) mm', X, Y, Z));
        hold(ax3d, 'off');

        % 画像（2D）
        frame = zeros(sensor_height_px, sensor_width_px);
        L = max(sensor_height_px, sensor_width_px) * 1.5;
        lines = [ ...
            u-L/sqrt(2), v-L/sqrt(2), u+L/sqrt(2), v+L/sqrt(2);  % +45°
            u-L/sqrt(2), v+L/sqrt(2), u+L/sqrt(2), v-v+L/sqrt(2)]; % -45°
        frame = insertShape(frame, 'FilledCircle', [u, v, led_radius_px], 'Color', 'white');
        frame = insertShape(frame, 'Line', lines, 'Color', 'white');
        imshow(frame, 'Parent', ax2d);
    end

    function p = limit_to_IS(p)
        p(1) = min(max(p(1), -sensor_width_mm/2), sensor_width_mm/2);
        p(2) = min(max(p(2), -sensor_height_mm/2), sensor_height_mm/2);
    end
end
```

`
## CFを用いた通信

- CFを十字に配置して通信する研究がある
- 複数LEDを用いたとき，水平方向の光が干渉して通信できない場合が考えられる
- CFを斜め方向に取り付けることで，拡散光が各行に1LEDあたり２点得られる．
- LED1側の拡散光が交差点しかない場合，LED2側の交差点でない拡散光から信号を受け取れる．

> [!todo]
> - [ ] 光の加算モデル　調べてみる

> [!question]+ 評価基準
> - LEDの個数 対 データレート
> 	- 従来手法では個数を増やすほど，データレートが低くなる
> 	- 提案手法では個数を増やしても，データーレートは変わらない
> 	- LEDの配置方法にもよる
> 		- 水平に配置したら → データレートは変わらない
> 		- 斜めに配置したら → データレート変わらな
> - 交差点から輝度を推定した場合のBER
> - 