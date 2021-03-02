## CCS-QCD
|      | Coarray版のコンパイル | Coarray版の実行 | API版の実装 | API版の実行 | Coarray版とAPI版の結果の一致 |
|------|--------------------|----------------|------------|-----------|---------------------------|
|x86_64| ○                  | ○(CLASS1)      |            |           |                           |

x86_64/gcc/openmpiでの実行時、ulimit -s unlimitedが必要。

x86_64で、ビルド・実行できたのは{gcc@4.8.5, openmpi@2.1.1}の組み合わせ。{gcc@9.2.0, openmpi@3.1.6}の組み合わせでは
`Sum[Log[Det[F[n]]],n]`の値にNaNが現れて、計算が異常終了する。

## NICAM-DC-MINI
|      | Coarray版のコンパイル | Coarray版の実行 | API版の実装 | API版の実行 | Coarray版とAPI版の結果の一致 |
|------|--------------------|----------------|------------|-----------|---------------------------|
|富岳   | ○                  | ○(jablonowski) |            |           |                           |
|x86_64| ○                  | ×(jablonowski) |            |           |                           |

富岳でCoarray版の実行に成功。x86_64/gcc/openmpiでは以下のエラー。

```
 ##### start  setup     #####
 *** An error occurred in MPI_Put
 *** reported by process [140566324641793,2]
 *** on win
 *** MPI_ERR_DISP: invalid displacement
 *** MPI_ERRORS_ARE_FATAL (processes in this win will now abort,
 ***    and potentially your MPI job)
```

## MODYLAS-MINI
|      | Coarray版のコンパイル | Coarray版の実行 | API版の実装 | API版の実行 | Coarray版とAPI版の結果の一致 |
|------|--------------------|----------------|------------|-----------|---------------------------|
|x86_64| ○                  | ○(test)        |            |           |                           |

`mpirun -x XMP_ONESIDED_HEAP_SIZE=256M -np 8 ../src/modylas_mini ./wat111`

## NTChem-MINI
|      | Coarray版のコンパイル | Coarray版の実行 | API版の実装 | API版の実行 | Coarray版とAPI版の結果の一致 |
|------|--------------------|----------------|------------|-----------|---------------------------|
|富岳   | ○                  | ○(c6h6)        |            |           |                           |
|x86_64|                    |                |            |           |                           |

富岳では、```BLAS=, LAPACK=, ATLAS=-SSL2BLAMP```でconfigureし、makeで以下のエラーが発生。
```
"mpif-sizeof.h", line 226: 'real16' is not found in module 'iso_fortran_env'
```
このエラーは、`xcodeml-tools/F-FrontEnd/src/fincludes/iso_fortran_env.f90`を[理研より提供されたファイル](理研提供のiso_fortran_env.f90)に置き換え、
omni-compilerを再インストールすることで解消する。

## FFB-MINI
|      | Coarray版のコンパイル | Coarray版の実行 | API版の実装 | API版の実行 | Coarray版とAPI版の結果の一致 |
|------|--------------------|----------------|------------|-----------|---------------------------|
|x86_64| ○                  | ○(test)        |            |           |                           |

`mpirun -x XMP_ONESIDED_HEAP_SIZE=8192M -np 8 ../bin/ffb_mini 2 2 2 46`
