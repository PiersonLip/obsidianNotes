---
status: stub
---
# Regularized Regression 
--- 
A [[fitted model]] which is very similar to [[linear regression]], however it adds a penalty term which helps prevent over-fitting.
## Penalties 
---
### Ridge
λ · Σβ²
Shrinks coefficients, but keeps all variables  
LASSO

λ · Σ\|β\|
Shrinks coefficents, but can shrink *some to zero*, which means that it has feature selection
### Elastic Net 
Mix of both