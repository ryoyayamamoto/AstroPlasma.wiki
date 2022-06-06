# ytの使い方
ここでは宇宙物理シミュレーションの可視化に特化したPythonモジュールである、ytの使い方について解説します。ytの公式ドキュメントは[こちら](https://yt-project.org/)。

## 二次元スライス
### 可視化の基本
簡単な二次元スライス画像を表示するコード。
```
import yt

units_override = {
    "length_unit": (3000, "km"),
    "time_unit": (17.6, "s"),
    "mass_unit": (4.29e10, "g"),
}

ds = yt.load("test18/3d_data/flare03.out7.00012.athdf", units_override=units_override)
slc = yt.SlicePlot(ds, "z", ("gas", "density"))
slc.set_cmap(("gas", "density"), "gist_heat")
slc.set_log("density", True)
slc.set_axes_unit("km")
slc.set_unit(("gas", "density"),"g/cm**3")
slc.set_zlim(("gas", "density"), 1e-16, 1e-14)
slc.save('test18_imyt.png')
```


今、柴田の三次元フレアのシミュレーションデータを読み込ませています。結果は以下の通り。
![](https://github.com/kennmasa28/AstroPlasma/blob/main/fig/test18_imyt.png)

* `yt.load`でathdfデータを読み込むのですが、何も座標系を指定しない場合はカーテシアンになります。別の座標系を使う場合は、引数にgeometry_override="polar"等を加えてください。
* yt.loadの引数`units_override`にて、シミュレーションユニットと実際の物理量の変換を教えてあげることができます。
* `slc = yt.SlicePlot(ds, "z", ("gas", "density"))`で2Dスライスを作ります。"z"はz軸で切った平面を表示しろという意味です。今、密度を指定しているので`("gas","density")`を指定していますが、他の物理量を指定する際は[こちら](https://yt-project.org/doc/quickstart/data_inspection.html)を参照してください。
* `slc.set_log("density", True)`でログスケールにします。
* `slc.set_axes_unit("km")`で軸の単位を指定できるとのことですが、なぜかシミュレーションユニットのままです。これはまだ未解決。
* `slc.set_unit(("gas", "density"),"g/cm**3")`でカラーマップの単位を指定できます。"g/cm**3"の他にも"Msun/pc**2"のような指定もできます。
* `slc.set_zlim(("gas", "density"), 1e-16, 1e-14)`でカラーマップの上限値・下限値を指定します。おそらくシミュレーションユニットではなく実際の物理量で指定
* `slc.save('test18_imyt.png')`でセーブ

### 表示領域を変えるには
シミュレーション領域の一部を表示したいときは

`slc = yt.SlicePlot(ds, "z", ("gas", "density"), width=((30000, "km"),(30000,"km")))`

のように、SlicePlotのx,yの範囲を

