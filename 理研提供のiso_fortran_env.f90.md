```
module iso_fortran_env
 integer(kind=4), parameter:: character_storage_size=8
 integer(kind=4), parameter:: error_unit=0
 integer(kind=4), parameter:: file_storage_size=8
 integer(kind=4), parameter:: input_unit=5
 integer(kind=4), parameter:: iostat_end=-1
 integer(kind=4), parameter:: iostat_eor=-2
 integer(kind=4), parameter:: numeric_storage_size=32
 integer(kind=4), parameter:: output_unit=6

 ! Fortran 2008 start 
 ! UTF32をサポートしたらcharacter_kindsは, 以下のように変更する必要がある．
 ! integer(kind=4), dimension(2),parameter:: character_kinds=(/1,4/)       
 integer(kind=4), dimension(1),parameter:: character_kinds=1
 integer(kind=4), parameter:: int8=1
 integer(kind=4), parameter:: int16=2
 integer(kind=4), parameter:: int32=4
 integer(kind=4), parameter:: int64=8
 integer(kind=4), dimension(4),parameter:: integer_kinds=(/1,2,4,8/)
 integer(kind=4), dimension(4),parameter:: logical_kinds=(/1,2,4,8/)
 integer(kind=4), dimension(4),parameter:: real_kinds=(/2,4,8,16/)
 integer(kind=4), parameter:: real16=2
 integer(kind=4), parameter:: real32=4
 integer(kind=4), parameter:: real64=8
 integer(kind=4), parameter:: real128=16
 integer(kind=4), parameter:: atomic_int_kind=4
 integer(kind=4), parameter:: atomic_logical_kind=4
 integer(kind=4), parameter:: stat_stopped_image=1731
 integer(kind=4), parameter:: stat_locked=1732
 integer(kind=4), parameter:: stat_locked_other_image=1733
 integer(kind=4), parameter:: stat_unlocked=1734
 integer(kind=4), parameter:: iostat_inquire_internal_unit=1124

 ! lock_type 
 type :: lock_type
   private
   integer(8) :: locker=0
   integer(4) :: lockno=0
   integer(4) :: reserved1=0
   integer(4) :: reserved2=0
   integer(4) :: reserved3=0
 end type lock_type


 ! 問合せ関数(COMPILER_VERSION, COMPILER_OPTIONS) 
 private fujitsu_generated_compiler_version
 private fujitsu_generated_compiler_options

 interface compiler_version
   module procedure fujitsu_generated_compiler_version
 end interface
 interface compiler_options
   module procedure fujitsu_generated_compiler_options
 end interface
contains
  pure function fujitsu_generated_compiler_version() &
    result(compiler_version)
    character(kind=1,len=1) :: compiler_version
  end function fujitsu_generated_compiler_version

  pure function fujitsu_generated_compiler_options() &
    result(compiler_options)
    character(kind=1,len=1) :: compiler_options
  end function fujitsu_generated_compiler_options
 ! Fortran 2008 end   
end module iso_fortran_env
```