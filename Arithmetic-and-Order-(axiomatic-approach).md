### 1. Algebra

The algebra facts we will use are familiar from high school algebra classes.  These include:

* If $a$, $b$, and $c$ are numbers, then $(ab)c=a(bc)$ (associative property of multiplication).
* If $a$, $b,$ and $c$ are numbers, then $a(b+c)=ab + ac$ (distributive property of multiplication).
* If $a$ and $b$ are numbers and $ab=0$, then $a=0$ or $b=0$.


***
### 2. Order

We will also use the " $\leq$ " symbol, which denotes a *relation* between pairs of numbers, called the order relation (or just "order").  For any two numbers $a$ and $b$, " $a\leq b$ " is a statement, which is either true or false.

For example: " $7\leq 5$ " is false, while " $5\leq 7$ " is true.

We write $a<b$ to mean that $a\leq b$ and $a \neq b$.

We say $a$ is **positive** if $0<a$. We say $a$ is **negative** if $a<0$.

**Transitivity** of order means:

> If $a\leq b$ and $b\leq c$, then $a\leq c$.

The **Trichotomy property** of the real numbers is fundamental.  It has two parts:

> (i) Every real number is positive, negative, or zero.
> (ii) If $x\leq 0$ and $0\leq x$ then $x=0$.

***
### 3. Algebra and order

Much of analysis is about the relationship between addition, multiplication, and inequalities. Two basic properties are:

* If $y\leq z$, then $x+y\leq x+z$.
* If $x\geq 0$ and $y\geq 0$, then $xy\geq 0$ - "the nonnegative numbers are closed under multiplication."

You can also prove statements like: 

* If $a<b$ and $c>0$, then $ac<bc$ (multiplying by a positive number preserves strict inequality).
* If $a<b$ and $c<0$, then $bc<ac$ (multiplying by a negative number reverses strict inequality).
* If $x$ is a number, then $x^2\geq 0$.


You'll be expected to use these facts about order, addition, and multiplication in proofs.

***
### Example 1: prove that if $x$ is a number, then $(1+x)^2\geq 1+2x$.

**Proof.** Assume $x$ is a number. We will prove that $(1+x)^2\geq 1+2x.$ Expanding the left-hand side, we have 
```math
(1+x)^2=1+2x+x^2. \qquad (1)
```
  We know that 
```math 
1+2x+x^2\geq 1+2x+0, \qquad (2)
``` 
since $x^2\geq 0$ no matter what $x$ is.  Combining (1) and (2), we get $(1+x)^2\geq 1+2x$. $\qquad \square$


***


### Example 2: prove that if $0\leq x\leq y$, then $x^2\leq y^2$.

**Proof.**  Assume
```math
0\leq x\leq y  \qquad (1)
```  

Multiplying each side of (1) by $x$, we get $0\cdot x \leq x x \leq xy$, since $x\geq 0$.  This simplifies to $0\leq x^2\leq xy$.  

Multiplying each side of (1) by $y$, we get $0\leq xy \leq y^2$.  So we have $x^2\leq xy$ and $xy\leq y^2$, which combine to give us $x^2\leq y^2$.  This completes the proof.  $\qquad \square$
***








