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

### Keyword search

Find a function using a keyword. 

```r
??transpose
apropos("time")
 [1] ".difftime"              "[.difftime"             "*.difftime"            
 [4] "/.difftime"             "as.data.frame.difftime" "as.difftime"           
 [7] "as.double.difftime"     "difftime"               "format.difftime"       
[10] "gc.time"                "is.numeric.difftime"    "ISOdatetime"           
[13] "Math.difftime"          "mean.difftime"          "Ops.difftime"          
[16] "print.difftime"         "print.proc_time"        "proc.time"             
[19] "setSessionTimeLimit"    "setTimeLimit"           "strftime"              
[22] "strptime"               "Summary.difftime"       "Sys.time"              
[25] "Sys.timezone"           "system.time"            "time"                  
[28] "timestamp"              "units.difftime"         "units<-.difftime"      
[31] "unix.time"              "xtfrm.difftime"
```

### Remove variables

```r
# all = TRUE removes variables starting with '.' too.
rm(list = ls( all = TRUE))

# remove variables except some
# keep only 'a' and 'b'
ls()
[1] "a" "b" "c" "d" "e" "f" "g"
rm(list = setdiff(ls(), c('a', 'b')))
ls()
[1] "a" "b"
```

### Combine vectors in an alternating way

```r
x <- c(1, 3, 5, 7)
y <- c(2, 4, 6, 8)
c(rbind(x, y))
[1] 1 2 3 4 5 6 7 8
c(matrix(c(x, y), 2, byrow = T))
[1] 1 2 3 4 5 6 7 8
```

### Testing for missing values

```r
x <- c(1,7,1,3,NA, 10)
!all(complete.cases(x))
[1] TRUE
any(is.na(x))
[1] TRUE
```

### Vector comparison

Given two vectors `a` and `b`, for each element in `a`, find the max element in `b` which is smaller than it.

```r
a <- c(5, 10, 13, 19, 23)
b <- c(1, 4, 7, 9, 15)
c <- outer(a, b, ">") 
b[rowSums(c)]
[1]  4  9  9 15 15
```

### Debugging

```r
browser()
debug()
trace()
traceback()
recover()
options(error = recover)
options(warn=2)
```

### Comment out multiple lines

```r
if (0){
   code ...
   code ...
+ }
```

### Check whether a value returned is integer(0)

```r
x <- 1:5
which(x==6)
integer(0)
length(which(x==6)) == 0
[1] TRUE
```

### Get size of an object

```r
object.size(sleep)
1776 bytes
```

### Testing for floating point numbers

```r
isTRUE(all.equal(1/3, 0.333))
[1] FALSE
isTRUE(all.equal(1/3, 0.3333333))
[1] FALSE
isTRUE(all.equal(1/3, 0.33333333)
[1] TRUE

all.equal(1/3, 0.3)
[1] "Mean relative difference: 0.1"
all.equal(1/3, 0.33)
[1] "Mean relative difference: 0.01"
all.equal(1/3, 0.333)
[1] "Mean relative difference: 0.001"
```

### Difference between & and && operators

# & is elementwise comparison, && only evaluates the first elements 
c(1,1,0,0) & c(0,1,0,1)
[1] FALSE  TRUE FALSE FALSE
c(1,1,0,0) && c(0,1,0,1)
[1] FALSE
```


