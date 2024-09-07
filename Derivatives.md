Derivatives in this library are quite simple.

### Univariate functions
To get the first derivative of a function f at some point $x_0$,
```python
derivative(f,x_0)
```

For the nth derivative of f at some $x_0$, $n \geq 2$, you can call the `nthDerivative` function,

```python
nthDerivative(f,n,x_0)
```

### Multivariate functions
To get the partial derivative of a function $f(x_1,x_2,...,x_n)$ at some point $x_0 = (p_1,p_2,...p_k)$, with respect to some variable $x_i, i \in [1,n]$,
```python
partialDerivative(f,[p_1,p_2,...,p_k],i)
```

To get the nth partial derivative of a function $f(x_1,x_2,...,x_n)$ at some point $x_0 = (p_1,p_2,...p_k)$, with respect to some variable $x_i, i \in [1,n]$

```python
nthPartialDerivative(f,n,[p_1,p_2,...,p_k],i)
```

To get the gradient of a function $f(x_1,x_2,...,x_n)$ at some point $x_0 = (p_1,p_2,...p_k)$,

```python
gradient(f,x_0)
```
### Rootfinding
To find a root of a function given an initial guess $x_0$, with a maximum number of iterations,
```python
newtonRaphson(f,x_0,max_iter)
```
