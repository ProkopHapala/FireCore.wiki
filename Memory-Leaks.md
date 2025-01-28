* Basic method of debugging memory leaks is to use [ASan](https://github.com/google/sanitizers/wiki/addresssanitizer) which is possible to with on in `CMake` by `cmake .. -DWITH_ASAN=ON` 
   * This will only inform that some chunk of memory was not deallocated at the end of program and address to that chunk of memory
* To get better information about where these chunks of memory were allocated we can overload `new []` and `delete []` operators for arrays.
   * We do this in [debugAllocator.h](https://github.com/ProkopHapala/FireCore/blob/master/cpp/common/debugAllocator.h) and [macroUtils.h](https://github.com/ProkopHapala/FireCore/blob/master/cpp/common/macroUtils.h)  

### How it works 

* `class DebugAllocator` store records of allocated memory and string caption of where they were allocated.
* then we redefine allocation macros which log file and line number of 

```C++
#define _CODE_LOCATION __FILE__ ":" _TOSTRING(__LINE__) 
#define _new(T,n)  debug_alloc<T>(debugAllocator,n,_CODE_LOCATION ) `
#define _realloc(arr,n) debug_alloc_store( __realloc(arr,n), n, _CODE_LOCATION )
#define _realloc0(arr,n,v0) debug_alloc_store( __realloc0(arr,n,v0), n, _CODE_LOCATION )
```

### Example how to use it:

1. To use debug allocator we need to make sure that macro flag `DEBUG_ALLOCATOR` is define by `#define DEBUG_ALLOCATOR`
2. We need to initialize the static global instance of `DebugAllocator* debugAllocator` by calling   `debugAllocator_init();` att he begining of the program:

```C++
int main(int argc, char *argv[]){
	SDL_Init(SDL_INIT_VIDEO);
	SDL_GL_SetAttribute(SDL_GL_SHARE_WITH_CURRENT_CONTEXT, 1);
    SDL_GL_SetAttribute(SDL_GL_MULTISAMPLESAMPLES, 8);
    glEnable(GL_MULTISAMPLE);
	//SDL_SetRelativeMouseMode( SDL_TRUE );
	int junk;
    SDL_DisplayMode DM;
    SDL_GetCurrentDisplayMode(0, &DM);


    debugAllocator_init();

    // --------- Initialize MolGUI and MolWorld_sp3

    W   = new MolWorld_sp3();
    app = new MolGUI( junk, DM.w-100, DM.h-100, W );
```
3. before we exit the program we print content of the debugAllocator

```C++
    W->pre_loop();
    app->loop( 1000000 );
    debugAllocator_print( );
	return 0;
}
```

The output is like this:
```
DebugAllocator::print_allocated() 
[0] @ 0x74c8c9201800 allocated at 20480000 16 /home/prokop/git/FireCore/cpp/common/molecular/GridFF.h:185 
[1] @ 0x74c8b5801800 allocated at 20480000 16 /home/prokop/git/FireCore/cpp/common/molecular/GridFF.h:186 
[2] @ 0x74c8a1e01800 allocated at 20480000 16 /home/prokop/git/FireCore/cpp/common/molecular/GridFF.h:187 
[3] @ 0x74c87ac01800 allocated at 20480000 32 /home/prokop/git/FireCore/cpp/common/molecular/GridFF.h:190 
[4] @ 0x74c853a01800 allocated at 20480000 32 /home/prokop/git/FireCore/cpp/common/molecular/GridFF.h:191 
[5] @ 0x74c82c801800 allocated at 20480000 32 /home/prokop/git/FireCore/cpp/common/molecular/GridFF.h:192 
[6] @ 0x50300000e320 allocated at 1 24 /home/prokop/git/FireCore/cpp/common/molecular/NBFF.h:1096 
[7] @ 0x51c000038880 allocated at 240 8 /home/prokop/git/FireCore/cpp/common/molecular/MMFFsp3_loc.h:142 
[8] @ 0x51c000039080 allocated at 240 8 /home/prokop/git/FireCore/cpp/common/molecular/MMFFsp3_loc.h:143 
[9] @ 0x51e000006080 allocated at 120 24 /home/prokop/git/FireCore/cpp/common/molecular/MMFFsp3_loc.h:149 
[10] @ 0x51e000006c80 allocated at 120 24 /home/prokop/git/FireCore/cpp/common/molecular/MMFFsp3_loc.h:150 
[11] @ 0x5110000160c0 allocated at 50 4 /home/prokop/git/FireCore/cpp/common/molecular/MMFFsp3_loc.h:152 
[12] @ 0x51800002f880 allocated at 50 16 /home/prokop/git/FireCore/cpp/common/molecular/MMFFsp3_loc.h:153 
[13] @ 0x51800002f480 allocated at 50 16 /home/prokop/git/FireCore/cpp/common/molecular/MMFFsp3_loc.h:154 
[14] @ 0x51800002f080 allocated at 50 16 /home/prokop/git/FireCore/cpp/common/molecular/MMFFsp3_loc.h:155 
[15] @ 0x51900001f480 allocated at 30 32 /home/prokop/git/FireCore/cpp/common/molecular/MMFFsp3_loc.h:156 
[16] @ 0x51900001f980 allocated at 30 32 /home/prokop/git/FireCore/cpp/common/molecular/MMFFsp3_loc.h:157 
[17] @ 0x51900001fe80 allocated at 30 32 /home/prokop/git/FireCore/cpp/common/molecular/MMFFsp3_loc.h:158 
[18] @ 0x519000020380 allocated at 30 32 /home/prokop/git/FireCore/cpp/common/molecular/MMFFsp3_loc.h:159 
[19] @ 0x519000020880 allocated at 30 32 /home/prokop/git/FireCore/cpp/common/molecular/MMFFsp3_loc.h:160 
[20] @ 0x5210000c6d00 allocated at 180 24 /home/prokop/git/FireCore/cpp/common/molecular/MMFFsp3_loc.h:164 
[21] @ 0x502000058930 allocated at 0 16 /home/prokop/git/FireCore/cpp/common/molecular/MMFFsp3_loc.h:166 
[22] @ 0x5020000575d0 allocated at 0 32 /home/prokop/git/FireCore/cpp/common/molecular/MMFFsp3_loc.h:167 
[23] @ 0x51b00000b680 allocated at 50 32 /home/prokop/git/FireCore/cpp/common/molecular/MMFFsp3_loc.h:169 
[24] @ 0x51b00000bd80 allocated at 50 32 /home/prokop/git/FireCore/cpp/common/molecular/MMFFsp3_loc.h:170 
[25] @ 0x51c00003a080 allocated at 234 8 /home/prokop/git/FireCore/cpp/common/molecular/MMFFsp3.h:82 
[26] @ 0x51c00003a880 allocated at 234 8 /home/prokop/git/FireCore/cpp/common/molecular/MMFFsp3.h:83 
[27] @ 0x511000016340 allocated at 50 4 /home/prokop/git/FireCore/cpp/common/molecular/MMFFsp3.h:86 
[28] @ 0x514000001e40 allocated at 56 8 /home/prokop/git/FireCore/cpp/common/molecular/MMFFsp3.h:92 
[29] @ 0x514000002040 allocated at 56 8 /home/prokop/git/FireCore/cpp/common/molecular/MMFFsp3.h:93 
[30] @ 0x514000002240 allocated at 56 8 /home/prokop/git/FireCore/cpp/common/molecular/MMFFsp3.h:94 
[31] @ 0x514000002440 allocated at 56 8 /home/prokop/git/FireCore/cpp/common/molecular/MMFFsp3.h:95 
[32] @ 0x51500000c100 allocated at 120 4 /home/prokop/git/FireCore/cpp/common/molecular/MMFFsp3.h:101 
[33] @ 0x515000006e80 allocated at 120 4 /home/prokop/git/FireCore/cpp/common/molecular/MMFFsp3.h:102 
[34] @ 0x519000020d80 allocated at 30 32 /home/prokop/git/FireCore/cpp/common/molecular/MMFFsp3.h:104 
[35] @ 0x51a000021080 allocated at 56 24 /home/prokop/git/FireCore/cpp/common/molecular/MMFFsp3.h:135 
[36] @ 0x50300000e9e0 allocated at 1 24 /home/prokop/git/FireCore/cpp/common/molecular/MolWorld_sp3.h:750 
[37] @ 0x51800002ec80 allocated at 50 16 /home/prokop/git/FireCore/cpp/common/molecular/NBFF.h:176 
[38] @ 0x51b00000cb80 allocated at 50 32 /home/prokop/git/FireCore/cpp/common/molecular/NBFF.h:189 
[39] @ 0x51c00003b080 allocated at 240 8 /home/prokop/git/FireCore/cpp/common/math/DynamicOpt.h:162 
[40] @ 0x51c00003b880 allocated at 240 8 /home/prokop/git/FireCore/cpp/common/math/DynamicOpt.h:164 
[41] @ 0x51c00003c080 allocated at 240 8 /home/prokop/git/FireCore/cpp/common/math/DynamicOpt.h:167 
[42] @ 0x51c00003c880 allocated at 240 8 /home/prokop/git/FireCore/cpp/common/math/DynamicOpt.h:168 
[43] @ 0x511000016480 allocated at 50 4 /home/prokop/git/FireCore/cpp/common/molecular/MolWorld_sp3.h:1431 
```