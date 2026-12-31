# MathLab Pro implementation status

## Implemented in this source snapshot
- Recursive-descent parser for one-variable real expressions.
- Arithmetic, powers, constants `pi`/`e`, and elementary trigonometric/logarithmic functions.
- Numeric evaluation and 2D sampled plotting.
- Symbolic first derivative generation for supported expression forms.
- Composite trapezoid integral estimate, sign-change root candidates, and stationary-point candidates.
- Unit tests for parser precedence, evaluation, derivative rules, integral estimate, extrema classification and invalid intervals.
- GitHub Actions workflow for JVM unit tests and debug APK assembly.

## Mathematical scope and limitations
- Derivative output is an unevaluated expression tree; it is not canonicalized or algebraically simplified.
- `abs(u)` derivative is represented by `u/abs(u)` and is undefined at `u=0`.
- The general `u(x)^v(x)` derivative uses logarithmic differentiation and assumes the real-valued domain where `u(x)>0`.
- Root search detects sign changes; even-multiplicity roots can be missed unless a sample lands exactly on the root.
- Extrema are grid-based stationary-point candidates, not certified extrema; narrow features may be missed.
- Trapezoid integration is an approximation and is withheld if the grid encounters an invalid/non-finite value. This does not prove integrability.
- No symbolic antiderivative, formal proof engine, complete domain/range solver, limit/continuity engine, 3D renderer, or inverse model identification is claimed.
- No APK is claimed until the GitHub Actions build actually succeeds.

## Build
Run `gradle :app:testDebugUnitTest :app:assembleDebug` with JDK 17 and Gradle 8.9.
