# polar_to_cartとは
高棹さんのplotlib.pyに入っている関数の一つ。
極座標で書かれたデータをデカルト座標$$(x,y)$$ (円筒座標$$(R,z)$$) に補間を使って書き換える関数。

[scipy.interpolateとは](https://qiita.com/maskot1977/items/913ef108ff1e2ba5b63f)

[interpolateの使い方の具体例](https://qiita.com/warper/items/507906a2147134bb1dc1)

[球座標からデカルト座標に変換する例](https://stackoverflow.com/questions/2164570/reprojecting-polar-to-cartesian-grid)

# ghost cellまで含んだ補間ができるplolar_to_cart
[コードはこちら](https://drive.google.com/drive/folders/1LNjzgxoWBXfkUD2xuW-wwC0nKExRmeoI?usp=sharing)
plotlib.pyに新たに加えた関数：
> make_x1_with_ghost : ゴーストセル入りのx1方向の座標の配列を返す。<br>
> make_x2_with_ghost : ゴーストセル入りのx2方向の座標の配列を返す。<br>
> make_quan_with_ghost : ゴーストセル入りの物理量のr-thetaの配列を返す。primだけ対応。<br>
> polarplot_rt_with_ghost : しかるべき変数を入れたらゴーストセル入りの結果をプロットしてくれる。<br>

その他使い方はファイルを参照してください。

# なぜghost cellが必要なのか
具体例
![](https://github.com/kennmasa28/AstroPlasma/blob/main/fig/Imagepsi0000.png)
これは僕の計算をplotlib.polar_to_cartで可視化した例の一つである。
box sizeは$$[1.0, 200] \times [0,\pi]$$の範囲。
しかし図を見ると、極付近で磁場がなぜかはげてるし、rの外側境界付近でも磁場がはげてる。
これは、athenaで出力したhdf5のデータに計算領域内にcell centerで定義したベクトルポテンシャルのデータしか入っていないので、境界付近のデータが補間できず、ghost cellの情報が必要である。
しかし、athena_read.pyでhdf5のデータを読み込もうとすると、
「non-uniformのグリッドを使った場合はghost cellを含んだデータは出せません」と怒られる。
したがって、ポストプロセスでghost cellを含んだデータを用意する必要がある。


# その他
以下、僕のメモ付きのpolar_to_cart
```python
def polar_to_cart(polar_data, theta, radius, x, y, **kwargs):
    from scipy import signal, interpolate
    # what is interpolate : https://qiita.com/maskot1977/items/913ef108ff1e2ba5b63f
    # pythonにはいろんな補間法が搭載されていてる
    # 例えば線形補間を使いたければ
    # fitted_curve = interpolate.interp1d(x, y)
    # yにはデータが、xには座標が入る、　これを二次元でやらないといけないのか。。。
    from scipy.ndimage.interpolation import map_coordinates as mp
    # what is interpolate : https://qiita.com/warper/items/507906a2147134bb1dc1 or https://docs.scipy.org/doc/scipy-0.14.0/reference/generated/scipy.ndimage.interpolation.map_coordinates.html
    # 補間によって配列を新しい座標にマップしてくれる
    # cart_data = mp(polar_data_ori.T, coords, order=order, mode=mode, cval=np.nan)
    # 例えば、こんな使い方をしている
    # polar_data_oriを反転させて、新しい座標coordに突っ込んでるのか。

    if polar_data.ndim != 2:
        raise AthenaError('Wrong data dimension')

    flag_ghost = kwargs.get("flag_ghost", 0)

    ## Estimate the maximum radius which the mapped data should cover
    xmax = x.max(); ymax = y.max() # x, y は円筒座標系の場合,R,zに対応する。その最大値と最小値を引っ張ってきているのだろう。
    rmax = 1.05 * np.sqrt(xmax**2 + ymax**2) # ここで、1.05をかけているのはなぜだろう。rmaxを余裕を持って定義するためかな。

    ## Extract the data
    ii = np.max(np.where(radius < rmax)) # radiusはrvに対応する。
    # what is np.where() : https://note.nkmk.me/python-numpy-where/
    # ここの処理は、radius < rmax　になるような最大のindexを返すようにしているのか。
    # だから、rmaxを余裕をもって定義している

    radius1 = radius[0:ii+1] 

    # 使うradiusのデータを新ためて決めている。xmax, ymaxの大きさによって必要なradiusのデータ範囲が変化するからだ。
    # ghost cellを含める場合はこの部分を修正する必要がある。
    # ghost cellを入れたデータを使う場合は, radiusをinputする段階でghost cellを含んだ座標を入れる必要がある。
    # ghostを入れるflagを設定して、x1ratもinputできるようにしたい。
    #print_eq("len(Q)",len(polar_data[:,ng:ii+1]))
    
    polar_data1 = polar_data[:,:ii+1] 

    # 使うpolardataの数もradius1の範囲に応じて変更する
    # この時polardataもghost cellを含んだものを設定しなければならない。
    # 境界条件の関数を使ってこのpolar_to_cartの中で計算するか、あらかじめghost cellを含めたデータをinputするか
    # ghost cellを含めるにしても、必要なのはiu, jl, ju の外側だけで十分だろう。
    # 内側はさすがに必要ないと思うし、面倒くさい。めっちゃ。


    nr = len(radius1) ## Note!
    nt = len(theta)
    # radius1とthetaのデータ数を取得する
    # この前に、thetaもghost cellを含めるなら、それをきちんと含んだ形のものを取得しなけらばならない.
    # これも同様にghost cellを含めるかどうかのフラグを立ててここで設定する必要がある

    theta = 180./np.pi * theta 
    # thetaをラジアンから度数法に変換する。

    polar_data_work = polar_data1.copy()
    polar_data_ori  = polar_data1.copy()
    # what is .copy() : https://techacademy.jp/magazine/18988
    # たぶんごちゃごちゃいじるデータをpolar_data_work
    # オリジナルのデータをpolar_data_oriとしている。
    # それをコピーして今後の計算に使う。

    # Interpolate data to a uniform mesh (for radius)
    fac_nr = kwargs.get('fac_nr',2.) # default: twice larger than the original mesh number
    nr_new = kwargs.get('nr_new',int(fac_nr*nr)) 
    # ここではnr_newという値をそのまま入れるか、fac_nr*nrという値を使うかどうかを決めるところで、fac_nrを指定してもいい
    # ここはいじる必要はなさそう
    # *args, **kwargs : https://freeheroblog.com/args-kwargs/
    # それぞれ読み方はアーグス、ケーダブルアーグスで意味は、どっちも可変長引数
    # *args = 複数の引数をタプルとして受け取る
    # **kwargs = 複数のキーワード引数を辞書型オブジェクトをとして受け取る

    #print('R GRID # for interpolation: ',nr_new)
    radius_step = (radius1.max()-radius1.min()) / float(nr_new-1)
    # radius stepは新しい刻み幅だな。nr_new-1個で刻んだ。
    nr_new = nr_new + int(radius1.min() // radius_step) # additional mesh for inner hole (if exists)
    # //はmodを計算できる。
    # だから、内側で足りない分があればここで修正することができる。まぁ、r内側のghost cellを含まなければ問題ないだろう。

    radius_new = radius_step * np.arange(nr_new) # Start from the origin in either case!
    # 新しく刻んだやつで新しい座標を作る
    # これをする意味はnonuniformのメッシュを用いて場合、drの幅が一定ではない。
    # したがって、刻み幅が一定な新しいデータを用いる必要がある。
    polar_data_work = np.zeros((nt,nr_new))
    # polar_data_workをここでなぜか初期化している。nt, nr_newを使って、

    # ここで、j 方向のそれぞれについて、r方向の補間をしている
    for j in np.arange(nt):
        pol1d = polar_data_ori[j,:] # j方向のr成分を入れてる
        pol1d_intp = interpolate.interp1d(radius1,pol1d \
                                          ,bounds_error=False) # linear interpolation
        polar_data_work[j,:] = pol1d_intp(radius_new) # radius_newという座標に補間したいので、radius_newを代入
    polar_data_ori = polar_data_work.copy() # polar_data_oriにコピー


    # 以下、やってることはradiusと一緒
    # しかし、jl, juの外側のghost cellを用いる場合は,コメントアウトしてるほうを使う必要がある??
    # Interpolate data to a uniform mesh (for theta)
    nt_new = kwargs.get('nt_new',200)
    #print('THETA GRID # for interpolation: ',nt_new)
    theta_step = (theta.max()-theta.min()) / float(nt_new-1)
    #nt_new = nt_new + int(theta.min() // theta_step)
    #theta_new = theta_step * np.arange(nt_new) 
    theta_step = 180. / float(nt_new-1)
    theta_new  = theta_step * np.arange(nt_new)
    polar_data_work = np.zeros((nt_new,nr_new))
    for i in np.arange(nr_new):
        pol1d = polar_data_ori[:,i]
        pol1d_intp = interpolate.interp1d(theta,pol1d \
                                          ,bounds_error=False) # linear interpolation
        polar_data_work[:,i] = pol1d_intp(theta_new)
    polar_data_ori = polar_data_work.copy()



    # "x" and "y" are numpy arrays with the desired cartesian coordinates
    # we make a meshgrid with them
    X, Y = np.meshgrid(x, y)

    # Now that we have the X and Y coordinates of each point in the output plane
    # we can calculate their corresponding theta and range
    #    Tc = np.degrees(np.arctan2(Y, X)).ravel()
    Tc = np.degrees(np.arctan2(X, Y)).ravel()
    Rc = (np.sqrt(X**2 + Y**2)).ravel()
    # what is ravel() : https://techacademy.jp/magazine/18935
    # 要は二次元のデータを一次元に直してくれる。

    # Negative angles are corrected
    Tc[Tc < 0.] = 360. + Tc[Tc < 0.] # おお、theta < 0はここで修正してくれる
    #　この段階ではTc, Rcにはghostセルの情報は入っていないはず。

    # Using the known theta and range steps, the coordinates are mapped to
    # those of the data grid
    Tc = Tc / theta_step
    Rc = Rc / radius_step
    # このステップにはghost cellも入れたステップが入るはず。
    # ここに修正が必要かどうかはやってみないとわからない。。。

    # An array of polar coordinates is created stacking the previous arrays
    coords = np.vstack((Rc, Tc))
    # To avoid holes in the 360 deg - 0 deg boundary, the last column of the data
    # copied in the begining
    polar_data_ori = np.vstack((polar_data_ori, polar_data_ori[-1,:]))

    # The data is mapped to the new coordinates
    # Values outside range are substituted with nans
    order = kwargs.get('order',1)
    #order = 1 # order = 2 leads to NAN (I dont know the reason)
    #order = 0 # order = 2 leads to NAN (I dont know the reason)
    mode = kwargs.get('mode','constant')
    cart_data = mp(polar_data_ori.T, coords, order=order, mode=mode, cval=np.nan)

    # The data is reshaped and returned
    return(cart_data.reshape(len(y), len(x)))
```