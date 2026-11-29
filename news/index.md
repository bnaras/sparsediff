# Changelog

## sparsediff 0.10.0

- The bundled SparseDiffEngine moves from 0.6.1 to 0.10.0, the release
  that ‘sparsediffpy’ 0.10.x and ‘CVXPY’ 1.9.4 use. Since 0.8.0 the
  engine keeps its sparse linear algebra in a separate library,
  ‘sparsediff_linalg’ (0.7.0 here), which is bundled with it.
- Fixed: a parametric problem re-evaluated after
  [`sd_update_params()`](https://bnaras.github.io/sparsediff/reference/sparsediff-problem.md)
  returned values computed from the old parameter values when the
  parameter sat under
  [`sd_hstack()`](https://bnaras.github.io/sparsediff/reference/sparsediff-affine.md)
  or
  [`sd_vstack()`](https://bnaras.github.io/sparsediff/reference/sparsediff-affine.md)
  (engine fix [\#113](https://github.com/bnaras/sparsediff/issues/113)).
  For a modeling layer this meant that re-solving such a parametric
  nonlinear problem after changing a parameter returned the previous
  solution, reported as optimal.
- Fixed: wrong Hessians when one expression node is used by several
  parents, in
  [`sd_add()`](https://bnaras.github.io/sparsediff/reference/sparsediff-affine.md),
  [`sd_elementwise_mult()`](https://bnaras.github.io/sparsediff/reference/sparsediff-bivariate.md)
  and
  [`sd_matmul()`](https://bnaras.github.io/sparsediff/reference/sparsediff-bivariate.md)
  (engine fixes
  [\#159](https://github.com/bnaras/sparsediff/issues/159),
  [\#169](https://github.com/bnaras/sparsediff/issues/169)). A shared
  node is now also evaluated once per pass, not once per parent
  ([\#172](https://github.com/bnaras/sparsediff/issues/172)).
- Faster: initializing the derivatives of a problem with many
  constraints (22 s to 0.3 s for 4000 scalar constraints), and
  [`sd_power()`](https://bnaras.github.io/sparsediff/reference/sparsediff-elementwise.md)
  avoids `pow()` for squares and reciprocals
  ([\#171](https://github.com/bnaras/sparsediff/issues/171)).
- New atoms
  [`sd_atan()`](https://bnaras.github.io/sparsediff/reference/sparsediff-elementwise.md)
  and
  [`sd_atan2()`](https://bnaras.github.io/sparsediff/reference/sparsediff-bivariate.md).
- New
  [`sd_jacobian_eval()`](https://bnaras.github.io/sparsediff/reference/sparsediff-oracle.md),
  [`sd_hessian_eval()`](https://bnaras.github.io/sparsediff/reference/sparsediff-oracle.md),
  [`sd_jacobian_csr()`](https://bnaras.github.io/sparsediff/reference/sparsediff-oracle.md)
  and
  [`sd_hessian_csr()`](https://bnaras.github.io/sparsediff/reference/sparsediff-oracle.md):
  evaluate and read the compressed-sparse-row derivatives as separate
  steps, as in ‘sparsediffpy’ 0.10. Every low-level ‘sparsediffpy’
  0.10.0 function has an `sd_*` counterpart
  ([`?sparsediff`](https://bnaras.github.io/sparsediff/reference/sparsediff-package.md)).
- [`sd_log()`](https://bnaras.github.io/sparsediff/reference/sparsediff-elementwise.md),
  [`sd_entr()`](https://bnaras.github.io/sparsediff/reference/sparsediff-elementwise.md),
  [`sd_tan()`](https://bnaras.github.io/sparsediff/reference/sparsediff-elementwise.md)
  and
  [`sd_atanh()`](https://bnaras.github.io/sparsediff/reference/sparsediff-elementwise.md)
  now require a variable as their argument, as the engine does since
  0.7.0; a composite argument is an error. A modeling layer introduces a
  variable for it, as ‘CVXPY’ and ‘CVXR’ do.
- [`sd_prod()`](https://bnaras.github.io/sparsediff/reference/sparsediff-reduction.md),
  [`sd_prod_axis_zero()`](https://bnaras.github.io/sparsediff/reference/sparsediff-reduction.md)
  and
  [`sd_prod_axis_one()`](https://bnaras.github.io/sparsediff/reference/sparsediff-reduction.md)
  now check that their argument is a variable; the error used to come
  later, when the derivatives were initialized, without naming the atom.
- Fixed:
  [`sd_quad_over_lin()`](https://bnaras.github.io/sparsediff/reference/sparsediff-bivariate.md)
  returned wrong derivatives, with no error, when its denominator was a
  composite expression, a vector, or the numerator itself. The
  denominator must be a scalar variable different from the numerator,
  and anything else is now an error.

## sparsediff 0.6.1

CRAN release: 2026-10-06

- The bundled SparseDiffEngine moves from 0.3.0 to 0.6.1, the release
  that ‘sparsediffpy’ 0.6.x and ‘CVXPY’ 1.9.3 use. From this release on,
  the package version matches the bundled engine version.
- Fixed: a parametric problem re-evaluated after
  [`sd_update_params()`](https://bnaras.github.io/sparsediff/reference/sparsediff-problem.md)
  could return values computed from the old parameter values (engine fix
  [\#107](https://github.com/bnaras/sparsediff/issues/107)). For a
  modeling layer this meant that re-solving a parametric nonlinear
  problem after changing a parameter returned the previous solution,
  reported as optimal.
- Fixed: selecting entries with repeated indices in
  [`sd_index()`](https://bnaras.github.io/sparsediff/reference/sparsediff-affine.md)
  (for example a quadratic objective over a symmetric variable) could
  crash R with a bus error when the Jacobian or Hessian was evaluated
  (engine fix [\#105](https://github.com/bnaras/sparsediff/issues/105)).
- New
  [`sd_quad_form_dense()`](https://bnaras.github.io/sparsediff/reference/sparsediff-matrix.md):
  the quadratic form with a dense constant or parametric matrix. The
  parametric form follows
  [`sd_update_params()`](https://bnaras.github.io/sparsediff/reference/sparsediff-problem.md).
  [`sd_quad_form()`](https://bnaras.github.io/sparsediff/reference/sparsediff-matrix.md)
  keeps its signature and still takes a sparse constant matrix.
- Every ‘sparsediffpy’ 0.6.1 function now has an `sd_*` counterpart that
  calls the same engine routine with the same arguments; the name map is
  on the package help page
  ([`?sparsediff`](https://bnaras.github.io/sparsediff/reference/sparsediff-package.md)).
  New:
  [`sd_left_kron()`](https://bnaras.github.io/sparsediff/reference/sparsediff-matrix.md)
  and
  [`sd_right_kron()`](https://bnaras.github.io/sparsediff/reference/sparsediff-matrix.md)
  (Kronecker products, used by the next CVXPY release), the
  compressed-sparse-row derivative accessors
  [`sd_jacobian()`](https://bnaras.github.io/sparsediff/reference/sparsediff-oracle.md),
  [`sd_get_jacobian()`](https://bnaras.github.io/sparsediff/reference/sparsediff-oracle.md),
  [`sd_init_hessian()`](https://bnaras.github.io/sparsediff/reference/sparsediff-oracle.md),
  [`sd_hessian()`](https://bnaras.github.io/sparsediff/reference/sparsediff-oracle.md)
  and
  [`sd_get_hessian()`](https://bnaras.github.io/sparsediff/reference/sparsediff-oracle.md),
  and
  [`sd_get_expr_dimensions()`](https://bnaras.github.io/sparsediff/reference/sparsediff-getters.md)
  /
  [`sd_get_expr_size()`](https://bnaras.github.io/sparsediff/reference/sparsediff-getters.md).
  [`sd_rel_entr()`](https://bnaras.github.io/sparsediff/reference/sparsediff-bivariate.md)
  now dispatches on operand size like `make_rel_entr`.
- Fixed:
  [`sd_init_hessian_coo()`](https://bnaras.github.io/sparsediff/reference/sparsediff-oracle.md)
  crashed R when called before the Jacobian was initialized; it now
  initializes the Jacobian first.
- [`sd_rel_entr()`](https://bnaras.github.io/sparsediff/reference/sparsediff-bivariate.md),
  [`sd_rel_entr_first_scalar()`](https://bnaras.github.io/sparsediff/reference/sparsediff-bivariate.md)
  and
  [`sd_rel_entr_second_scalar()`](https://bnaras.github.io/sparsediff/reference/sparsediff-bivariate.md)
  now check that their arguments are two different variables, which the
  engine requires; other arguments overflowed a heap buffer (found with
  AddressSanitizer).
- The BLAS shim gains `cblas_ddot`, which the 0.6.1 engine calls.
- Fixed: the package failed to compile on Linux systems with glibc 2.36
  or older (for example Debian 12), because `_GNU_SOURCE` was defined
  too late for `fopencookie()`. It is now set on the compiler command
  line.
- Documentation: the sparse matrix arguments of
  [`sd_quad_form()`](https://bnaras.github.io/sparsediff/reference/sparsediff-matrix.md)
  and
  [`sd_left_matmul()`](https://bnaras.github.io/sparsediff/reference/sparsediff-matrix.md)
  /
  [`sd_right_matmul()`](https://bnaras.github.io/sparsediff/reference/sparsediff-matrix.md)
  are compressed-sparse-row arrays, and the dense `data` arguments are
  row-major. Earlier documentation said compressed-sparse-column and
  column-major. The grouped help pages now have usage sections (flagged
  by current R-devel).
- The package now has a ‘testthat’ test suite.

## sparsediff 0.4.0

CRAN release: 2026-06-08

- First CRAN release, bundling SparseDiffEngine 0.3.0.
