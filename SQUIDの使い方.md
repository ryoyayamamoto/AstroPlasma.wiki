# SQUIDの使い方
大阪大学のスーパーコンピューターであるSQUIDの利用方法について解説します。  
なお、大抵のことは[公式ドキュメント](http://www.hpc.cmc.osaka-u.ac.jp/system/manual/squid-use/)に書いてあるので、まずはそちらを参照ください。

## SQUIDアカウントを入手したらまずやるべきこと
### 環境設定の読み込み
`.bashrc`に`module load BaseCPU/2021`と書き込んでください。これで使用するコンパイラ、ライブラリ、アプリケーション環境などをまとめて指定したことになっています。intelのコンパイラも`BaseCPU/2021`に入っています。

### hdf5のインストール
デフォルトのSQUIDではhdf5の環境がありませんので、自力でインストールする必要があります。

1. [HDF5公式ページ](https://www.hdfgroup.org/downloads/hdf5/source-code/)から`hdf5-1.12.2.tar`をダウンロード。
2. SQUIDサーバーにダウンロードしたtar.gzファイルをアップロード
3. `tar -zxvf hdf5-1.12.2.tar.gz`で展開。
4. 展開したフォルダに入って`CC=mpiicc CXX=mpiicpc ./configure --enable-parallel --prefix=/sqfs/home/u6b551/hdf5`を実行
5. `make clean`を実行
6. `make -j`を実行
7. `make install`を実行
8. .bashrcに以下を記述
```
HDF5_HOME=/sqfs/home/u6b551/hdf5
HDF5_LIB=$HDF5_HOME/lib/
HDF5_INC=$HDF5_HOME/include/
export PATH=$HDF5_HOME/bin/:$PATH
export PATH=$HDF5_HOME/lib/:$PATH
export LD_LIBRARY_PATH=$HDF5_LIB:$LD_LIBRARY_PATH
export CPATH=$CPATH:$HDF5_INC
export LIBRARY_PATH=$LIBRARY_PATH:$HDF5_LIB
```

## ジョブの入れ方
500コア並列計算する際の例
> #!/bin/bash  
> #------- qsub option -----------  
> #PBS -q SQUID            
> #PBS --group=K2208          
> #PBS -l elapstim_req=00:30:00  
> #PBS -b 7  
> #PBS -T intmpi  
> #------- Program execution -----------  
> module load BaseCPU/2021  
> NCORE=500  
> WORKDIR=/sqfs2/cmc/1/work/K2208/u6b550/test01/  
> INPUT=athinput.flare03  
> cd $WORKDIR  
> EXEC_COM=/sqfs2/cmc/1/home/u6b550/athena/bin/athena  
> mpirun -np $NCORE $EXEC_COM -i $INPUT > output-00.txt
  
`-b`で使用するノード数を指定します。1ノード76コアなので、500コア使いたいときは7ノードほど指定すれば十分です。また、`-T intmpi`でインテルMPIを並列計算に使うMPIとして使用できます。最後は`mpirun`で実行です。`1/home/(アカウント名)/`以下のディレクトリは10GBしか容量がないので、ここにはコードを置くにとどめ、アウトプットファイルは`1/work/K2208/（アカウント名）/`以下のフォルダに出力すること。

## ポイントについて
SQUIDはXC50と違い、アカウントごとに使えるノード数に限界が定められているわけではなく、すべてのユーザーが上限量までノードを使用することができます。上限ノードは[こちら](http://www.hpc.cmc.osaka-u.ac.jp/system/manual/squid-use/jobclass/)に書かれていますが、例えばSQUIDキューにジョブを投げる場合は512ノード（×76コア）の計算資源まで使えます。その代わり、SQUIDでは申請課題ごとに「ポイント」が割り当てられ、計算資源を使うたびにポイントが消費されます。消費するポイントは[こちら](http://www.hpc.cmc.osaka-u.ac.jp/system/manual/point/)に書かれていますが、例えば季節係数を1として汎用CPUノート群で10ノードを使用する計算を24時間行った場合、約36ポイントを消費します。  
  
残りのポイント数を調べるときは、`usage_view`コマンドで確認できます。このポイントは個人あたりではなく、グループで共通なので気を付けてください。ちなみに高棹グループには最初47968ポイントありました。

山本くんがポイントを管理するスプレッドシートを作成してくれました。[こちら](https://docs.google.com/spreadsheets/d/1efg4Xlnr70MPeA5f1oTXulrHcH7sNYAJV_uDwavTCRk/edit#gid=0)
