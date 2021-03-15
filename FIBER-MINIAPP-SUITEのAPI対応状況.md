## 全アプリ共通の注意
ビルドをやり直す際に`make clean`を行うが、これだけでは'＊.s'ファイルが残ってしまい、これが問題になる場合がある。
そのため、再ビルドの際には以下のコマンドも実行しておく。
```
find . -name ¥*.s -exec rm {} ¥;
```

## CCS-QCD
|      | Coarray版のコンパイル | Coarray版の実行 | API版の実装 | API版の実行 | Coarray版とAPI版の結果の一致 |
|------|--------------------|----------------|------------|-----------|---------------------------|
|富岳   | ○                  | ○(CLASS1)      |            |           |                           |
|x86_64| ○                  | ○(CLASS1)      | ○          | ○         | 両者ともPASS                |

x86_64/gcc/openmpiでの実行時、ulimit -s unlimitedが必要。
```
ulimit -s unlimited
./ccs_qcd_solver_bench_class1 1 0.124d0 1.0d0 1.d-13
```

x86_64で、ビルド・実行できたのは{gcc@4.8.5, openmpi@2.1.1}の組み合わせ。{gcc@9.2.0, openmpi@3.1.6}の組み合わせでは
`Sum[Log[Det[F[n]]],n]`の値にNaNが現れて、計算が異常終了する。

富岳では2020fujitsuブランチをチェックアウト後、srcディレクトリで`make MAKE_INC=make.xmp_Fugaku.inc CLASS=1`でビルド。

尚、富岳での実行ではma_profルーチン内でSegumentation Faultが発生したため、`src/ma_prof/src/maprof_yaml.c`内で
strdup()を実行している部分にNULLチェックの修正を加えた。

## NICAM-DC-MINI
|      | Coarray版のコンパイル | Coarray版の実行 | API版の実装 | API版の実行 | Coarray版とAPI版の結果の一致 |
|------|--------------------|----------------|------------|-----------|---------------------------|
|富岳   | ○                  | ○(jablonowski) | ○          | ○         |                           |
|x86_64| ○                  | ×(jablonowski) |            |           |                           |

富岳でCoarray版の実行に成功。
富岳では2020fujitsuブランチをチェックアウト後、srcディレクトリで
```
export NICAM_SYS=Fugaku-xmp
make
```
実行は、test/case/jablonowskディレクトリで
```
make
make jobshell
```
を実行すると`gl05rl00z80pe10`みたいな作業ディレクトリが作られるので、そこに移動して、
```
pjsub run.sh
```

x86_64/gcc/openmpiではビルドはできたが、実行時に以下のエラーが発生する。
```
 ##### start  setup     #####
 *** An error occurred in MPI_Put
 *** reported by process [140566324641793,2]
 *** on win
 *** MPI_ERR_DISP: invalid displacement
 *** MPI_ERRORS_ARE_FATAL (processes in this win will now abort,
 ***    and potentially your MPI job)
```

xmp-apiは、x86_64ではexport NICAM_SYS=Linux64-gnu-ompi-xmpAPIでビルドし、
実行時にはXMP_ONESIDED_HEAP_SIZE=28192Mを指定する。

## MODYLAS-MINI
|      | Coarray版のコンパイル | Coarray版の実行 | API版の実装 | API版の実行 | Coarray版とAPI版の結果の一致 |
|------|--------------------|----------------|------------|-----------|---------------------------|
|富岳   | ○                  | ○(test)        |            |           |                           |
|x86_64| ○                  | ○(test)        |            |           |                           |

`mpirun -x XMP_ONESIDED_HEAP_SIZE=256M -np 8 ../src/modylas_mini ./wat111`

富岳の場合、ビルドは2020fujitsuブランチをチェックアウトしてから、srcディレクトリで
```
cp make_setting.xmp_fugaku make_setting
make
```
尚、富岳での実行ではma_profルーチン内でSegumentation Faultが発生したため、`src/ma_prof/src/maprof_yaml.c`内で
strdup()を実行している部分にNULLチェックの修正を加えた。

富岳での実行は、testで`pjsub --interact --sparam "wait-time=600" go_fugaku.sh`を実行。

## NTChem-MINI
|      | Coarray版のコンパイル | Coarray版の実行 | API版の実装 | API版の実行 | Coarray版とAPI版の結果の一致 |
|------|--------------------|----------------|------------|-----------|---------------------------|
|富岳   | ○                  | ○(c6h6)        |            |           |                           |
|x86_64| ○                  | ○(c6h6)        | ○          | ○         |                           |

富岳では、```BLAS=, LAPACK=, ATLAS=-SSL2BLAMP```でconfigureし、makeで以下のエラーが発生。
```
"mpif-sizeof.h", line 226: 'real16' is not found in module 'iso_fortran_env'
```
このエラーは、`xcodeml-tools/F-FrontEnd/src/fincludes/iso_fortran_env.f90`を[理研より提供されたファイル](理研提供のiso_fortran_env.f90)に置き換え、
omni-compilerを再インストールすることで解消する。

富岳でのビルドは、2020fujitsuブランチをcheckoutし、`platforms/config_mine.xmp_Fugaku`を`config_mine`にコピーして実行、
その後make。実行はtests/c6h6に移動して、`pjsub Fugaku.sh`を実行。

x86_64でのビルドは、まずOpenBLASのインストールから。spackを使うなら`spack install openblas%gcc@4.8.5`。インストールできたら`spack load openblas%gcc@4.8.5`を実行しておく。
続いて、NTCHEM-MINIディレクトリで
```
cp platforms/config_mine.xmp_gfortran_spack config_mine
./config_mine
```
を実行した後、`vi ./config/makeconfig`して、以下の行を追加する。
```
MPIHOME=OpenMPIのインストールディレクトリ
```
OpenMPI-2.1.1をspackで入れている場合は、以下の行になる。
```
MPIHOME=`spack location -i openmpi@2.1.1`
```
この後、srcディレクトリでmakeを実行する。

testsの実行は、tests/c6h6ディレクトリで`GCC_PC.sh`を実行。

## FFB-MINI
|      | Coarray版のコンパイル | Coarray版の実行 | API版の実装 | API版の実行 | Coarray版とAPI版の結果の一致 |
|------|--------------------|----------------|------------|-----------|---------------------------|
|富岳   | ○                  | ○(test)        |            |           |                           |
|x86_64| ○                  | ○(test)        |            |           |                           |

実行時に、`export XMP_ONESIDED_HEAP_SIZE=8192M`の設定が必要。コマンドラインからMPI実行する場合は、以下のように実行。
```
mpirun -x XMP_ONESIDED_HEAP_SIZE=8192M -np 8 ../bin/ffb_mini 2 2 2 46
```

富岳の場合、ビルドは2020fujitsuブランチをチェックアウトしてから、srcディレクトリで
```
cp make_setting.xmp_fugaku make_setting
make
```
尚、富岳での実行ではma_profルーチン内でSegumentation Faultが発生したため、`src/ma_prof/src/maprof_yaml.c`内で
strdup()を実行している部分にNULLチェックの修正を加えた。

富岳での実行は、testsディレクトリで以下を実行。
```
pjsub --interact --sparam "wait-time=600" ./go_fugaku.sh
```



