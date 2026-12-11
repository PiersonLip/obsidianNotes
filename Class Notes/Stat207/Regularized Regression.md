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

**Lambda is a penalty strength variable**

## Question Approach
---

**Step 1 — Identify the goal:** Is the goal _prediction_ or _feature selection_ (identifying important variables)?

**Step 2 — Check for correlated predictors:** Look at the correlation heatmap. High correlations between predictors → LASSO behaves unpredictably (picks one arbitrarily). Elastic Net handles this better.

**Step 3 — Match method to situation:**

- Want to keep all variables → **Ridge**
- Want feature selection, low correlation → **LASSO**
- Want feature selection, **high correlation** among predictors → **Elastic Net**

**Step 4 — Choose λ via cross-validation:** Pick the λ with the **highest mean test-fold R²**

## Python implemenation 
--- 
Before fitting a regularized regression we most normalize everything. Specifically to having a mean of 0 with a std of 1.

We do this with the function StandardScaler()