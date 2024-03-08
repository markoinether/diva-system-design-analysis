# Diva max share calculation v2

- [Getting share price](#Getting%20share%20price)
- [Getting max shares at given collateral](#Getting%20max%20shares%20at%20given%20collateral)
	- [Getting area under the curve](#Getting%20area%20under%20the%20curve)
		- [The Integral Setup](#The%20Integral%20Setup)
		- [Integrating the Function](#Integrating%20the%20Function)
		- [The Results](#The%20Results)
	- [Getting number of shares given collateral](#Getting%20number%20of%20shares%20given%20collateral)
		- [Getting max shares, for more than g(k) collateral](#Getting%20max%20shares,%20for%20more%20than%20g(k)%20collateral)
			- [Solving for g(x) for k shares](#Solving%20for%20g(x)%20for%20k%20shares)
				- [Getting the triangle - evaluate the Integral from 0 to $k$](#Getting%20the%20triangle%20-%20evaluate%20the%20Integral%20from%200%20to%20$k$)
				- [Simplifying](#Simplifying)
			- [Putting it all together](#Putting%20it%20all%20together)
		- [Getting max shares, for less than g(k) collateral](#Getting%20max%20shares,%20for%20less%20than%20g(k)%20collateral)
			- [Inverting the $g(x)$ function](#Inverting%20the%20$g(x)$%20function)
				- [formula with $k$ variable](#formula%20with%20$k$%20variable)
				- [Exact formula](#Exact%20formula)
			- [General calc with $n$ and $m$ variables using approximation (bisection method)](#General%20calc%20with%20$n$%20and%20$m$%20variables%20using%20approximation%20(bisection%20method))
- [Summary](#Summary)
	- [Recommendations](#Recommendations)
		- [recalculate  `getNumOfShares()` function](#recalculate%20%20%60getNumOfShares()%60%20function)
		- [Lookup table](#Lookup%20table)

## Getting share price 

The general function for getting share price is: 
$f(x) = ax+b$


This is the general shape of the function: 

![B1hhs1Z.jpg](https://i.imgur.com/B1hhs1Z.jpg)

It is always a triangle plus rectangle.

Let's look at the properties we wish to get: 
- at $x=k,f(x) = m$ where $m$ is the minimal share price.
- at $x = 0, f(x) = m + n$ where $m$ is the minimal share price and $n$ is the max addition, such that $m+n = maxSharePrice$

What does these properties tell us about the function itself? 

Let's plug in the numbers: 
$f(0) = a0+b = b$
$f(0) = b = m + n$

This implies that we need to set $b$ equal to $maxSharePrice$
Also we know that $b = m + n$ 

Let's evaluate the function at $x=k$. We know that that this is the pivotal point where $f(x) = m$, the min share price. 

$f(k) = ak+b = ak+m+n$

We can clearly see, that for the function to equal $m$. $ak$ and $n$ need to cancel out: 

$ak + n = 0$,
$a = -n/k$ 

This gives us the final function: 
$b = m + n$
$a = -n/k$ 

$f(x) = ax+b = (-n/k)x + (m+n)$

or for better readability: 

$f(x) = -\frac{n}{k}x + m + n$

where $n$ is the height of the triangle, $m$ is the height of the rectangle or a $minSharePrice$. 

## Getting max shares at given collateral

### Getting area under the curve
First we need to integrate the function $f(x) = -\frac{n}{k}x + m + n$ from $0$ to $k$, to get the collateral level at any given $x$ lower or equal to $k$. 



#### The Integral Setup

The integral of $f(x)$ from 0 to $k$ is:

$$
\int_{0}^{k} \left( -\frac{n}{k}x + m + n \right) dx
$$

#### Integrating the Function

Let's break it down into parts and integrate each separately:

1. **Integrate $ -\frac{n}{k}x $**: 
   $$
   \int -\frac{n}{k}x dx = -\frac{n}{k} \cdot \frac{x^2}{2} = -\frac{n}{2k}x^2
   $$

2. **Integrate $ m $**: 
   $$
   \int m dx = mx
   $$

3. **Integrate $ n $**: 
   $$
   \int n dx = nx
   $$

#### The Results

Combining all parts, the integrated function f(x) is g(x):


$$g(x) = -\frac{n}{2k}x^2 + mx + nx$$


This result gives collateral needed, given $x$. 
However, we need to get what is $x$ equal to, since we need to know what is the $x$ at any level of collateral. 


### Getting number of shares given collateral

We know by definition, that the share price function $f(x)$ changes it's phase after $k$th share. Thus we can find a given collateral at $k$, and simply treat all collateral larger than $g(k)$ to be the sum of g(k) plus the the delta of collateral and $g(k)$ divided by $minSharePrice$ $m$. 
$(collateral-g(k))/m$
Thus for any collateral larger than $g(k)$ in our example 15, the final number of shares given collateral will be: 
$k+(collateral-g(k))/m, \quad  \forall collateral \geq g(k)$
#### Getting max shares, for more than g(k) collateral 

We get this by simply evaluating g(k): 

$$g(x) = -\frac{n}{2k}x^2 + mx + nx$$
##### Solving for g(x) for k shares
###### Getting the triangle - evaluate the Integral from 0 to $k$

Plugging in the upper limit $k$ and subtracting the result of plugging in the lower limit at $0$ (which simply results in $0$ for all terms except the constant):

$$
\left( -\frac{n}{2k}k^2 + mk + nk \right) - \left( 0 \right) = -\frac{n}{2}k + mk + nk
$$

###### Simplifying

$$
-\frac{nk}{2} + mk + nk = \left( m + n - \frac{1}{2}n \right)k = \left( m + \frac{1}{2}n \right)k
$$


The integral of $f(x)$ that we defined as $g(x) = -\frac{n}{k}x + m + n$ from $0$ to $k$ is $\left( m + \frac{1}{2}n \right)k$

Thus we can say that: 

$$g(k) = \left( m + \frac{1}{2}n \right)k$$


##### Putting it all together

We know That there are two phases the function. Before $k$ it has a triangle shape and after that it is a horizontal line. 

Whenever collateral is lower than the integral at $k$ shares, the phase of the function changes just counting the $g(k)$ plus the amount of shares times $m$, $minimalSharePrice$

$g'(x) = g(k) + m*(x-k) , \quad  \forall x > g(k)$

substituting for $g(k)$: 

$g'(x) = \left( m + \frac{1}{2}n \right)k + m*(x-k),$    $\forall x > g(k)$


Given:
$n=0.1, m=0.1, k=100$

we see that

$$g(k) = \left( 0.1 + \frac{1}{2}0.1 \right)100 = 15$$

So we can have a condition, that whenever collateral is > 15, given shares will be 100 + remaining collateral divided by $m$, ($minSharePrice$)

example: 

collateral = 16 = 15 + 1 

$$15 => 100, 1 => 1/m = 10$$


#### Getting max shares, for less than g(k) collateral 

g(k) calculates collateral amount given shares, however, we want the reverse, thus we need to invert the function. 
##### Inverting the $g(x)$ function 

$$g(x) = -\frac{n}{2k}x^2 + mx + nx$$

###### formula with $k$ variable

Given:
$n=0.1, m=0.1$
$$g(x)=-\frac{1}{20}kx^2+0.2x$$
inverse:

$$g^{-1}(x) = -2\Big((\sqrt{k\left(-5x+k\right)}-k\Big), \quad  \forall x \leq 0.15k$$

$$g^{-1}(x) = 2k -2\Big(\sqrt{k\left(k-5x\right)}\Big), \quad  \forall x \leq 0.15k$$

###### Exact formula
Given:
$n=0.1, m=0.1, k=100$


$$g(x) = -\frac{x^2}{2000} + 0.2x$$

Inverting of the function: 


Since we are concerned only with range of $x<15$, we get: 

$g^{-1}(x) = 200 - \sqrt{2000} \cdot \sqrt{20 - x}, \quad  \forall x \leq 15$ 





##### General calc with $n$ and $m$ variables using approximation (bisection method)

Here is an example python implementation of getting the approximate result by bisection method which might be more gas efficient in some cases and gives us ability to also include $n$ and $m$ as variables. 


```python
def f(x):
    return -(x**2)/2000 + 0.2*x

def find_inverse(y, lower_bound=0, upper_bound=101, tolerance=1e-5, max_iterations=100):
    """
    Find the inverse of f(x) for a given y using the bisection method.
    
    :param y: The y-value for which to find the corresponding x-value.
    :param lower_bound: The lower bound of the domain of x.
    :param upper_bound: The upper bound of the domain of x.
    :param tolerance: The tolerance for the approximation of x.
    :param max_iterations: The maximum number of iterations to perform.
    :return: The x-value that corresponds to the given y-value.
    """
    lower_y, upper_y = f(lower_bound), f(upper_bound)
    if not (lower_y <= y <= upper_y or upper_y <= y <= lower_y):
        raise ValueError("The specified y-value is out of the function's range in the given domain.")
    
    for _ in range(max_iterations):
        midpoint = (lower_bound + upper_bound) / 2
        midpoint_y = f(midpoint)
        
        if abs(midpoint_y - y) < tolerance:
            return midpoint
        elif (midpoint_y < y and lower_y < upper_y) or (midpoint_y > y and upper_y < lower_y):
            lower_bound = midpoint
        else:
            upper_bound = midpoint
            
    return (lower_bound + upper_bound) / 2

# Example usage
m = 0.1
n = 0.1
k = 100
y_value = 1.55
x_value = find_inverse(y_value)
print(f"The x-value corresponding to y = {y_value} is approximately x = {x_value:.5f}")

```


## Summary 

We have got two functions, that define how much shares will operators get for their collateral. We have defined these function for both the general $k$ as well as for the specific base case of $k=100$. 

### Recommendations

#### recalculate  `getNumOfShares()` function
If we plan to set $k$ higher with the possibility to lower it later on, the most efficient way, to be to have function, that updates the `getNumOfShares()` function, whenever $k$ is updated. this could be function controlled by the DAO, e.g. `updateGetNumOfShares() onlyGovernance`. 
The alternative would be to have a general function, that always uses $k$. This will make it more costly for the operators to deposit collateral. 


#### Lookup table 
It is also feasible to have calculate a lookup table for distinct values (0.2, 0.4, 0.6, ... 15) that takes collateral and outputs num. of shares. This table will have $k$ entries, in the base case 100. The result would be, that  `getNumOfShares()` would be super cheap for operators to calculate, but we would first need to calculate and store this lookup table onchain, which is trivial, but could be costly. 




## Prada's function 

$$
c = f(n) = n \cdot C_0 \cdot \left[\frac{1-n}{2 \cdot D \cdot K} + 1 \right]\  \forall \ n \leq K
$$


$$
c = f(n) = \frac{C_0}{D}\cdot(n-K) + f(K) \ \forall \ n > K
$$
