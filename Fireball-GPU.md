# Eigenvalue Problem

* Eigensolver - [Jacobi-Rotation method](https://en.wikipedia.org/wiki/Jacobi_eigenvalue_algorithm) can be efficiently paralelized:
   * [CUDA Jacobi Implementation](https://github.com/SandboxHead/CUDA_PCA_jacobi)
   * [On Jacobi and Jacobi-like algorithms for a parallel computer](https://www.ams.org/journals/mcom/1971-25-115/S0025-5718-1971-0297131-6/S0025-5718-1971-0297131-6.pdf) 
   * [A parallel algorithm for the eigenvalues and eigenvectors of a general complex matrix](https://link.springer.com/article/10.1007/BF01385654)








# Assembling:


ToDo:
 * Check How many interpolations is called in which assemble functions. 
   * Notice that most of assembling is done just once per SCF-cycle
 * Seems that `average_rho()` is the most costly function

```fortran
! ============================= FROM    assemble_mcweda ()

if ((itheory .eq. 1 .or. itheory .eq. 2) .and. Kscf .eq. 1) then
   call get_ewald ! (nprocs, my_proc, kforce, icluster, itheory, iordern)
end if

if(itheory_xc .eq. 2 ) then
   call assemble_olsxc_1c   ! no-interpolation
endif

if (Kscf .eq. 1) then
   call assemble_sVNL()     ! doscentrosPP()
   call assemble_2c()       ! doscentros() 
   call assemble_2c_PP()    ! no-interpolation
end if

if ( (itheory_xc .eq. 1) .or. (itheory_xc .eq. 2) ) then
   !write (*,*) ' Assemble SN-xc exchange-correlation interactions. '
   if (itheory .eq. 1) then
      call average_ca_rho()  !  doscentros(), doscentrosS()  ... really complicated function
   else
      call average_rho()     !  doscentros(), doscentrosS()  ... really complicated function
   endif
end if

if      (itheory_xc .eq. 1) then
   call assemble_snxc_on ()   ! no-interpolation
   call assemble_snxc_off()   ! no-interpolation
else if (itheory_xc .eq. 2 ) then
   call assemble_olsxc_on()  ! no-interpolation
   call assemble_olsxc_off() ! doscentros()
end if ! if (itheory_xc = 2)

if (itheory .eq. 1) then
   call assemble_ca_2c()  ! doscentros()
endif
if (Kscf .eq. 1) then
   call assemble_3c()     ! trescentros()
   call assemble_3c_PP()  ! no-interpolation
end if
if (itheory .eq. 1) then
   call assemble_ca_3c()  ! trescentros()
   call assemble_lr   ()  ! no-interpolation
else
```



## Put all loop together

All assemble loops looks like this:
```fortran
do iatom = iatomstart, iatomstart - 1 + natomsp
   do ineigh = 1, neighn(iatom)
      ! do something like:      
      A1) call doscentros (interaction, isorp, kforce, in1, in2, in3, y, eps, deps, sx, spx)
      A2) call interpolate_1d (interaction, ideriv, in1, in2, index, iforce, distance, slist(index), dslist(index))
      A3) call doscentrosPP (interaction, isorp, y, eps, deps, iforce, in1, in2, sVNLx, spVNLx)
      A4) call trescentros (interaction, isorp, isorpmax, in1, in2, indna, x, y, cost, eps, bcnax, nspecies)
      
      B1) s_mat(imu,inu,ineigh,iatom) = sx(imu,inu)
      B2) vnl(imu,inu,kneigh,iatom) = vnl(imu,inu,kneigh,iatom) + PPx(imu,inu)
      B3) PPx(imu,inu) = PPx(imu,inu) + cl(ncc)*sVNL(imu,ncc,ineigh,iatom) *sVNL(inu,ncc,mneigh_self,jatom)
      B4) bcnlx(imu,inu) = bcnlx(imu,inu) +  cl(ncc)*sVNL(imu,ncc,m31,iatom)*sVNL(inu,ncc,m32,jatom)
      B5) vna(imu,inu,mneigh,iatom) = vna(imu,inu,mneigh,iatom) + bcnax(imu,inu)*eq2
      B6) sub_ewald(iatom) = sub_ewald(iatom) + dQ*ewald(iatom,jatom)
      B7) ewaldlr(imu,inu,ineigh,iatom)=ewaldlr(imu,inu,ineigh,iatom)+(sterm-dterm)*sub_ewald(iatom)*eq2+ (sterm+dterm)*sub_ewald(jatom)*eq2
      B8) h_mat(imu,inu,ineigh,iatom)=t_mat(imu,inu,ineigh,iatom)+vna(imu,inu,ineigh,iatom)+vxc(imu,inu,ineigh,iatom)+ vca(imu,inu,ineigh,iatom)
   end do
end do

```


## 2-center terms:

```
assemble_usr()
  interpolate_1d()

doscentros()
  do index = 1, index_max2c(in1,in3)
    call interpolate_1d (interaction, isub, in1, in2, index, iforce, distance, slist(index), dslist(index))
  end do

doscentrosPP()
  do index = 1, index_maxPP(in1,in2)
    call interpolate_1d (interaction, isub, in1, in2, index, iforce, distance, pplist(index), dpplist(index))
  end do

doscentrosS_()
  do index = 1, index_maxS(in1,in3)
    call interpolate_1d (interaction, isub, in1, in2, index, iforce, distance, slist(index), dslist(index))
  end do





```



## 3-center terms:

#### NOTE 1: we can significantly vectorize 3-center interactions by calling, there is the loop
```fortran
do iME = 1, index_maxS(in1,in2)
  call interpolate_2d (x, y, kforce, nx, ny, hx, hy, den3S_01(1,1,iME,isorp,index), Q_L, dQ_Ldx, dQ_Ldy)
  call interpolate_2d (x, y, kforce, nx, ny, hx, hy, den3S_02(1,1,iME,isorp,index), Q_L, dQ_Ldx, dQ_Ldy)
  call interpolate_2d (x, y, kforce, nx, ny, hx, hy, den3S_03(1,1,iME,isorp,index), Q_L, dQ_Ldx, dQ_Ldy)
  call interpolate_2d (x, y, kforce, nx, ny, hx, hy, den3S_04(1,1,iME,isorp,index), Q_L, dQ_Ldx, dQ_Ldy)
  call interpolate_2d (x, y, kforce, nx, ny, hx, hy, den3S_05(1,1,iME,isorp,index), Q_L, dQ_Ldx, dQ_Ldy)
end do
```

#### NOTE 2: We can merge `trescentrosS()` and `trescentros()`

#### NOTE 3: `rotate_fb()` and `twister()` is worth to optimize
```fortran
rotate_fb()
        call twister (eps, dmat, pmat)
        do issh = 1, nssh(in1)
         call chooser (l1, dmat, pmat, left)
         do jssh = 1, nssh(in2)
          l2 = lssh(jssh,in2)
          call chooser (l2, dmat, pmat, right)
          do m2 = 1, 2*l2 + 1
           do m1 = 1, 2*l1 + 1
            do k2 = 1, 2*l2 + 1
             do k1 = 1, 2*l1 + 1
              xmatrix(n1+k1,n2+k2) = xmatrix(n1+k1,n2+k2)  + left(k1,m1)*mmatrix(n1+m1,n2+m2)*right(k2,m2)
             end do
            end do
           end do
          end do
         end do
        end do

twister()
        do imu = 1, 5
         xlambda11 = 0
         xlambda12 = 0
         xlambda13 = 0
         xlambda32 = 0
         xlambda33 = 0
         do jx = 1, 3
          do ix = 1, 3
           if (amat(ix,jx,imu) .ne. 0.0d0) then
            amat_term = amat(ix,jx,imu)
            xlambda11 = xlambda11 + amat_term*eps(jx,1)*eps(ix,1)
            xlambda12 = xlambda12 + amat_term*eps(jx,1)*eps(ix,2)
            xlambda13 = xlambda13 + amat_term*eps(jx,1)*eps(ix,3)
            xlambda32 = xlambda32 + amat_term*eps(jx,3)*eps(ix,2)
            xlambda33 = xlambda33 + amat_term*eps(jx,3)*eps(ix,3)
           end if
          end do
         end do
! Set the D matrices:
         dmat(imu,1) = 2.0d0*xlambda12
         dmat(imu,2) = 2.0d0*xlambda32
         dmat(imu,3) = sqrt(3.0d0)*xlambda33
         dmat(imu,4) = 2.0d0*xlambda13
         dmat(imu,5) = 2.0d0*xlambda11 + xlambda33
        end do
```


```fortran

assemble_3c()
  do ialp = iatomstart, iatomstart - 1 + natomsp  ! loop over atoms in central cell
    do ineigh = 1, neigh_comn(ialp)               ! loop over neighbors
      epsilon(R1,R2,spe)                          ! metric tens
      trescentros()                               ! interpolation of integrals
        trescentrosS_vec()                        ! interpolation of integrals
          if(ivec_3c == 1)
            do iME = 1, index_max3c(in1,in2)
              interpolate_2d_vec()
            end do
          if(ivec_3c == 2)
            t_data3c_interpolate_2d()
          else 
            do iME = 1, index_max3c(in1,in2)              
              interpolate_2d()            [ 5 x 3 ]
            end do

Dtrescentros()
   Dtrescentros_vec
   do iME = 1, index_max3c(in1,in2)
       interpolate_2d()
   end do

DtrescentrosS()
  DtrescentrosS_vec()
    do iME = 1, index_maxS(in1,in2)
      interpolate_2d()
    end do



          


assemble_3c_PP()


```