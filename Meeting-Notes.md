## 2018.09.17 Raggedness in Psi Calculus
Question: Are we trying to map between ragged arrays and contiguous memory?

What if limit to fixed dimensionality but variable shapes? Vectors of vectors.
This could cover most cases. If we do this, we could just store offsets. 

But maybe there aren't applications of more general case, because software doesn't support it. So maybe if we
create software that supports this then people will use it.

The most general case is where the arrangement of arrays is completely random. But in applications you usually have some order.

Types are like sub arrays. Integers with different bit widths are like sub arrays of bits. 

## 2018.10.25 Meeting

Actions:  

 * Going to bi-weekly meeting for the larger discussion

Other Decisions:
 
 * We need to produce a pattern for how to port the NumPy ecosystem to uarray -- show examples and lead
 * We will work to get that pattern defined by the end of the year
 * Going to have separate discussions for: 
    * Relationship to category theory (David C and Tony F)
    * NumPy API --> Defined uarray subset (Travis and Hameer and Pearu)
    * NumPy Ecosystem (PyData, SciPy, etc) as Operations build-out (Travis, Saul, Pearu, Hameer)
    * MatchPy development (Saul, etc.)
 * Keep discussion public
 * Use XND has an example for how to port SciPy code to uarray

There was a lot of discussion about the generality of what we are working on and continuing work on helping each other with a common vocabulary.

We hypothesize that the concept of an array as "shape, psi-function, and mtype" with optimized implementations and generalized ufuncs is the foundation of an array protocol.

The "matchpy" rule-reduction mechanism with Operations serving as "QFunctions" continues to hold water.
