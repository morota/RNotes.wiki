### Optimazation

Say we want to maximaize the following one parameter optimazation problem. f(k) = \binom{12}{k} * theta^k * (1-theta)^{12-k}. 

```r
# binomial 
k = 9:12
binom <- function(theta){
	     sum(choose(12,k)* theta^k * (1 - theta)^(12-k))
	 }

optimize(binom, c(0, 0.5), maximum=TRUE)
$maximum
[1] 0.4999542

$objective
[1] 0.07295374
```
In the two paramter optimazation problem: f = \lambda^5 * (\mu + \lambda)^4 * exp(\mu + 2*\lambda)

```r
x <- as.numeric()
> x[1] = "lam"
> x[2] = "mu"

model2 <- function(x){
             x[1]^5 * (x[1] + x[2])^4 * exp(-(x[2] + 2*x[1]))
          }

optim(c(1,1), model2, method="L-BFGS-B", lower=c(0,0), control=list(fnscale=-1))
$par
[1] 4.5 0.0

$value
[1] 93.38181

$counts
function gradient 
      12       12 

$convergence
[1] 0

$message
[1] "CONVERGENCE: REL_REDUCTION_OF_F <= FACTR*EPSMCH"
```
### Create empty vector and list

```r
a <- array()
b <- vector()
c <- list()
d <- vector(mode = "list")
'''
