## Submission

This release updates the bundled SparseDiffEngine C library from 0.6.1 to
0.10.0, the release that 'sparsediffpy' 0.10.x and 'CVXPY' 1.9.4 use. The
package version follows the engine version, so it moves from 0.6.1 to 0.10.0;
there are no releases in between.

Since 0.8.0 the engine keeps its sparse linear algebra in a separate library,
'sparsediff_linalg', which is bundled with it. It has the same authors and
license as the engine, and inst/COPYRIGHTS lists it.

The update fixes silently wrong results in the bundled engine: stale values
after a parameter update, and wrong Hessians when an expression is shared by
several parents.

## Test environments

* local macOS (aarch64), R 4.6.2: `R CMD check --as-cran`
* win-builder, R-devel
* Alpine Linux 3.24 (musl, gcc 15.2), R-devel r91005 built with the
  config.site of CRAN's musl checks: `R CMD check --as-cran`
* Fedora 44 (x86_64, gcc 16.2), R-devel r91005 built with gcc ASAN and UBSAN
  using the config.site of CRAN's memtests: `R CMD check --as-cran`

## R CMD check results

0 errors | 0 warnings | 0 notes on local macOS and on win-builder.

The two Linux containers each reported one WARNING, "compilation flags used",
listing only flags that come from the config.site R was built with. No
sanitizer reports.

## Downstream dependencies

None on CRAN. 'CVXR' lists 'sparsediff' in Enhances.
