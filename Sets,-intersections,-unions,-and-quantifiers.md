Objectives

I. Determine whether an element belongs to a given intersection or union of sets.

II. Interpret the symbols $\bigcap_{n=1}^\infty A_n$ and $\bigcup_{n=1}^\infty A_n$ in terms of quantifiers.

### 1. Review of set concepts from Math 300

Often numbers are defined in terms of set membership, and sets are often defined using intersection and union.  In Math 300 you saw that the following operations and relations are defined for two sets $A$ and $B$:

* Intersection: $A\cap B$ is the set of elements $x$ satisfying $x\in A$ and $x\in B$ simultaneously
* Union: $A\cup B$ is the set of elements $x$ satisfying $x\in A$ or $x\in B$ (recall that "or" is inclusive).
* Subset: " $A\subseteq B$ " is the statement that every element of $A$ is also an element of $B$.
* " $A$ and $B$ are **disjoint** " means that $A\cap B=\varnothing$.

The empty set, denoted $\varnothing$, or $\{\}$, is the (unique) set with no elements.

To prove $A=B$, one must prove that $A\subseteq B$ and $B\subseteq A$.

For example: the intervals $(2,5)$ and $[1,4]$ are subsets of $\mathbb R$.

Their intersection $(2,5)\cap [1,4]$ is the set $\\{x: x\in (2,5) \text{ and } x\in [1,4]\\}$, which simplifies to $(2,4]$.

Their union $(2,5)\cup [1,4]$ is the set $\\{x : x\in (2,5) \text{ or } x\in [1,4]\\}$, which simplifies to $[1,5)$.

### 2. Quantifiers

Being able to take unions and intersections of *sequences* of sets provides powerful methods for defining numbers.

Here is a sequence of sets, **indexed** by the natural numbers.

$A_1 = \\{1\\}$, $A_2 = \\{1, 2\\}$, $A_3 = \\{1,2,3\\}$, ...

In general, $A_n:= \\{k\in \mathbb N : 1\leq k\leq n\\}$.  We'll use these sets in Example 1 and 2 below.

We can form unions such as $\bigcup_{n=1}^{4} A_n$, meaning $A_1\cup A_2\cup A_3\cup A_4$ and intersections such as $\bigcap_{n=1}^{3} A_n$, meaning $A_1\cap A_2 \cap A_3$.

***

### Example 1.  
With the sets $A_1, A_2, \dots$ defined above,

(a) Determine whether $3\in A_1\cup A_2\cup A_3\cup A_4$. 
(b) Determine whether $3\in A_1\cap A_2\cap A_3$.  
(c) Determine whether $1\in A_1\cap A_2\cap A_3$.

**Solution.** (a) $3\in A_3$, so $3\in A_1\cup A_2\cup A_3\cup A_4$.

(b) $3\notin A_1\cap A_2\cap A_3$, since $3\notin A_2$.

(c) $1\in A_1\cap A_2\cap A_3$, since $1\in A_1$, $1\in A_2,$ and $1\in A_3$.

***
### Definition 1 (intersection and union for sequences of sets)

Given any sequence of sets $A_1$, $A_2$, $A_3$, $\dots$ indexed by the natural numbers, we will **define** their union $\bigcup_{n=1}^\infty A_n$ to be the set $\\{x: \text{ there exists an } n\in \mathbb N \text{ such that } x\in A_n\\}$.  

Likewise we define their intersection $\bigcap_{n=1}^\infty A_n$ to be $\\{ x: \text{ for all } n\in \mathbb N, x\in A_n\\}$.

***

### Example 2.

With the sequence of sets $A_n = \\{1,\dots,n\\}$ defined above, 

(a) Determine whether $50\in \bigcup_{n=1}^\infty A_n$. 
 
(b)  Determine whether $50\in \bigcap_{n=1}^\infty A_n$.

(c) Determine whether $1\in \bigcap_{n=1}^\infty A_n$.

**Solution.** (a) $50\in \bigcup_{n=1}^\infty A_n$, since there is at least one $n$ (namely $n=50$) such that $50\in A_{n}$.

(b) $50\notin \bigcap_{n=1}^\infty A_n$, since there is at least one $n$ such that $50\notin A_n$.  To be specific, $50\notin A_{3}$.

(c) $1\in \bigcap_{n=1}^\infty A_n$, since $1\in A_n$ for every $n\in \mathbb N$.

***Warning*** it is tempting to try to interpret the symbol " $\bigcap_{n=1}^\infty$ " in terms of limits.  Resist this temptation!

***

### Example 3.

Suppose $B_1, B_2, B_3, \dots$ is a sequence of subsets of $\mathbb Z$.  Simplify the following statements in terms of quantifiers (without the symbols $\bigcup$ or $\bigcap$).

(a) $10\in \bigcup_{n=1}^\infty B_n$

(b) $10\in \bigcap_{n=1}^\infty B_n$

(c) $\bigcap_{n=1}^\infty B_n= \varnothing$

**Solution.** These statements simplify as follows:

(a) There exists $n$ such that $10\in B_n$.

(b) For all $n\in \mathbb N$, $10\in B_n$

(c) For all $x\in \mathbb Z$, $x\notin \bigcap_{n=1}^\infty B_n$.  Further simplifying: for all $x\in \mathbb Z$, there exists $n\in \mathbb N$ such that $x\notin B_n$.



