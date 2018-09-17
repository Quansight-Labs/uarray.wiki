
* Dask (source: conversation w/ @mrocklin)
  * Optimize expressions before turning to graph (reduces size of graph, removes intermediaries) https://github.com/dask/dask/issues/2538 https://github.com/dask/dask/issues/3514 https://github.com/dask/dask/pull/3549 https://github.com/dask/dask/issues/746 https://github.com/dask/dask/pull/2608
  * More intelligent automatic chunking optimizations based on operations (https://github.com/dask/dask/issues/3864) (UK Met office might be interested in this) 
* xarray
  * Use for lazy operations to optimize https://github.com/pydata/xarray/issues/2298 https://github.com/pydata/xarray/pull/2302
* numba
  * support array optimizations on array like objects (source: conversation w/ @sklam) 
  * parallelization of array expressions https://github.com/numba/numba/issues/2432
* xnd
  * Generate optimized fused code outside of numba decorator
* probabilistic programming
  * Similar API to pymc4 (https://sharanry.github.io/post/eight-schools-model/) but not tied to tensorflow (can run on TF, numpy, pytorch)
* SciPy
  * scipy.stats, scipy.linalg, and scipy.optimize all being able to switch between GPU/CPU
* [datatable](https://github.com/h2oai/datatable) (API: https://github.com/h2oai/datatable/issues/696)
  * Optimize expression tree, use with other backends 
* [awkward-array](https://github.com/scikit-hep/awkward-array) (API: https://github.com/scikit-hep/awkward-array/blob/master/binder/array-types.ipynb)
  * Use with other backends