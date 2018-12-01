- Other repos
  * https://github.com/davidbrochart/uarray
  * https://github.com/saulshanabrook/moa
  * https://github.com/hameerabbasi/arrayish
  * https://github.com/mrocklin/symbolic-array
  * https://github.com/coneoproject/COFFEE
  * https://github.com/cornellius-gp/gpytorch/blob/01cf8a298fc53fb77d30ee649fbac6cb8c54826e/gpytorch/lazy/lazy_tensor.py#L16
  * http://tensorly.org/stable/home.html


- [NEP 18 — A dispatch mechanism for NumPy’s high level array functions](http://www.numpy.org/neps/nep-0018-array-function-protocol.html)

- [[Numpy-discussion] Proposal to accept NEP-18, __array_function__ protocol](https://mail.python.org/pipermail/numpy-discussion/2018-August/078578.html)

- [Optimized Einsum: A tensor contraction order optimizer](https://github.com/dgasmith/opt_einsum)

- Blog posts by Matthew Rocklin
  - [Beyond Numpy Arrays in Python](http://matthewrocklin.com/blog/work/2018/05/27/beyond-numpy)
  - [Summer Student Projects 2018](http://matthewrocklin.com/blog/work/2018/03/20/summer-projects)

- [Massiv: Efficient Haskell Arrays featuring Parallel computation](https://github.com/lehins/massiv)

- Lenore Mullin 
  - [A Mathematics of Arrays](https://paperpile.com/app/p/5de098dd-606d-0124-a25d-db5309f99394)
  - [Effective data parallel computation using the Psi calculus](https://paperpile.com/app/p/ad22b033-10cc-0f45-8c1d-05014496baee) 

- MatchPy, pattern matching
  - [Python library](https://github.com/HPAC/matchpy)
  - ["Non-linear Associative-Commutative Many-to-One Pattern Matching with Sequence Variables" - Manuel Krebber](https://arxiv.org/abs/1705.00907)
  
 - Magne Haveraaen - head of [Bergen Language Design Laboratory](https://bldl.ii.uib.no/)
   - [Specification of Generic APIs, or: Why Algebraic May Be Better Than Pre/Post](https://www.ii.uib.no/~anya/papers/bagge-haveraaen-hilt14-apispec.pdf)
     - algebraic specifications have history in CS
     - [Specification techniques for data abstractions - 1975](http://csg.csail.mit.edu/CSGArchives/memos/Memo-117.pdf)
       - groups of operations can be partitioned by whether they create class we care about, transform it, or create other class. This corresponds to some of our taxonomy of NP methods, those operations which create NP arrays, transform them, or turn them into something else. Another good way to think about array library. We have operations that take things external and turn them into abstract arrays (reading existing data, creating lazily from sequence),  operations that transform arrays (MoA operations), and then operations which leave the system (writing to storage, making concrete). ![](https://user-images.githubusercontent.com/1186124/44615089-f3e1e680-a7fe-11e8-9075-d8990ff44691.png)
   - [An array API for finite difference methods.](https://paperpile.com/app/p/fc16d058-1ac9-0296-af0d-87e75234458d)
   
 - ["An Array-Oriented Language with Static Rank Polymorphism"](http://www.ccs.neu.edu/home/shivers/papers/rank-polymorphism.pdf)