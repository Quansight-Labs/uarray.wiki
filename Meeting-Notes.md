## 2018.09.17 Raggedness in Psi Calculus
Question: Are we trying to map between ragged arrays and contiguous memory?

What if limit to fixed dimensionality but variable shapes? Vectors of vectors.
This could cover most cases. If we do this, we could just store offsets. 

But maybe there aren't applications of more general case, because software doesn't support it. So maybe if we
create software that supports this then people will use it.

The most general case is where the arrangement of arrays is completely random. But in applications you usually have some order.

Types are like sub arrays. Integers with different bit widths are like sub arrays of bits. 