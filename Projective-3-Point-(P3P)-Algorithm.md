![image](images/Geometry-of-the-Perspective3Point-P3P-problem.jpg)

## Projective 3-Point Algorithm

Given the intrinsic parameters, compute the 6 extrinisic parameters

## Mapping Model

<!-- $x = KR[I_3|-E]X = PX$ --> <img style="transform: translateY(0.1em); background: white; " src="https://render.githubusercontent.com/render/math?math=x%20%3D%20KR%5BI_3%7C-E%5DX%20%3D%20PX"><br>

<!-- $x$ --> <img style="transform: translateY(0.1em); background: white;" src="https://render.githubusercontent.com/render/math?math=x"> : observed image point, in image plane.<br>

<!-- $K$ --> <img style="transform: translateY(0.1em); background: white;" src="https://render.githubusercontent.com/render/math?math=K"> : intrinsic.<br>

<!-- $R[I_3|-X_0]$ --> <img style="transform: translateY(0.1em); background: white;" src="https://render.githubusercontent.com/render/math?math=R%5BI_3%7C-X_0%5D"> : extrinsics.<br>

<!-- $X$ --> <img style="transform: translateY(0.1em); background: white;" src="https://render.githubusercontent.com/render/math?math=X">  : control point coordinates, in word coordinate system (WCS).

### P3P vs. DLT

- P3P: Calibrated camera
  - 6 unknowns
  - We need at least 3 points (generally use 4 points).
- DLT: Uncalibrated camera
  - We need at least 6 points
  - Assuming an affine camera (straight-line preserving projection)

## Approaches (Grunert 1841)

### Step 1: Estimate length of projection rays

Define:

<!-- $s_1=\|A-E\|\quad s_2=\|B-E\|\quad s_3=\|C-E\|$ --> <img style="transform: translateY(0.1em); background: white;" src="https://render.githubusercontent.com/render/math?math=s_1%3D%5C%7CA-E%5C%7C%5Cquad%20s_2%3D%5C%7CB-E%5C%7C%5Cquad%20s_3%3D%5C%7CC-E%5C%7C"><br>
<!-- $a =\|B-C\|\quad b=\|A-C\|\quad c=\|A-B\|$ --> <img style="transform: translateY(0.1em); background: white;" src="https://render.githubusercontent.com/render/math?math=a%20%3D%5C%7CB-C%5C%7C%5Cquad%20b%3D%5C%7CA-C%5C%7C%5Cquad%20c%3D%5C%7CA-B%5C%7C"><br>
<!-- $u=\frac{s_2}{s_1}\quad v=\frac{s_3}{s_1}$ --> <img style="transform: translateY(0.1em); background: white;" src="https://render.githubusercontent.com/render/math?math=u%3D%5Cfrac%7Bs_2%7D%7Bs_1%7D%5Cquad%20v%3D%5Cfrac%7Bs_3%7D%7Bs_1%7D"><br>

We can get:

<!-- $a^2={s_2}^2+{s_3}^2-2s_2s_3\cos\alpha,\quad (\alpha=\theta_{BC})$ --> <img style="transform: translateY(0.1em); background: white;" src="https://render.githubusercontent.com/render/math?math=a%5E2%3D%7Bs_2%7D%5E2%2B%7Bs_3%7D%5E2-2s_2s_3%5Ccos%5Calpha%2C%5Cquad%20(%5Calpha%3D%5Ctheta_%7BBC%7D)"><br>
<!-- $b^2={s_1}^2+{s_3}^2-2s_1s_3\cos\beta,\quad (\beta=\theta_{AC})$ --> <img style="transform: translateY(0.1em); background: white;" src="https://render.githubusercontent.com/render/math?math=b%5E2%3D%7Bs_1%7D%5E2%2B%7Bs_3%7D%5E2-2s_1s_3%5Ccos%5Cbeta%2C%5Cquad%20(%5Cbeta%3D%5Ctheta_%7BAC%7D)"><br>
<!-- $c^2={s_1}^2+{s_2}^2-2s_1s_2\cos\gamma,\quad (\gamma=\theta_{AB})$ --> <img style="transform: translateY(0.1em); background: white;" src="https://render.githubusercontent.com/render/math?math=c%5E2%3D%7Bs_1%7D%5E2%2B%7Bs_2%7D%5E2-2s_1s_2%5Ccos%5Cgamma%2C%5Cquad%20(%5Cgamma%3D%5Ctheta_%7BAB%7D)"><br>

We can solve one equation for <!-- $u$ --> <img style="transform: translateY(0.1em); background: white; " src="https://render.githubusercontent.com/render/math?math=u"> put into the other:

<!-- $A_4v^4+A_3v^3+A_2v^2+A_1v+A_0=0$ --> <img style="transform: translateY(0.1em); background: white; " src="https://render.githubusercontent.com/render/math?math=A_4v%5E4%2BA_3v%5E3%2BA_2v%5E2%2BA_1v%2BA_0%3D0"><br>

<!-- $A_4=(\frac{a^2-c^2}{b^2})^2-\frac{4c^2}{b^2}\cos^2\beta$ --> <img style="transform: translateY(0.1em); background: white; " src="https://render.githubusercontent.com/render/math?math=A_4%3D(%5Cfrac%7Ba%5E2-c%5E2%7D%7Bb%5E2%7D)%5E2-%5Cfrac%7B4c%5E2%7D%7Bb%5E2%7D%5Ccos%5E2%5Cbeta"><br>

<!-- $A_3=4[\frac{a^2-c^2}{b^2}(1-\frac{a^2-c^2}{b^2})\cos\beta-(1-\frac{a^2+c^2}{b^2})\cos\alpha\cos\gamma+2\frac{c^2}{b^2}\cos^2\alpha\cos\beta]$ --> <img style="transform: translateY(0.1em); background: white; " src="https://render.githubusercontent.com/render/math?math=A_3%3D4%5B%5Cfrac%7Ba%5E2-c%5E2%7D%7Bb%5E2%7D(1-%5Cfrac%7Ba%5E2-c%5E2%7D%7Bb%5E2%7D)%5Ccos%5Cbeta-(1-%5Cfrac%7Ba%5E2%2Bc%5E2%7D%7Bb%5E2%7D)%5Ccos%5Calpha%5Ccos%5Cgamma%2B2%5Cfrac%7Bc%5E2%7D%7Bb%5E2%7D%5Ccos%5E2%5Calpha%5Ccos%5Cbeta%5D"><br>

<!-- $A_2 = 2[(\frac{a^2 - c^2}{b^2})^2-1+2(\frac{a^2 - c^2}{b^2})^2\cos^2\beta + 2(\frac{b^2 - c^2}{b^2})\cos^2\alpha - 4(\frac{a^2 + c^2}{b^2})\cos\alpha\cos\beta\cos\gamma + 2(\frac{b^2 - a^2}{b^2})\cos^2\gamma]$ --> <img style="transform: translateY(0.1em); background: white; " src="https://render.githubusercontent.com/render/math?math=A_2%20%3D%202%5B(%5Cfrac%7Ba%5E2%20-%20c%5E2%7D%7Bb%5E2%7D)%5E2-1%2B2(%5Cfrac%7Ba%5E2%20-%20c%5E2%7D%7Bb%5E2%7D)%5E2%5Ccos%5E2%5Cbeta%20%2B%202(%5Cfrac%7Bb%5E2%20-%20c%5E2%7D%7Bb%5E2%7D)%5Ccos%5E2%5Calpha%20-%204(%5Cfrac%7Ba%5E2%20%2B%20c%5E2%7D%7Bb%5E2%7D)%5Ccos%5Calpha%5Ccos%5Cbeta%5Ccos%5Cgamma%20%2B%202(%5Cfrac%7Bb%5E2%20-%20a%5E2%7D%7Bb%5E2%7D)%5Ccos%5E2%5Cgamma%5D"><br>

<!-- $A_1 = 4[-(\frac{a^2 - c^2}{b^2})(1+\frac{a^2 - c^2}{b^2})\cos\beta + 2\frac{a^2}{b^2}\cos^2\gamma\cos\beta - (1-(\frac{a^2+c^2}{b^2}))\cos\alpha\cos\gamma]$ --> <img style="transform: translateY(0.1em); background: white; " src="https://render.githubusercontent.com/render/math?math=A_1%20%3D%204%5B-(%5Cfrac%7Ba%5E2%20-%20c%5E2%7D%7Bb%5E2%7D)(1%2B%5Cfrac%7Ba%5E2%20-%20c%5E2%7D%7Bb%5E2%7D)%5Ccos%5Cbeta%20%2B%202%5Cfrac%7Ba%5E2%7D%7Bb%5E2%7D%5Ccos%5E2%5Cgamma%5Ccos%5Cbeta%20-%20(1-(%5Cfrac%7Ba%5E2%2Bc%5E2%7D%7Bb%5E2%7D))%5Ccos%5Calpha%5Ccos%5Cgamma%5D"><br>

<!-- $A_0 = (1+\frac{a^2-c^2}{b^2})^2 - \frac{4a^2}{b^2} \cos^2\gamma$ --> <img style="transform: translateY(0.1em); background: white; " src="https://render.githubusercontent.com/render/math?math=A_0%20%3D%20(1%2B%5Cfrac%7Ba%5E2-c%5E2%7D%7Bb%5E2%7D)%5E2%20-%20%5Cfrac%7B4a%5E2%7D%7Bb%5E2%7D%20%5Ccos%5E2%5Cgamma"><br>

Cuz the number of solutions is up to 4, we need 4 points to get the unique solution.  
After get the solution, solve for <!-- $v$ --> <img style="transform: translateY(0.1em); background: white; " src="https://render.githubusercontent.com/render/math?math=v"> to get <!-- $s_1, s_2, s_3$ --> <img style="transform: translateY(0.1em); background: white; " src="https://render.githubusercontent.com/render/math?math=s_1%2C%20s_2%2C%20s_3"> through:

<!-- $s_1^2 = \frac{b^2}{1+v^2-2v\cos\beta}, \quad s_3 = vs_1, \quad a^2 = {s_2}^2 + {s_3}^2 - 2s_2s_3\cos\alpha$ --> <img style="transform: translateY(0.1em); background: white; " src="https://render.githubusercontent.com/render/math?math=s_1%5E2%20%3D%20%5Cfrac%7Bb%5E2%7D%7B1%2Bv%5E2-2v%5Ccos%5Cbeta%7D%2C%20%5Cquad%20s_3%20%3D%20vs_1%2C%20%5Cquad%20a%5E2%20%3D%20%7Bs_2%7D%5E2%20%2B%20%7Bs_3%7D%5E2%20-%202s_2s_3%5Ccos%5Calpha">

### Step 2: Orientation of the Camera

<!-- $x = KR[I_3|-X_0]X$ --> <img style="transform: translateY(0.1em); background: white; " src="https://render.githubusercontent.com/render/math?math=x%20%3D%20KR%5BI_3%7C-X_0%5DX"><br>

<!-- $s_i \vec{x_i^s} = R(X_i - E), \quad \vec{x_i^s} = -sign(c)N(K^{-1}x_i)$ --> <img style="transform: translateY(0.1em); background: white; " src="https://render.githubusercontent.com/render/math?math=s_i%20%5Cvec%7Bx_i%5Es%7D%20%3D%20R(X_i%20-%20E)%2C%20%5Cquad%20%5Cvec%7Bx_i%5Es%7D%20%3D%20-sign(c)N(K%5E%7B-1%7Dx_i)"><br>

<!-- $-sign(c)$ --> <img style="transform: translateY(0.1em); background: white;" src="https://render.githubusercontent.com/render/math?math=-sign(c)">: ensure ray directions are pointing to the object points<br>

<!-- $N(x) = x/|x|$ --> <img style="transform: translateY(0.1em); background: white;" src="https://render.githubusercontent.com/render/math?math=N(x)%20%3D%20x%2F%7Cx%7C">: spherical normalization<br>

1. Compute 3D coordinates of the control points in the camera system
<!-- $\vec{X_i^s} = s_i \vec{x_i^s}$ --> <img style="transform: translateY(0.1em); background: white; " src="https://render.githubusercontent.com/render/math?math=%5Cvec%7BX_i%5Es%7D%20%3D%20s_i%20%5Cvec%7Bx_i%5Es%7D">

2. Compute coordinate transformation for
<!-- $\vec{X_i^s} = R(X_i - E)$ --> <img style="transform: translateY(0.1em); background: white; " src="https://render.githubusercontent.com/render/math?math=%5Cvec%7BX_i%5Es%7D%20%3D%20R(X_i%20-%20E)">

## P3P in a Nutshell

1. Compute angles
   <!-- $\alpha, \beta, \gamma$ --> <img style="transform: translateY(0.1em); background: white;" src="https://render.githubusercontent.com/render/math?math=%5Calpha%2C%20%5Cbeta%2C%20%5Cgamma">
2. Computes distances
   <!-- ${\lbrace s_1, s_2, s_3 \rbrace}_{1, ..., 4}$ --> <img style="transform: translateY(0.1em); background: white;" src="https://render.githubusercontent.com/render/math?math=%7B%5Clbrace%20s_1%2C%20s_2%2C%20s_3%20%5Crbrace%7D_%7B1%2C%20...%2C%204%7D">
3. Identify **correct solution** through 4th point
   <!-- $s_1, s_2, s_3$ --> <img style="transform: translateY(0.1em); background: white;" src="https://render.githubusercontent.com/render/math?math=s_1%2C%20s_2%2C%20s_3">
4. Compute coordinate transformation
   <!-- $R, X_0$ --> <img style="transform: translateY(0.1em); background: white;" src="https://render.githubusercontent.com/render/math?math=R%2C%20X_0">
