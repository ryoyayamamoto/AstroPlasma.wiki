# VisIt Python scripting
Python scriptによるVisItでの可視化。参考：[VisIt公式マニュアル](https://visit-sphinx-github-user-manual.readthedocs.io/en/develop/index.html)。

## 動かし方
スクリプトファイルを用意したら、ターミナルにて以下を実行。
```
visit -nowin -cli -s file.py
```

* -nowin ：VisItがウィンドウを表示せずに実行される
* -cli：VisItがコマンドラインインターフェース (CLI) モードで実行される
* -s : スクリプトファイル指定

## ファイルの説明
 athena_st/athena_master/python-devブランチの、vis/python/visit というディレクトリにサンプルファイルが置いてあります。
 ここではこれらのファイルの中身をメモしておきます。

# ライブラリ
* annotation.py : 軸設定や色、凡例表示、MHD変数設定など。
軸ラベルやタイトル、user名やdata名の表示設定。dimision=2or3. 
  * pseudocolor(PseudocolorAtts, colortable, scale) :　カラーバーの設定。colortableはDefault, gray, magma, viridisなど自由に設定。
scale = Linear or Log or Skew
  * custom_legend(plotName, title) :　カラーバーのタイトルカスタム。title=タイトル名 を記入。
  * object_text(text, x, y)：文字オブジェクトの挿入。(x, y)は挿入位置。
  * object_timeslider() ：　タイムスライダーの挿入。
  * expressions(dimension)：athena/vis/visit/athdf_MHD_primitive.xmlによる磁場・速度ベクトル設定

* function.py：磁力線描画, volume rendering の設定など
  * 関数一覧
    * pseudocolor(PseudocolorAtts, colortable, scale)：磁力線の色をここで設定。
    * integral_curve(IntegralCurveAtts, pointList)：磁力線描画。メインファイルで読み込んだpointList配列データから生成。pointListは自分で用意します。
    * view2d()：2次元用。表示画像のスケール調整。
    * view3d()：3次元用。表示アングルの設定。
    * volume(VolumeAtts)：volume renderingの設定。

# メインスクリプトの例
test.pyがVisItの基本描画スクリプトです。path設定、 データファイル、pointListファイルを用意すれば動くようになっています。

## ライブラリについて：自分で他の設定を追加したい場合
* VisItのGUIで、Control → Command ウインドウを開き、Recordボタンを押す
* プロット描画などの操作をした後でウインドウ内のStopボタンを押すと、行った操作のpython scriptが表示される。それをpython fileにコピー。
* ただしobject追加(Timesliderやtext,logoなど)に関してはscriptが表示されないが、visit.CreateAnnotationObject()で追加できる。詳しくはannotation.pyのobject_text, object_timeslider関数またはを[公式tutorial](https://visit-sphinx-github-user-manual.readthedocs.io/en/develop/python_scripting/quickrecipes.html?highlight=.CreateAnnotationObject#adding-a-banner)を参照。


## 並列化・Volume renderingについて
* VisItは並列化できる。以下は並列度４で実行する例。
```
visit -nowin -cli -np 4 -s file.py
```
特にvolume renderingするときは速くなるので有用。
* volume renderingのRay castingはOSPRayが最適らしい(描画が早く、かつ滑らかにかける)。
* Ray casting: compostingは一番滑らかに描けるが、描画がかなり遅いとのこと。
* Ray casting:SLIVR は並列化時に領域境界で不連続面が生じることがあるためあまり良くない。