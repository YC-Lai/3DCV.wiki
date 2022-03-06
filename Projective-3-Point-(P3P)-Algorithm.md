![](/images/Geometry-of-the-Perspective3Point-P3P-problem.jpg)

## Projective 3-Point Algorithm

Given the intrinsic parameters, compute the 6 extrinsic parameters

## Mapping Model

<<<<<<< HEAD:Projective 3-Point (P3P) Algorithm.md
<!-- $$ x = KR[I_3|-E]X = PX $$ --> 

<div align="center"><img style="background: white;" src="https://render.githubusercontent.com/render/math?math="></div>
=======
$$ x = KR[I_3|-E]X = PX $$  
>>>>>>> 64ccd909b77c9decfe12c8009a82d95753f00d12:Projective-3-Point-(P3P)-Algorithm.md
$x$ : observed image point, in image plane.  
$K$ : intrinsics.  
$R[I_3|-X_0]$ : extrinsics.  
$X$ : control point coordinates, in word coordinate system (WCS).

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
$s_1 = \|A-E\| \quad s_2 = \|B-E\| \quad s_3 = \|C-E\|$  
$a = \|B-C\| \quad b = \|A-C\| \quad c = \|A-B\|$

Get:  
$a^2 = {s_2}^2 + {s_3}^2 - 2s_2s_3\cos\alpha, \quad (\alpha=\theta_{BC})$  
$b^2 = {s_1}^2 + {s_3}^2 - 2s_1s_3\cos\beta, \quad (\beta=\theta_{AC})$  
$c^2 = {s_1}^2 + {s_2}^2 - 2s_1s_2\cos\gamma, \quad (\gamma=\theta_{AB})$

Define:  
$u = \frac{s_2}{s_1} \quad v = \frac{s_3}{s_1}$

We can solve one equation for u put into the other:  
$$ A_4v^4 + A_3v^3 + A_2v^2 + A_1v + A_0 = 0 $$

---

$$ A_4 = (\frac{a^2 - c^2}{b^2})^2 - \frac{4c^2}{b^2} \cos^2\beta $$

$$ A_3 = 4[\frac{a^2 - c^2}{b^2} (1-\frac{a^2 - c^2}{b^2})\cos\beta - (1-\frac{a^2 + c^2}{b^2})\cos\alpha\cos\gamma + 2\frac{c^2}{b^2}\cos^2\alpha\cos\beta] $$

$$ A_2 = 2[(\frac{a^2 - c^2}{b^2})^2-1+2(\frac{a^2 - c^2}{b^2})^2\cos^2\beta + 2(\frac{b^2 - c^2}{b^2})\cos^2\alpha - 4(\frac{a^2 + c^2}{b^2})\cos\alpha\cos\beta\cos\gamma + 2(\frac{b^2 - a^2}{b^2})\cos^2\gamma] $$

$$ A_1 = 4[-(\frac{a^2 - c^2}{b^2})(1+\frac{a^2 - c^2}{b^2})\cos\beta + 2\frac{a^2}{b^2}\cos^2\gamma\cos\beta - (1-(\frac{a^2+c^2}{b^2}))\cos\alpha\cos\gamma] $$

$$ A_0 = (1+\frac{a^2-c^2}{b^2})^2 - \frac{4a^2}{b^2} \cos^2\gamma$$

Cuz the number of solutions is up to 4, we need 4 points to get the unique solution.  
After get the solution, solve for $v$ to get $s_1, s_2, s_3$ through:  
$$s_1^2 = \frac{b^2}{1+v^2-2v\cos\beta}, \quad s_3 = vs_1, \quad a^2 = {s_2}^2 + {s_3}^2 - 2s_2s_3\cos\alpha$$

### Step 2: Orientation of the Camera

$$ x = KR[I_3|-X_0]X $$
$$ s_i \vec{x_i^s} = R(X_i - E), \quad \vec{x_i^s} = -sign(c)N(K^{-1}x_i)$$
$-sign(c)$: ensure ray directions are pointing to the object points  
$N(x) = x/|x|$: spherical normalization

1. Compute 3D coordinates of the control points in the camera system  
   $$\vec{X_i^s} = s_i \vec{x_i^s}$$
2. Compute coordinate transformation for
   $$\vec{X_i^s} = R(X_i - E)$$

## P3P in a Nutshell

1. Compute angles  
   $\alpha, \beta, \gamma$
2. Computes distances  
   ${\lbrace s_1, s_2, s_3 \rbrace}_{1, ..., 4}$
3. Identify correct solution through 4th point  
   $s_1, s_2, s_3$
4. Compute coordinate transformation  
   $R, X_0$
