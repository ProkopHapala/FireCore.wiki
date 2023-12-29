## Device-side enque

In Molecular dynamics we often need to run rather short kernels in long loops (i.e. many iterations), e.g. like this

```C++
for(int itr=0;itr<niter;itr++){
    ocl.task_evalForce.enque();
    ocl.task_moveAtoms.enque();
}
ocl.finishRaw();
ocl.download(ibuff_apos, apos);
```
This cause serious overhead just by calling kernell enque() by the processor. Instead in OpenCL2.0 we can do enque within another directly kernell on OpenCL device by calling [enqueue_kernel()](https://registry.khronos.org/OpenCL/sdk/2.0/docs/man/xhtml/enqueue_kernel.html) function within .cl program.

#### More Info
 * [Device-side enqueue causes CL_OUT_OF_RESOURCES](https://stackoverflow.com/questions/61133918/device-side-enqueue-causes-cl-out-of-resources)

#### Example 

Below are some examples of how to enqueue a block.
```C
kernel void my_func_A(global int *a, global int *b, global int *c){ ... }

kernel void my_func_B(global int *a, global int *b, global int *c){
    ndrange_t ndrange; 
    // build ndrange information
    ...
    // example – enqueue a kernel as a block
    enqueue_kernel(get_default_queue(), ndrange, ^{my_func_A(a, b, c);});
    ...
}

kernel void my_func_C(global int *a, global int *b, global int *c){
    ndrange_t ndrange;
    // build ndrange information
    ...
    // note that a, b and c are variables in scope of the block
    void (^my_block_A)(void) = ^{my_func_A(a, b, c);};
    // enqueue the block variable
    enqueue_kernel(get_default_queue(), CLK_ENQUEUE_FLAGS_WAIT_KERNEL, ndrange,  my_block_A);
    ...
}
```

The example below shows how to declare a block literal and enqueue it.
```C
kernel void my_func(global int *a, global int *b) {
    ndrange_t ndrange;
    // build ndrange information
    ...
    // note that a, b and c are variables in scope of the block
    void (^my_block_A)(void) =  ^{ size_t id = get_global_id(0);  b[id] += a[id]; };

// enqueue the block variable
enqueue_kernel(get_default_queue(),  CLK_ENQUEUE_FLAGS_WAIT_KERNEL, ndrange,  my_block_A);

// or we could have done the following
enqueue_kernel(get_default_queue(),  CLK_ENQUEUE_FLAGS_WAIT_KERNEL, ndrange,^{ size_t id = get_global_id(0); b[id] += a[id]; }; 
}
```
NOTE: Blocks passed to enqueue_kernel cannot use global variables or stack variables local to the enclosing lexical scope that are a pointer type in the local or private address space.
```C
kernel voidfoo(global int *a, local int *lptr, …){
    enqueue_kernel(get_default_queue(),CLK_ENQUEUE_FLAGS_WAIT_KERNEL,ndrange, 
           ^{  size_t id = get_global_id(0);local int *p = lptr; // undefined behavior
            };
}
```