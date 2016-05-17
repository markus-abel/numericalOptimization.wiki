# Welcome to the Numerical Optimization wiki!

The idea of this project is teaching about analytical and numerical optimization. 
It documents the progress and subprojects within the course analytical and numerical optimization 
at Potsdam University, summer term 2016. The language of this repo is English, if this is a problem, please complain!
In the following, a (still random) collection of issues follwos which should be structured and extended during summer term. The main course activity will be at the end-of term, where we will have an intense 3 day block of calculating and programming. 

The lecturers idea is to first give an introduction about analytical methods (basically Lagrange formalism), followed quickly by concrete problems to be solved jointly by use of computers. The language chosen for the course is Python, however, C++ or other programming skills might be integrated when dedicated tasks are carefully prepared.

## weblinks and literature on numerical optimization
 * [Collection of Python Numerical and Scientific Libs ](https://wiki.python.org/moin/NumericAndScientific)
 * [Wikipedia Collection](https://en.wikipedia.org/wiki/List_of_algorithms#Optimization_algorithms)
 * [Nocedahl and Wright](http://home.agh.edu.pl/~pba/pdfdoc/Numerical_Optimization.pdf). I am not so sure if this link is legal, please double-check
 * [Langtangen Primer on Scientific Programming with Python](http://hplgit.github.io/primer.html/doc/pub/half/book.pdf)
 
## prerequisites for programming

The following refers to command-line editing. If wanted, tools can be used.

 * install miniconda. With unbuntu you can use 

``` sudo apt-get install -y miniconda3 ```
 * install git
``` sudo apt-get install -y git ```

 * Checkout this repo

``` git clone https://github.com/markus-abel/numericalOptimization.git ```
 * search the _devtools_ directory and execute 

```conda create python=3.5 --name numopt --yes  --file requirements.txt   ```

This will create an environment named numopt. Now, read about python environments at
[this link](http://conda.pydata.org/docs/using/envs.html) 
or [this link](http://docs.python-guide.org/en/latest/dev/virtualenvs/)

* Read more about git at [this page](https://www.atlassian.com/git/tutorials/) or any other tutorial/book you find and like.

## projects and course content
 The content can be various. The Lecturer himself is interested in learning about 
 * expectation-maximization, coding and decoding, this involves many biological problems like DNA decoding
 * Maximum Entropy methods (Gradient search, hill-climber)
 * Monte-Carlo methods in general
 * optimization with constraints



