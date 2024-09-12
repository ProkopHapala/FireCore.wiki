### pass function as argument

Module with generic function acepting another function as argument

```Fortran90
module functional_mod2
  implicit none
  private
  public :: apply_function
contains
  function apply_function(f_ptr, x) result(y)
    real(8), intent(in) :: x
    real(8) :: y
    procedure(real(8) :: f_ptr) :: f_ptr       ! Procedure pointer as an argument
    y = f_ptr(x)  ! Call the function pointer
  end function apply_function
end module functional_mod2
```
Program using that generic function

```fortran
program test_functional_pointer
  use functional_mod2
  implicit none
  real(8) :: x, result
  procedure(real(8) :: func_ptr), pointer :: f_ptr  ! Declare procedure pointer
  x = 2.0
  f_ptr => sine_function                  ! Point to a specific function (in this case sine_function)
  result = apply_function(f_ptr, x)       ! Apply the function using the procedure pointer
  print *, "Result from procedure pointer function: ", result
contains
  function sine_function(x) result(y)
    real(8), intent(in) :: x
    real(8) :: y
    y = sin(x)
  end function sine_function
end program test_functional_pointer
```