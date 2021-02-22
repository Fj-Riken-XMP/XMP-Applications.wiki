## CCS-QCD
| Coarray版のコンパイル | Coarray版の実行 | API版の実装 | API版の実行 | Coarray版とAPI版の結果の一致 |
|--------------------|----------------|------------|-----------|---------------------------|
| ○                  | ○(CLASS1)      |            |           |                           |

## NICAM-DC-MINI
| Coarray版のコンパイル | Coarray版の実行 | API版の実装 | API版の実行 | Coarray版とAPI版の結果の一致 |
|--------------------|----------------|------------|-----------|---------------------------|
| ○                  | ○(jablonowski) |            |           |                           |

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
| Coarray版のコンパイル | Coarray版の実行 | API版の実装 | API版の実行 | Coarray版とAPI版の結果の一致 |
|--------------------|----------------|------------|-----------|---------------------------|
| ○                  | ○(test)        |            |           |                           |

`mpirun -x XMP_ONSIDED_HEAP_SIZE=256M -np 8 ../src/modylas_mini ./wat111`

## NTChem-MINI
| Coarray版のコンパイル | Coarray版の実行 | API版の実装 | API版の実行 | Coarray版とAPI版の結果の一致 |
|--------------------|----------------|------------|-----------|---------------------------|
| ×                  |                |            |           |                           |

BLAS, LAPACK, ATLASの準備中

## FFB-MINI
| Coarray版のコンパイル | Coarray版の実行 | API版の実装 | API版の実行 | Coarray版とAPI版の結果の一致 |
|--------------------|----------------|------------|-----------|---------------------------|
| ○                  | ○(test)        |            |           |                           |

`mpirun -x XMP_ONSIDED_HEAP_SIZE=8192M -np 8 ../bin/ffb_mini 2 2 2 46`
