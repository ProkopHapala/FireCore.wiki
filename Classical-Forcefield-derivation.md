## Torsion

Let's consider torsion between atoms A,B,C,D where A,B are end-points and bond CD is the axis. Atom C is bonded to A, and D is bonded to B. Let's define vectors along the bonds ${\vec a}=A-C$, ${\vec b}=B-D$ and ${\vec c}=D-C$. It is also useful to define unitary vector along axis ${\hat c} = {\vec c}/|\vec c|$. 

### Energy

The energy of torsion $E(\phi)$ should depend on only on angle $\phi$ between vectors $\vec a$ and $\vec b$ projected to plane perpendicular to the axis ${\hat c}$. But the  angle ACD and BDC can be arbitrary, therefor it is useful to define also these projected vectors which are perpendicular to  $\hat c$. That is ${\vec u}={\vec a}-{\hat c}({\vec a} \cdot {\hat c})$ and  ${\vec v}={\vec b}-{\hat c}({\vec b} \cdot {\hat c})$. The length of these vectors $l_u=|\vec u|$ and $l_v=|\vec v|$ and their normalized counterparts $\hat u = {\vec u}/l_u$ and $\hat v={\vec v}/l_v$.

### Forces

Now we know that forces on the endpoints can be expressed using torque $\tau_c$ along axis ${\hat c}$ which is a derivative of of energy which respect to angle $\phi$. Formally it useful to express it as a vector along axis $\tau_c$, therefore  ${\vec \tau} = {\hat c} (\partial E(\phi) / \partial \phi)$. Now the forces on the endpoints (atoms A,B) can be expressed as ${f}_A = {\vec \tau}_c \times {\hat u}/(l_u)$ and ${f}_B = {\vec \tau}_c \times {\hat v}/l_v$. Or also ${f}_A = {\vec \tau}_c \times {\vec u}/|\vec u|^2$ and ${f}_B = {\vec \tau}_c \times {\vec v}/|\vec v|^2$.

### Recoil for Trosion
