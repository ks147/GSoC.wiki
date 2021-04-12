## Improving DomainMatrix class and Matrices module

## Table of Contents
- [About Me](#about-me)
  - [Personal Information](#personal-information)
  - [Personal Background](#personal-background)
  - [Programming Skills](#programming-skills)

- [Contributions to SymPy](#contributions-to-sympy)
  - [Pull Requests](#pull-requests)
  - [Issues](#issues)

- [The Project](#the-project)
  - [Problem and Motivation](#problem-and-motivation)
  - [Theory ](#theory)
    - [Bareiss Algorithm](#bareiss-algorithm1)
    - [Sparse Fraction-Free Algorithm](#sparse-fraction-free-algorithm2)
    - [Dense v/s Sparse](#dense-vs-sparse-representation)
    - [Jordan Normal Form](#jordan-normal-form)
    - [Matrix Exponential](#matrix-exponential)
- [Timeline](#timeline)

- [References](#references)
<p>&nbsp;</p>

## About Me

### Personal Information
Heading | Details
--------|--------
**Name**                  |   Kartik Sethi
**University**            |   [Indian Institute of Technology, Guwahati](http://www.iitg.ac.in/)
**Email**                 |   kartiks31416@gmail.com
**GitHub/Gitter**     |   [Kartik Sethi](https://github.com/ks147)
**LinkedIn**              |   [Kartik Sethi](https://www.linkedin.com/in/kartik-sethi-iit-guwahati/)
**Timezone**              |   IST (UTC+5:30)




### Personal Background
I am Kartik Sethi, currently enrolled in a four-year B.Tech program at the Indian Institute of Technology, Guwahati. I am majoring in Mathematics and Computing. I have prior experience as an SDE intern at IBM and as a quantitative researcher in a startup. I am currently in my 8th semester of college; I have an extensive math background due to my degree and have taken the following courses in recent times.

- [Matrix Computations](https://github.com/ks147/MA423_Matrix_Computations)
- Abstract Algebra (Covering Domains, Rings, Fields, etc.)
- Real and Complex Analysis
- [Numerical Analysis of ODEs and PDEs](https://github.com/ks147/MA322_Scientific-Computing)

I have been drawn to open source communities and open-source softwares for a while now and really wanted to make a meaningful contribution to the world of open-source. I have a unique background in mathematics and numerical computing, as result of which I feel I can make valuable contributions to Sympy

### Programming Skills
* I work on _Ubuntu 20.04.2.0 LTS (Focal Fossa)_. I prefer _PyCharm_ as my
text editor for working on Python projects. 
* I have been programming for about 5 years. I am proficient in _C/C++_, _Python_, _R_ and _Matlab_. My [GitHub
Page](https://github.com/ks147) has details about all the projects I've taken up.


<p>&nbsp;</p>

## Contributions to Sympy

### Pull Requests
- Merged
  - [#21146](https://github.com/sympy/sympy/pull/21146) Allows internal representation of DomainMatrix to be both sparse and dense
  - [#20992](https://github.com/sympy/sympy/pull/20992) Added Documentation to DomainMatrix class
  - [#21015](https://github.com/sympy/sympy/pull/21015) Added function zeros to DomainMatrix class
  - [#20922](https://github.com/sympy/sympy/pull/20922) Implemented function returning Wilkinson Matrix
  - [#20911](https://github.com/sympy/sympy/pull/20911) Implemented function returning upper and lower triangular part of a matrix 
  - [#20829](https://github.com/sympy/sympy/pull/20829) Implemented Upper Hessenberg Decomposition
  - [#20761](https://github.com/sympy/sympy/pull/20761) Implemented Singular Value Decomposition
  - [#20651](https://github.com/sympy/sympy/pull/20651) Implemented Matrix Student's t-distribution
  - [#20607](https://github.com/sympy/sympy/pull/20607) Implemented Logit Normal distribution
- Open
  - [#21163](https://github.com/sympy/sympy/pull/21163) Added Documentation for SDM class
  - [#21106](https://github.com/sympy/sympy/pull/21106) Added function ones to DomainMatrix,DDM and SDM class 
  - [#21060](https://github.com/sympy/sympy/pull/21060) Improving `Matrix.LUdecomposition()` using `DomainMatrix.lu()` 


### Issues
- [#20961](https://github.com/sympy/sympy/issues/20961) Complete Singular Value Decomposition
- [#20990](https://github.com/sympy/sympy/issues/20990) Domain Matrix convert_to function unable to convert from QQ to RR 

## The Project

### Problem and Motivation
The aim is to improve the DomainMatrix class and use the functionality of DomainMatrix class to improve algorithms implemented in [Matrix](https://docs.sympy.org/latest/modules/matrices/index.html) module of Sympy. I was motivated by issue [#20987](https://github.com/sympy/sympy/issues/20987). I feel I have the experience and expertise to improve this module.

List of things I intend to implement/improve
- Add `DomainMatrix.__getitem__` for slicing and element access
  using this function, add other utilities like:
  - `DomainMatrix.diag()`, which returns diagonal elements of a matrix
  - `DomainMatrix.upper_triangular()` and `DomainMatrix.lower_triangular()` which returns the upper and lower triangular part of a Matrix
  - `DomainMatrix.permute()`, which returns a permutation of rows/columns of the given input matrix
  - `DomainMatrix.transpose()`, returns the transpose of a matrix.
  
- Implement Bareiss algorithm for `DomainMatrix.det`
- Implement Sparse Fraction Free algorithm
- Add a mechanism for deciding between dense and sparse representation.
- Implement Jordan Normal Form for DomainMatrix class
- Improve Matrix Exponential using Jordan Normal form of DomainMatrix class
- Figure out methods that are faster for DomainMatrix and transport those methods to the Matrix module to improve the speed of computation.
- Improve Documentation of `DomainMatrix`, `DDM` class, and `Domains`
### Theory

#### Bareiss Algorithm[1]
Given a matrix of integers, we wish to compute the determinant using a method
that does not introduce fractions. This fraction-free algorithm makes perfect sense for a symbolic math library where we usually want to avoid working with floats. Fraction-free algorithms like Bareiss ensure that any divisions that occur during computation are exact.
The algorithm is given by Figure 1. labelled Bareiss Algorithm.

![Bareiss Algorithm](./images/Bareiss_algo.png)


#### Sparse Fraction Free Algorithm[2][3]

The algorithm is a fraction-free Gaussian elimination for Sparse Matrices. It is essentially modified Bareiss's algorithm for sparse matrices.

![SFF_1](./images/SFF_1.png)
![SFF_2](./images/SFF_2.png) 

I will be working on completing the following [PR](https://github.com/sympy/sympy/pull/9133) on this algorithm

#### Dense v/s Sparse Representation

Some of the matrix algorithms scale very poorly for large matrices, with time complexity ~ O(n^3). There is a way to speed up the calculation if we know the matrix is sparse i.e., most of the entries are 0. There is no fixed criteria for a matrix to be classified as sparse, but usually when the number of non-zero entries is ~ O(m + n), where m is the number of columns and n = the number of rows. The number of zero-valued elements divided by the total number of elements (e.g., m * n for an m × n matrix) is sometimes referred to as the sparsity of the matrix. The compressed sparse row format  (CSR, CRS or Yale format) for storing matrices classifies matrix as sparse only if the # of non-zero entries (NNZ) < (m*(n - 1)  - 1)/2. There is no fixed criteria to classify a matrix as sparse, I'll be working with a mentor to come up with a clear cut definition that works well with sympy's internal representation of a matrix.



#### Jordan Normal Form

A matrix T can be decomposed as J = P^-1 T P, where P is an invertible matrix and J is a block diagonal matrix.

![JCF_1](./images/JCF_1.png)

The general algorithm for getting this decomposition of a matrix is given by
![JCF_2](./images/JCF_2.png)

#### Matrix exponential

We can calculate the matrix exponential in many different ways. One of the ways to do so is using the Jordan Normal Form.

Suppose that for a matrix X, X = P J P^-1, J is the Jordan Form of X.
![Mat_exp](./images/Mat_exp.png)

## Timeline

I can easily give 7-8 hours to work on Sympy everyday throughout the summer. I will be free throughout May - August. I'll also continue to contribute throughout the month of April as I have several ideas for new PRs and some pending PRs I want to improve and hopefully get merged.

### Community Bonding

I will use this time to learn more about Sympy's DomainMatrix and Domain classes and also try and figure out which all functions in the `Matrix` module could benefit from using `DomainMatrix`.

### Week 1,2,3 (June 7 - June 27)

I will implement the following
- `DomainMatrix.__getitem__` and some other important functions like `DomainMatrix.diag()`, `DomainMatrix.upper_triangular()`, `DomainMatrix.lower_triangular()`
  `DomainMatrix.transpose()`.
- Improve the Documentation for `DomainMatrix` class,`DDM` class and `Domains`
- Figure out and implement a criteria for assigning Sparse or Dense representation to a Matrix

### Week 4,5,6 (June 28 - July 18)

- Implement Bareiss Fraction Free algorithm for Domain Matrix class
- Implement Sparse Fraction Free algorithm for Domain Matrix class and Matrix module

### Week 7,8, 9 (July 19 - August 8)

- Implement Jordan Normal form for DomainMatrix class
- Improve Matrix exponential using Jordan Normal form of DomainMatrix class

### Week 10 (August 9 - August 15)
- Buffer week 

## References 

- [FRACTION-FREE METHODS FOR DETERMINANTS, Deanna Richelle Leggett][1]
- [Sparse Fraction Free Algorithm pull request][2]
- [Fraction free Gaussian elimination for Sparse Matrices][3]
- Undergraduate texts in mathematics) Sheldon Axler - Linear Algebra Done Right-Springer (1997) p183-187
- [https://math.stackexchange.com/questions/2322755/jordan-form-step-by-step-general-algorithm][4]
- [https://en.wikipedia.org/wiki/Matrix_exponential][5]
- [https://en.wikipedia.org/wiki/Sparse_matrix][6]

[1]: https://aquila.usm.edu/cgi/viewcontent.cgi?article=1001&context=masters_theses
[2]: https://github.com/sympy/sympy/pull/9133
[3]: https://www.eecis.udel.edu/~saunders/papers/sffge/it5.ps
[4]: https://math.stackexchange.com/questions/2322755/jordan-form-step-by-step-general-algorithm
[5]: https://en.wikipedia.org/wiki/Matrix_exponential
[6]: https://en.wikipedia.org/wiki/Sparse_matrix