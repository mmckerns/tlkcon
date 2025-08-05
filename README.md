mystic: optimization constraints and scientific learning
=========================================================

The `mystic` framework enables the solving of difficult optimization problems through three major innovations: (1) plug-and-play component-based optimization algorithms, (2) the ability to dynamically construct and apply generalzed trnasforms, `K`, where `x' = K(x)`, and (3) workflows providing asynchronous execution and statefulness.

These features, in conjunction with supporting packages `pathos`, `pyina`, and `klepto`, can provide massively-parallel scalable workflows for quickly solving optimization problems in complex nonlinear spaces. `mystic` can be used to simplify non-convex optimization problems by transforming away nonlinearities through user-built kernel transforms

This talk demonstrates using `mystic` for constrained optimization and scientific machine learning. I will focus on how to create and use hard and soft constraints within mystic, and how to apply these constraints to optimization and machine learning problems. This talk assumes familiarity with mystic, but not with creating hard and soft constraints. I also assume familiarity with the use of decorators, but not the creation of new decorators.

In this talk, I'll discuss how the use of penalty functions and constraints can be used as transforms that enforce information within an optimization problem (including the training of a surrogate in machine learning). First, I'll demonstrate how to create a penalty function from a set of equalities and inequalities, provided either as a string of symbolic expressions or a sequence of functions. Then, I'll show how to combine penalty functions to create compound penalties, and further how these penalties can be used in an optimization context. I'll pivot from soft to hard constraints by showing several ways to produce hard constrains, including converting penalties to hard constraints. Hard constraints can be thought of providing a mapping or transform into a simpler coordinate space where the transform has been applied -- much like the notion of an operator on a set of all possible solutions. I'll demonstrate several way to produce compound constraints, using coupling mechanisms that assume independence of the individual constaints and thus can be applied sequentially (and is fast), and coupling mechanisms that do not assume the individual constraints are independent and thus need to be applied simultaneously (and is thus slower). I include a brief interlude on how to create decorators in python, which is how mystic constraints are implemented, before demonstrating how to create new constraint decorators in mystic. The talk closes with extending optimization constraints to machine learning, using `vectorize` to convert a constraint on the inputs to a constraint on the manifold defined by the feature set. Vectorized constraints can then be directly plugged into a `FunctionTransformer` from `sklearn`, and used as a transform in unsupervised learning.

The audience should gain an understanding of how to create and use penalties and constraints in mystic to augment their optimization and machine learning.



Content
---------

All talk content can be obtained from this repository either with
`git, or by downloading the repository content as a zip file.  If you use
git, you can clone this repostory with::

    $ git clone https://github.com/mmckerns/tlkcon.git


or, download and unzip the zipfile.



Requirements
--------------

To be able to run the examples, demos, and exercises in this talk,
the following packages must be installed::

    numpy >= 1.15.2,
    matplotlib >= 2.2.2,
    sklearn >= 0.20.0,
    dill >= 0.2.9,
    klepto >= 0.1.6,
    mystic >= 0.3.6


Installation
--------------

All packages can be installed with `pip`::

    >$ pip install setuptools
    >$ pip install numpy
    >$ pip install matplotlib
    >$ pip install sklearn
    >$ pip install klepto
    >$ pip install mystic


The `pip` installs of `numpy`, `matplotlib`, and `sklearn` often fail.
A more stable choice for installing these three packages is to use a
scientific python distribution such as `edm` or `conda`.

The final example in the talk requires `ouq\_models.py` and `emulators.py`.
Both can be obtained from the `examples3` folder of the `mystic` repository.
