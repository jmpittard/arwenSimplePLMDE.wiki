Robustness - automatic checking that pressure(pstar) at Riemann interface is between pressure(pL) and pressure(pR). If not need to restart step with a reduced courant number. Can I wind the calculation all the way back to t0 if there is a problem during the corrector step? Do I need to store another full grid array to do this??

Cooling - see also Tokman (2006, J Comp. Phys 213, 748) - exponential cooling scheme.

Characteristic tracing - can this be done with MHD? Yes, but it is advisable not to (it introduces source terms and is much more complicated). Although the original Athena paper advocated characteristic tracing, it still did a predictor-corrector step (Stone et al. 2008). However, Stone et al. (2009) advocate using simpler primitive montonized differences, and avoiding characteristic limiting and tracing. (Arwen v1.1 uses predictor/corrector).

Arwen notes:

v0.6b uses zro etc, and no faces.
v1.0/1.1 uses local and global grids. The local grid contains cells and faces. It uses gridlets, prim, cons, cell and face structures.

v1.0 - no axis problem
v1.1 - includes MHD and k-eps

stellarcluster/SSCwind.../ARWENv1.0 - fixes some bugs in v1.0/1.1 in arwen.


