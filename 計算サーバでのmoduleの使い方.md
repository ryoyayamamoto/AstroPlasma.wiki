# 計算サーバについて
詳細は[この利用の手引き](https://www.cfca.nao.ac.jp/content/%E8%A8%88%E7%AE%97%E3%82%B5%E3%83%BC%E3%83%90%E5%88%A9%E7%94%A8%E6%89%8B%E5%BC%95%E3%81%8D)
を参考。
計算サーバは基本的に大型な並列計算などの「重い処理」のjobを流すことではなく、基本的に1-2コアでやるような処理を大量に行うことに特化している。解析サーバとの違いは知らんが、ストレージがたっぷりある (確か合計で40TBくらい)。
申請も必要。

# moduleのloading
moduleを使うためには、XC50と同様~/.bashrcなどに

```
module load **
```

などとする必要があるが、jobを投げるときにもう一工夫必要で、jobのシェルスクリプトにも

```
source /usr/share/Modules/init/sh
module load anaconda intel
```
と書き加えなければならない。そしてhdf5を使用するためには、anacondaに入ってあるlibraryにpathを通さないといけないので最終的にjobスクリプトは

```
#! /bin/sh
#PBS -r y
#PBS -m abe
#PBS -q mid
#PBS -o log.out
#PBS -e log.err
#PBS -N slim30
#PBS -M ryoya@astro-osaka.jp

# Go to this job's working directory
cd $PBS_O_WORKDIR

# import module
source /usr/share/Modules/init/sh
module load anaconda gcc

export HDF5_HOME=/opt/local/Anaconda/anaconda3
export PATH=/opt/local/Anaconda/anaconda3/include:$PATH
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/opt/local/Anaconda/anaconda3/lib
export CPATH=/opt/local/Anaconda/anaconda3/include:$CPATH
export LIBRARY_PATH=/opt/local/Anaconda/anaconda3/lib:$LIBRARY_PATH

# Run your executable
./athena -i athinput.fluxtrans > log
python /mwork0/yamamotory/python_fluxtrans/FluxtransPsiAnimation.py fluxtrans_slim30 > log_psi
python /mwork0/yamamotory/python_fluxtrans/Fluxtrans1DAnimation.py fluxtrans_slim30 > log_1D
```

このようになる。
これは、athenaを実行した後、pythonで可視化するためのjob.shの一例。
もしかしたら、exportでもう少しさぼれる部分があるかもしれないが、とりあえずこれで確実に動く。

要するに、pbsのworking directoryに移動すると、~/.bashrcとかで環境を整えたやつが全く反映されなくて、working directoryに移動したときに逐一pathを通す必要があるということだ。

これは、user間でshareできるモジュールについてのスクリプトだが、自分でmoduleをダウンロードしたとしても同様の処理が必要だと思われる。