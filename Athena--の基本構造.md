# Athena++の基本構造
Athena++とは、磁気流体方程式を近似リーマン解法とConstrained Transport法を合わせて解くC++によるプログラムである。基本的な使い方は[公式ドキュメント](https://github.com/PrincetonUniversity/athena/wiki)や[富田さんによるチュートリアル](https://www.astr.tohoku.ac.jp/~tomida/athena/tutorial.html)を参照してほしい。このページは、Athena++の使い方ではなく、Athena++の内部構造を理解することを目的としたドキュメントである。

## Athena++がやることリスト
Athena++は以下の方程式系を解くプログラムである。
![](https://github.com/kennmasa28/AstroPlasma/blob/main/fig/beq.PNG)
今表示してある方程式には粘性項や熱伝導項、磁気拡散項などは入っていないが、もちろんAthena++では設定次第でこれらの項を取り入れた計算もできる。

この方程式系を解くために、Athena++は以下のことをする。

### 1.インプットファイルの読み込み
Athena++は`athinpu.hogehoge`というファイルを読み込んで計算がスタートする。このインプットファイルを読み込むのはinputsフォルダに入っているプログラムが担当する。

### 2.メッシュ構造の決定
Athena++は有限体積法による計算を行うので、まず空間を有限個のメッシュに分割する必要がある。デフォルトではデカルト座標で一様にメッシュを分けるだけだが、球座標にしたり、SMRやAMRを使って非一様なメッシュ構造を作ることもできる。メッシュ構造に関する一連の命令を記述したファイルはcoordinateフォルダやmeshフォルダに入っている。

### 3.初期条件の決定
初期条件を記述しなければシミュレーションは始まらない。pgenフォルダの中にあるプログラムファイル（以下pgenファイルと呼ぶ）には全て`void MeshBlock::ProblemGenerator(ParameterInput *pin)`という関数があるが、この中に各物理量の初期値を記述しておく。Athena++を改造しない場合でも、pgenファイルだけは自分で記述する必要がある。

### 4.フラックスの計算
上の式でいうFの値を計算する。Fの値は近似リーマン解法によって求めるが、デフォルトではHLLDになっている。近似リーマン解法によってFを求める過程は、hydroフォルダに入っている一連のプログラムによって行われる。近似リーマン解法では各セル境界ごとに左状態ULと右状態URを定義する必要があるが、セル中心のUの値からどうやってセル境界の値を決めるかというのをreconstructionという。これはreconstructフォルダに入っているプログラムが担当する。

### 5.ソース項の計算
上の式でいうSの値を計算する。重力項など保存形式で書けない項は、保存形式のFを計算し終わったあとに、pgenファイルのUserWorkInLoop関数内でパラメータを増減させることで取り入れる。

### 6.境界の計算
計算領域の境界だけは物理で決めることができず、プログラム側で値を入れなければならない。デフォルトでは周期境界、反射境界、アウトフロー境界などが使用でき、bvalsフォルダに入っているプログラムが境界での操作を担当する。自分オリジナルの境界条件を使用したい場合は、pgenファイルに境界条件を記述しなければならない。

### 7.アウトプット
計算結果をデータ出力する。データのアウトプットはoutputフォルダに入っているプログラムが担当する。


## タスクリスト
前節で羅列した仕事のうち、4,5,6に関わる部分はTaskListと呼ばれるクラスによって管理されている。task_list/time_integrator.cppというプログラムで全てのタスクは定義され、全ての仕事には「～が完了したらこのタスクを開始する」のようなタスク開始条件が決められている。

## 全体の統括と制御
Athena++の中心となるプログラムは`main.cpp`である。プログラムを開始すると`main.cpp`の中の`main`関数から命令の実行が始まる。main.cppの中でも特に重要なパートをいくつか紹介する。
```
ptlist = new TimeIntegratorTaskList(pinput, pmesh);
```
```
pmesh->Initialize(res_flag, pinput);
```
```
 while ((pmesh->time < pmesh->tlim) &&
         (pmesh->nlim < 0 || pmesh->ncycle < pmesh->nlim)) {
...
}
```
```
for (int stage=1; stage<=ptlist->nstages; ++stage) {
      ptlist->DoTaskListOneStage(pmesh, stage);
...
}
```