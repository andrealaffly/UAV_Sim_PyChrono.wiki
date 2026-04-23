# Classical and Robust MRAC Overview

## 1 Introduction
This page provides an essential summary of the classical and robust MRAC (model reference adaptive control) techniques coded in this simulator.

## 2. Classical MRAC
Assume that the plant model (*i.e.*, the system to be controlled) is in the form

$$
	\dot{x}(t) = A x(t) + B \Lambda [u(t) + \Theta^{\rm T} \Phi(t,x(t))], \quad x(t_0) = x_0, \quad t \geq t_0,
$$

where

- $x(t) \in \mathbb{R}^n$ denotes the plant state
- $u(t) \in \mathbb{R}^m$ denotes the control input
- $A \in \mathbb{R}^{n \times n}$ is unknown
- $B \in \mathbb{R}^{n \times m}$
- $\Lambda \in \mathbb{R}^{m \times m}$ is diagonal and positive-definite
- $\Theta \in \mathbb{R}^{N \times m}$ is unknown 
- $\Phi(t,x) \in \mathbb{R}^N$ denotes the regressor vector

The primary goal of MRAC systems is to steer the plant state toward the trajectory of the refence model 

$$
    \dot{x}_{\rm ref}(t) = A_{\rm ref}x_{\rm ref}(t) + B_{\rm ref}r_{\rm cmd}(t),\quad x_{\rm ref}(t_0) = x_{\rm ref,0}, \quad{} t \geq t_0,
$$

where

- $x_{\rm ref}: [t_0,\infty) \to \mathbb{R}^n$ denotes the *reference trajectory*
- $r_{\rm cmd}: [t_0,\infty) \to \mathbb{R}^m$ denotes the *reference command input* is user-defined, continuous, and bounded
- $A_{\rm ref} \in \mathbb{R}^{n\times n}$ is Hurwitz and user-defined
- $B_{\rm ref} \in \mathbb{R}^{n\times m}$ is user-defined and such that the pair $(A_{\rm ref}, B_{\rm ref})$ is controllable.

---------------------------------
⚠️ **Disclaimer**

To apply an MRAC system, the plant model must not be integrated.
It suffices to assume that $x(t)$ is known for all $t \geq t_0$.

---------------------------------

To this goal, classical MRAC systems set
$$
	u(t) = \phi(\hat{K}(t),\pi(t)), \quad t \geq t_0,
$$

where

- the *MRAC law* is given by

$$
	\phi(\hat{K},\pi) \triangleq \hat{K}^{\rm T} \pi, \quad  (\hat{K},\pi) \in \mathbb{R}^{(n+m+N) \times m} \times \mathbb{R}^{(n+m+N)},
$$


- the *adaptive gain* $\hat{K}(\cdot)$ verifies the *adaptive law*

$$
		\dot{\hat{K}}(t) =	- \Gamma \pi(t) e^{\rm T}(t) P B, \quad \hat{K}(t_0) = \hat{K}_0, \quad t \geq t_0,
$$

- $\Gamma \succ 0_{(n+m+N) \times (n+m+N)}$ denotes the *adaptive rate matrix*, which is user-defined

- the *augmented regressor vector* is defined as 

$$
	\begin{aligned}
		\pi(t) &=
			\begin{bmatrix}
				x(t) \\
				r(t) \\
				- \Phi(t,x(t))
			\end{bmatrix},
	\end{aligned}
$$


- $e(t) \triangleq x(t) - x_{\rm ref}(t)$ denotes the *trajectory tracking error* 
- $P \succ 0_{n \times n}$ denotes the solution of the *algebraic Lyapunov equation*

$$
	A_{\rm ref}^{\rm T} P + P A_{\rm ref} = - Q
$$

- $Q \succ 0_{n \times n}$ is user-defined.

### Key results
Assume that there exist $K_x \in \mathbb{R}^{n \times m}$ and $K_r \in \mathbb{R}^{m \times m}$ such that the **matching conditions**

$$
	\begin{aligned}
		A_{\rm ref} &= A + B \Lambda K_x^{\rm T}, \\
		B_{\rm ref} &= B \Lambda K_r^{\rm T}
	\end{aligned}
$$

are verified.

Classical MRAC guarantees

- uniform boundedness of $x(t)$ for all $t \geq t_0$
- uniform boundedness of $e(t)$ for all $t \geq t_0$
- uniform boundedness of $\hat{K}(t)$ for all $t \geq t_0$
- that $e(t) \to 0_n$ as $t \to \infty$

---------------------------------
⚠️ **Disclaimer**

It is impossible to solve the matching conditions since $A$ and $\Lambda$ are unknown.
However, the structure of $A$ (*i.e.*, the location of its zeros) is usually known and we know that $\Lambda$ is diagonal and positive-definite.
Thus, the existence of solutions to the matching conditions can usually be safely assumed. 

The matching conditions are needed to verify compatibility between the plant model and the reference model.
Here is a simple exmple, if the plant model captures the dynamics of a car and the reference model captures the dynamics of an airplane, the matching conditions can not be verified because a car is unable to take off.

---------------------------------


## 2. Robust MRAC
It is unlikely that all nonlinear uncertainties and external disturbaces are captured by the term $\Theta^{\rm T} \Phi(t,x)$ for all $(t,x) \in [t_0,\infty) \times \mathbb{R}^n$.

In practice, plant models are more realistically captured by

$$
	\dot{x}(t) = A x(t) + B \Lambda [u(t) + \Theta^{\rm T} \Phi(t,x(t))] + \xi(t), \quad x(t_0) = x_0, \quad t \geq t_0,
$$

where

- $\xi : [t_0,\infty) \to \mathbb{R}^n$ denotes the *unmatched uncertainty*

Applying classical MRAC in the presence of an unmatched uncertainty may be catastrophic: the adaptive gains may diverge. For this reason, multiple robustifications of MRAC have been developed.

In this simulator, we employ a combination of the *dead-zone modification of MRAC* and *continuous convex projection operator*. 
In particular, we consider the control law 

$$
	\phi(\hat{K},\pi) \triangleq \hat{K}^{\rm T} \pi, \quad (\hat{K},\pi) \in \mathbb{R}^{(n+m+N) \times m} \times \mathbb{R}^{(n+m+N)},
$$

which is the same as for classical MRAC, and the adaptive law

$$
		\dot{\hat{K}}(t) =	{\rm Proj}\left(\hat{K}(t), - \mu_{\rm step}(e(t),\epsilon_0) \Gamma \pi(t) e^{\rm T}(t) P B \right), \quad \hat{K}(t_0) = \hat{K}_0, \quad t \geq t_0,
$$

where 

$$
	\mu_{\rm step}(e,\epsilon_0) \triangleq \left \{ \begin{array}{ll} 1, & \quad{} {\rm if } \Vert e \Vert \geq \epsilon_0, \\

	\dfrac{\Vert e \Vert - \delta \epsilon_0}{(1.0 - \delta) \epsilon_0}, \quad{} {\rm if } \Vert e \Vert \in [\delta \epsilon_0,\epsilon_0] \epsilon_0, \\
																 0, & \quad{} \Vert e \Vert \leq \delta \epsilon_0,
													   \end{array} 
										      \right. \quad e \in \mathbb{R}^n, 
$$

- $\epsilon_0 \triangleq 2 \dfrac{\lambda_{\max}(P)}{\lambda_{\max}(Q)}$
- $\delta \in (0,1)$ is user-defined
- $\lambda_{\max}(\cdot)$ denotes the eigenvalue of its matrix argument with largest real part
- $\lambda_{\min}(\cdot)$ denotes the eigenvalue of its matrix argument with smallest real part
- $\overline{\xi} \geq \Vert \xi(t) \Vert$ denotes an upper bound on the unmatched uncertainty for all $t \geq t_0$, which is user-defined.

The *matrix continuous convex projection operator* is defined as

$$
	{\rm Proj}(K,K_{\rm d}) \triangleq \left[{\rm proj}(k_1,k_{\rm d,1}), \ldots, {\rm proj}(k_m,k_{{\rm d},m}) \right], \quad (K,K_{\rm d}) \in \mathbb{R}^{(n+m+N) \times m} \times \mathbb{R}^{(n+m+N) \times m}
$$

where

- $K = \left[k_1, \ldots k_m\right]$
- $K_{\rm d} = \left[k_1, \ldots, k_{{\rm d},m}\right]$
- the *vector continuous convex projection operator* is defined as

$$
\begin{aligned}
\mathrm{proj}(k,k_{\mathrm d})
&\triangleq
\begin{cases}
k_{\mathrm d}
- h(k)\,
\dfrac{
\left( \dfrac{\partial h(k)}{\partial k} \right)^{\mathrm T}
\dfrac{\partial h(k)}{\partial k}
}{
\dfrac{\partial h(k)}{\partial k}
\left( \dfrac{\partial h(k)}{\partial k} \right)^{\mathrm T}
}
\, k_{\mathrm d},
& (k,k_{\mathrm d}) \in \mathcal{S},
\\
k_{\mathrm d},
& \text{otherwise},
\end{cases}
\\[1ex]
h(k)
&\triangleq
\frac{
(1+\varepsilon)(k-k_{\mathrm e})^{\mathrm T}
\mathrm{diag}^{-1}(s s^{\mathrm T})
(k-k_{\mathrm e}) - 1
}{
\varepsilon
}
\end{aligned}
$$

- $k_{\rm e} \in \mathbb{R}^{n +m + N}$ is user-defined
- $s \in \mathbb{R}^{n +m + N}$ is user-defined
- $\varepsilon > 0$ is user-defined
- ${\rm diag}(\cdot)$ denotes a diagonal matrix obtained from its square matrix argument.

The function $h(\cdot)$ defines the ellpsoid

$$
	\overline{\Omega}_1 \triangleq \left\{k \in \mathbb{R}^{n+m+N} : h(k) \leq 1 \right\}
$$

centered in $k_{\rm e}$ and whose semi-major axes are given by the components of $s$.
This ellipsoid is a constraint set of each column of $\hat{K}(\cdot)$.

### Key results
Assume that there exist $K_x \in \mathbb{R}^{n \times m}$ and $K_r \in \mathbb{R}^{m \times m}$ such that the **matching conditions** are verified.

Assume that $K \triangleq \left[K_x^{\rm T}, K_r^{\rm T}, \Theta^{\rm T} \right]^{\rm T}$, and assume that $k_i \in \overline{\Omega}_1$ for all $i \in \{1, \ldots, m \}$.

This robust adaptive MRAC system guarantees

- uniform boundedness of $x(t)$ for all $t \geq t_0$
- uniform boundedness of $e(t)$ for all $t \geq t_0$
- that $\hat{k}_i(t) \in \overline{\Omega}_1$ for all $t \geq t_0$ and for all $i \in \{1, \ldots, m \}$.
- that $\Vert e(t) \Vert \leq \epsilon_0$ for all $t \geq T$ and some $T \geq t_0$.


## 3 Additional Reading Material
 For additional information, see
 
- Ch. 3 of *Robust Adaptive Control and Observation -- Theory to implementation* for a detailed discussion on the classical MRAC system and to tune this control system
- Ch. 7 of *Robust Adaptive Control and Observation -- Theory to implementation* for a detailed discussion on robust MRAC systems and to tune these control systems

## 4 Implementation

- Classical MRAC is coded in ``m_mrac.py``
- The continuous convex projection operator is coded in ``projection_operator.py``