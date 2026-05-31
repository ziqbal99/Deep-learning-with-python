## 2. Model Training

This cheat sheet summarizes four common supervised learning algorithms and when to use them.

### Logistic Regression
- **Use case:** Baseline for binary or multinomial classification when relationships are mostly linear.
- **Strengths:** Fast to train, interpretable coefficients, works well with standardized numeric features.
- **Tips:** Apply regularization (L1/L2), scale features, and check for multicollinearity.

### Decision Tree
- **Use case:** Non-linear decision boundaries and mixed numeric/categorical features without heavy preprocessing.
- **Strengths:** Captures interactions, easy to visualize, minimal feature scaling required.
- **Tips:** Limit depth, set minimum samples per split/leaf, and prune to avoid overfitting.

### Random Forest
- **Use case:** Strong general-purpose classifier/regressor that reduces variance of single trees.
- **Strengths:** Robust to noise, handles mixed feature types, provides feature importance.
- **Tips:** Tune number of trees, maximum depth, and the number of features considered at each split.

### XGBoost
- **Use case:** High-performance gradient-boosted trees for tabular data with complex patterns.
- **Strengths:** Regularization built-in, handles missing values, excels with thoughtful hyperparameter tuning.
- **Tips:** Start with learning rate, max depth, and number of estimators; monitor validation loss with early stopping.
