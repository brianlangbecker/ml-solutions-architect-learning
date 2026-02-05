# Machine Learning Fundamentals Cheat Sheet
## Core Concepts & Algorithms

---

## WHAT IS MACHINE LEARNING?

**Simple Definition**: Building algorithms that find patterns in data to make predictions, without being explicitly programmed.

**Key Concept**: ML doesn't actually 'learn' - it finds mathematical formulas that work well on training data and hopefully generalize to new data.

**What “generalize” really means**:
- You care about performance on *new* data drawn from the same (or similar) distribution as your training data.
- Real-world failures often come from **distribution shift** (the world changes, users change, sensors drift).

**Common ML vocabulary (in plain English)**:
- **Features (X)**: Inputs you know at prediction time (age, clicks, transaction amount).
- **Label/target (y)**: The output you want (churn yes/no, price, fraud).
- **Model**: A parameterized function mapping X ->y.
- **Training**: Choosing parameters that minimize a loss on training data.
- **Inference**: Using the trained model to make predictions.

**Common pitfalls (especially in business)**:
- **Data leakage**: Using information at training time that won’t exist at prediction time.
- **Target leakage**: A special case where a feature directly encodes the answer.
- **Spurious correlations**: “Works” in historical data but breaks in production.

**Resources**:
- Google ML Crash Course (high-level + practical): https://developers.google.com/machine-learning/crash-course
- Stanford CS229 (classic ML course materials): https://cs229.stanford.edu/
- *An Introduction to Statistical Learning* (free book + labs): https://www.statlearning.com/

---

## TYPES OF LEARNING

### 1. **Supervised Learning** (Most Common)
- **What**: Learning from labeled examples (input + correct output)
- **Goal**: Predict labels for new, unseen examples
- **Two Types**:
  - **Classification**: Predict categories (spam/not spam, fraud/not fraud, customer churn)
  - **Regression**: Predict numbers (house prices, sales forecast, customer lifetime value)

**Most business use cases are supervised**: Customer churn prediction, demand forecasting, fraud detection.

### 2. **Unsupervised Learning**
- **What**: Learning from unlabeled data
- **Goal**: Find hidden patterns or structure
- **Common Uses**: 
  - Clustering (customer segmentation)
  - Dimensionality reduction (simplifying complex data)
  - Anomaly detection (fraud, network intrusion)

**Use case**: Exploratory analysis when you don't know what you're looking for yet.

### 3. **Semi-Supervised Learning**
- Mix of labeled and unlabeled data (usually many unlabeled, few labeled)

### 4. **Reinforcement Learning**
- Game playing, robotics - less common in business
- Agent learns by trial and error to maximize reward

### 5. **Self-Supervised Learning** (very common in modern ML)
- **What**: Create “labels” from the data itself (e.g., predict missing words/pixels)
- **Why**: Lets you train on massive unlabeled datasets, then fine-tune on smaller labeled data
- **Examples**: Language models, vision transformers, representation learning

### 6. **Weak Supervision / Noisy Labels**
- **What**: Labels exist but are imperfect (heuristics, rules, crowd labels)
- **Why**: Often the realistic path in industry when perfect labels are expensive

**Resources**:
- scikit-learn overview of supervised vs unsupervised: https://scikit-learn.org/stable/tutorial/basic/tutorial.html
- Wikipedia: Supervised learning: https://en.wikipedia.org/wiki/Supervised_learning
- Wikipedia: Unsupervised learning: https://en.wikipedia.org/wiki/Unsupervised_learning
- Sutton & Barto (RL textbook, free online): http://incompleteideas.net/book/the-book-2nd.html

---

## FUNDAMENTAL ALGORITHMS

### **1. Linear Regression** (Regression)

**What**: Predicts a number using a straight line (or hyperplane in multiple dimensions)

**Formula**: `y = wx + b`
- w = weights (slope)
- b = bias/intercept
- x = input features

**Loss Function**: Mean Squared Error (MSE)

**When to Use**: 
- Simple, interpretable baseline
- Linear relationships between features and target

**Example**: Predicting house prices based on square footage and number of bedrooms

**Advantages**:
- Fast to train
- Easy to interpret
- Good baseline model

**Disadvantages**:
- Only captures linear relationships
- Sensitive to outliers

**Key Insight**: Rarely overfits, easy to explain to stakeholders

**Extra details**:
- **Assumptions** (often violated in practice, but useful to know): linear relationship, independent errors, constant variance (homoscedasticity), and low multicollinearity.
- **Diagnostics**: residual plots (non-linearity), QQ plot (non-normal errors), leverage/Cook’s distance (influential points).
- **Regularized cousins**:
  - **Ridge** (L2) helps when features are correlated.
  - **Lasso** (L1) can zero-out coefficients (feature selection).
  - **Elastic Net** mixes both.

**Resources**:
- scikit-learn linear models (OLS/Ridge/Lasso): https://scikit-learn.org/stable/modules/linear_model.html
- ISLR book (Linear Regression chapter): https://www.statlearning.com/
- StatQuest: Linear Regression (intuitive explanations): https://www.youtube.com/@statquest

---

### **2. Logistic Regression** (Classification)

**What**: Predicts probability between 0 and 1 using sigmoid function

**How It Works**:
1. Compute linear combination: `z = wx + b`
2. Apply sigmoid: `sigmoid(z) = 1 / (1 + e^(-z))`
3. Output is probability of positive class
4. Decision: If probability > 0.5 ->predict positive

**Loss Function**: Log loss (cross-entropy)

**When to Use**: 
- Binary classification
- Need probabilities, not just yes/no

**Example**: Will customer churn? Will loan default? Is email spam?

**Advantages**:
- Simple, interpretable
- Outputs calibrated probabilities
- Works well with linearly separable data

**Disadvantages**:
- Only linear decision boundaries
- Struggles with complex patterns

**Key Insight**: Great when you need probabilities, not just classifications

**Extra details**:
- **Decision threshold is not always 0.5**: choose a threshold based on business costs (false positives vs false negatives).
- **Regularization matters** (especially with many features):
  - L2 is a common default; L1 can yield sparse (more interpretable) models.
- **Multiclass**: often handled via **one-vs-rest** or **multinomial (softmax)** variants.
- **Calibration**: logistic regression often produces reasonably calibrated probabilities, but you should still validate calibration.

**Resources**:
- scikit-learn LogisticRegression docs: https://scikit-learn.org/stable/modules/linear_model.html#logistic-regression
- Wikipedia: Logistic regression: https://en.wikipedia.org/wiki/Logistic_regression
- StatQuest: Logistic Regression: https://www.youtube.com/@statquest

---

### **3. Decision Tree** (Classification & Regression)

**What**: Tree of if-then-else rules based on features

**How It Works**:
1. Start with all data at root node
2. Find feature and threshold that best separates classes (minimizes impurity)
3. Split data into two groups based on that rule
4. Repeat recursively for each group
5. Stop when reaching stopping criteria

**Impurity Metrics**:
- **Gini Impurity**: Probability of incorrect classification
- **Entropy**: Measure of disorder/uncertainty

**Stopping Criteria**:
- Maximum depth reached
- Minimum samples per leaf
- No improvement in purity

**When to Use**: 
- Need interpretability
- Have categorical features
- Non-linear relationships

**Example**: 
```
If credit_score > 700:
    If income > $50k:
        Approve loan
    Else:
        Reject loan
Else:
    Reject loan
```

**Advantages**:
- Very interpretable (can visualize the tree)
- Handles categorical features naturally
- No feature scaling needed
- Captures non-linear relationships

**Disadvantages**:
- Easily overfits (grows too deep)
- Unstable (small data changes ->completely different tree)
- Biased toward features with many values

**Key Insight**: Foundation for more powerful ensemble methods

**Extra details**:
- **Pruning** (or limiting depth) is the main way to control overfitting.
- **Split criteria**:
  - Classification: Gini/entropy
  - Regression: MSE/MAE
- **Interpretability trick**: focus on top splits and a shallow “surrogate tree” if the full tree is too deep.

**Resources**:
- scikit-learn DecisionTree docs: https://scikit-learn.org/stable/modules/tree.html
- Wikipedia: Decision tree learning: https://en.wikipedia.org/wiki/Decision_tree_learning
- ISLR (Tree-based methods chapter): https://www.statlearning.com/

---

### **4. Random Forest** (Classification & Regression)

**What**: Ensemble of many decision trees that vote on predictions

**How It Works** (Bagging approach):
1. **Bootstrap**: Create N random samples with replacement from training data
2. **Build Tree**: For each sample, build a decision tree
   - At each split, only consider random subset of features (typically sqrt(n))
3. **Aggregate**: 
   - Classification: Majority vote across all trees
   - Regression: Average prediction across all trees

**Key Concepts**:
- **Bagging**: Bootstrap + Aggregating
- **Feature Randomness**: Each split only considers subset of features
- **Out-of-Bag (OOB)**: ~1/3 of data not used in each bootstrap sample, can estimate accuracy

**Why It Works**:
- Different trees make different mistakes
- Averaging many trees reduces variance (overfitting)
- Randomness creates diverse trees ->wisdom of crowds

**Hyperparameters**:
- **n_estimators**: Number of trees (100-500 typical, more is usually better)
- **max_depth**: Maximum depth of each tree
- **max_features**: Number of features to consider at each split (sqrt(n) for classification, n/3 for regression)
- **min_samples_leaf**: Minimum samples required at leaf node

**When to Use**:
- Need high accuracy
- Don't need perfect interpretability
- Have mixed feature types
- Want robust model with little tuning

**Example**: Predicting customer churn - combines many weak signals into strong prediction

**Advantages**:
- Very accurate (often best off-the-shelf algorithm)
- Reduces overfitting compared to single tree
- Handles missing data well
- Provides feature importance scores
- Works well with default settings
- Robust to outliers

**Disadvantages**:
- Less interpretable than single tree (black box)
- Slower to train and predict than linear models
- Can still overfit on very noisy data
- Larger model size (stores many trees)

**Key Insight**: "Wisdom of the crowd" - many mediocre trees together beat one perfect tree

**Extra details**:
- **Feature importance** in random forests can be misleading when features are correlated (importance “splits” across correlated features).
- **Permutation importance** is often a better sanity check than impurity-based importance.
- Random forests are strong baselines, but **gradient boosting** often wins on tabular data when tuned.

**Resources**:
- scikit-learn RandomForest docs: https://scikit-learn.org/stable/modules/ensemble.html#forests-of-randomized-trees
- Wikipedia: Random forest: https://en.wikipedia.org/wiki/Random_forest
- ISLR (Bagging & Random Forests): https://www.statlearning.com/

---

### **5. Support Vector Machine (SVM)** (Classification & Regression)

**What**: Finds the hyperplane that best separates classes with maximum margin

**Key Concepts**:
- **Margin**: Distance from hyperplane to nearest point of each class
- **Support Vectors**: The data points closest to the decision boundary
- **Goal**: Maximize the margin

**Soft-Margin SVM**: 
- Allows some misclassification to handle noise and non-separable data
- **Hyperparameter C**: Controls trade-off
  - Large C: Fewer misclassifications, smaller margin (risk overfitting)
  - Small C: More misclassifications, larger margin (better generalization)

**The Kernel Trick** (for non-linear data):
- **Linear kernel**: Straight line separation
- **Polynomial kernel**: Curved boundaries
- **RBF (Radial Basis Function)**: Very flexible, most common
  - Maps data to infinite dimensions
  - Can fit very complex decision boundaries

**When to Use**: 
- High-dimensional data (many features)
- Clear separation between classes
- Smaller datasets (<10k samples)

**Example**: Text classification, image classification, fraud detection

**Advantages**:
- Effective in high dimensions
- Memory efficient (only stores support vectors)
- Versatile (different kernels for different problems)

**Disadvantages**:
- Slow on large datasets (>10k samples)
- Sensitive to feature scaling (must normalize!)
- Black box with non-linear kernels
- Choosing right kernel and C is tricky

**Key Insight**: Powerful but requires careful tuning; great for smaller datasets

**Extra details**:
- **Scaling is non-negotiable**: standardize/normalize inputs or performance will suffer.
- **Gamma** (RBF kernel): controls how “wiggly” the decision boundary is.
  - Large gamma: very local influence (risk overfitting)
  - Small gamma: smoother boundary (risk underfitting)
- **Linear SVM** is often a great default for high-dimensional sparse data (e.g., TF-IDF text features).

**Resources**:
- scikit-learn SVM docs: https://scikit-learn.org/stable/modules/svm.html
- Wikipedia: Support-vector machine: https://en.wikipedia.org/wiki/Support_vector_machine
- StatQuest: SVM intuition: https://www.youtube.com/@statquest

---

### **6. k-Nearest Neighbors (kNN)** (Classification & Regression)

**What**: Predicts based on k closest training examples

**How It Works**:
1. Given new example, find k nearest neighbors in training data
2. Use distance metric (usually Euclidean distance)
3. **Classification**: Majority vote among k neighbors
4. **Regression**: Average value of k neighbors

**Choosing k**:
- k=1: Most flexible, high variance (overfits)
- k=large: Less flexible, high bias (underfits)
- Typical values: k=3, 5, 7
- Use odd k for binary classification (avoids ties)

**Distance Metrics**:
- **Euclidean**: sqrt(sum((x1 - x2)^2)) - Most common
- **Manhattan**: sum(|x1 - x2|) - Less sensitive to outliers
- **Cosine similarity**: For text/high-dimensional data

**When to Use**: 
- Simple problems
- Small-medium datasets
- Need quick baseline model

**Example**: Product recommendations, similar customer identification

**Advantages**:
- Simple, intuitive
- No training phase (instance-based learning)
- Adapts to new data easily

**Disadvantages**:
- Slow at prediction time (must search all training data)
- Doesn't scale to large datasets
- Sensitive to irrelevant features
- Requires feature scaling
- Memory intensive (stores all training data)
- Curse of dimensionality (fails in high dimensions)

**Key Insight**: "Lazy learner" - doesn't build a model, just memorizes training data

**Extra details**:
- **Weighted kNN**: closer neighbors get more vote (often improves performance).
- **Approximate nearest neighbors** (ANN) can make kNN viable at scale (but adds engineering complexity).
- For text/embeddings, **cosine distance** is often better than Euclidean.

**Resources**:
- scikit-learn NearestNeighbors / kNN docs: https://scikit-learn.org/stable/modules/neighbors.html
- Wikipedia: k-nearest neighbors algorithm: https://en.wikipedia.org/wiki/K-nearest_neighbors_algorithm
- StatQuest: kNN: https://www.youtube.com/@statquest

---

## ESSENTIAL ML CONCEPTS

### **The ML Workflow**
```
1. Business Problem Definition
   |
2. Data Collection
   |
3. Data Preparation (Cleaning, Integration) ← 80% of time!
   |
4. Exploratory Data Analysis (EDA)
   |
5. Feature Engineering
   |
6. Model Training (Try multiple algorithms)
   |
7. Model Evaluation (Choose best model)
   |
8. Model Deployment ->APIs, Batch Jobs
   |
9. Monitoring & Maintenance (Detect drift, retrain)
```

**Extra details**:
- **CRISP-DM** is a classic, business-first ML process model (still useful framing).
- **Data/versioning & reproducibility**: keep track of datasets, feature definitions, and experiment configs.
- **Monitoring** isn’t optional in production:
  - **Data drift** (features change)
  - **Concept drift** (relationship between features and target changes)
  - **Performance drift** (metrics degrade)

**Resources**:
- Wikipedia: CRISP-DM: https://en.wikipedia.org/wiki/Cross-industry_standard_process_for_data_mining
- Google guide on splitting data / avoiding leakage: https://developers.google.com/machine-learning/data-prep/construct/split-data
- scikit-learn: Pipelines (prevent leakage in preprocessing): https://scikit-learn.org/stable/modules/compose.html#pipeline

---

### **Overfitting vs. Underfitting**

**Underfitting (High Bias)**:
- **Problem**: Model too simple for the data
- **Symptom**: Poor performance on BOTH training and test data
- **Example**: Using linear model for curved relationship
- **Solutions**: 
  - Use more complex model
  - Add more features
  - Reduce regularization
  - Train longer

**Overfitting (High Variance)**:
- **Problem**: Model too complex, memorizes training data (including noise)
- **Symptom**: Great on training data, poor on test/validation data
- **Example**: Decision tree with 100 levels
- **Solutions**: 
  - Regularization
  - Simpler model
  - More training data
  - Cross-validation
  - Ensemble methods (Random Forests)
  - Early stopping

**The Sweet Spot**: Good fit - balances bias and variance

**Visual Test**: 
- Plot training error vs validation error over epochs/iterations
- If validation error increases while training error decreases ->overfitting

**Extra details**:
- **Learning curves** are the fastest way to diagnose bias vs variance:
  - Both train + val errors high ->underfitting / high bias
  - Train low, val high ->overfitting / high variance
- **Bias–variance tradeoff** is the underlying reason these problems happen.

**Resources**:
- Wikipedia: Bias–variance tradeoff: https://en.wikipedia.org/wiki/Bias%E2%80%93variance_tradeoff
- ISLR (Model assessment & selection): https://www.statlearning.com/

---

### **Regularization**

**What**: Penalizes model complexity to prevent overfitting

**How**: Adds penalty term to loss function

**Types**:

**L1 Regularization (Lasso)**:
- Penalty = lambda *sum(|weights|)
- Pushes some weights to exactly zero
- **Effect**: Automatic feature selection
- **Use when**: Want sparse model, only important features

**L2 Regularization (Ridge)**:
- Penalty = lambda *sum(weights^2)
- Shrinks all weights toward zero but not to zero
- **Effect**: Prevents any single feature from dominating
- **Use when**: All features potentially relevant

**Elastic Net**: Combination of L1 + L2

**Hyperparameter lambda (lambda)**: 
- Controls strength of regularization
- Large lambda: More regularization, simpler model
- Small lambda: Less regularization, more complex model
- lambda=0: No regularization (standard linear regression)

**Extra details (regularization beyond L1/L2)**:
- **Early stopping**: stop training when validation loss stops improving.
- **Dropout** (neural nets): randomly zero activations to reduce co-adaptation.
- **Data augmentation**: add transformed data (images/text) to reduce overfitting.
- **Feature selection**: remove weak/noisy features to reduce variance.

**Resources**:
- Wikipedia: Regularization (mathematics): https://en.wikipedia.org/wiki/Regularization_(mathematics)
- scikit-learn: Ridge/Lasso/ElasticNet: https://scikit-learn.org/stable/modules/linear_model.html

---

### **Cross-Validation**

**What**: Technique to assess how model generalizes to unseen data

**Why**: Single train/test split might be lucky/unlucky

**K-Fold Cross-Validation** (most common):
1. Split data into k equal parts (folds), typically k=5 or 10
2. For each fold i:
   - Train on all folds except i
   - Test on fold i
   - Record test score
3. Average the k test scores ->final estimate

**Advantages**:
- More reliable estimate of model performance
- All data used for both training and testing
- Reduces impact of random train/test split
- Helps detect overfitting

**When to Use**:
- Hyperparameter tuning
- Comparing different algorithms
- Small datasets (where single test set would be too small)

**Stratified K-Fold**: 
- Maintains class proportions in each fold
- Important for imbalanced datasets

**Extra details**:
- **Nested cross-validation**: best practice when you’re tuning hyperparameters and want an unbiased estimate.
- **Group-aware CV**: required when multiple rows come from the same entity (user, device, patient).
- **Time series CV**: use forward-chaining / rolling windows (never shuffle time).

**Resources**:
- scikit-learn: Cross-validation strategies: https://scikit-learn.org/stable/modules/cross_validation.html
- Wikipedia: Cross-validation (statistics): https://en.wikipedia.org/wiki/Cross-validation_(statistics)

---

### **Gradient Descent**

**What**: Algorithm to find optimal model parameters by minimizing loss function

**Analogy**: Imagine you're blindfolded on a mountain and want to reach the valley. You feel the slope around you and take a step downhill. Repeat until you reach the bottom.

**How It Works**:
1. Start with random parameter values
2. Calculate gradient (slope) of loss function at current position
3. Take step in opposite direction of gradient (downhill)
4. Repeat until convergence (gradient approximately 0)

**Formula**: 
```
theta_new = theta_old - alpha * gradient(L(theta))
```
- theta = parameters (weights)
- alpha = learning rate (step size)
- gradient(L) = gradient of loss function

**Learning Rate (alpha)**: 
- **Too large**: Might overshoot minimum, diverge
- **Too small**: Slow convergence, might get stuck
- Typical values: 0.001, 0.01, 0.1

**Variants**: 
- **Batch GD**: Uses all training data each step (slow but stable)
- **Stochastic GD (SGD)**: Uses one example at a time (fast but noisy)
- **Mini-batch GD**: Uses small batches (best of both, most common)
- **Adam, RMSprop**: Advanced variants that adapt learning rate

**Key Insight**: You don't implement this manually - libraries like scikit-learn handle it. But understanding it helps debug training issues.

**Extra details**:
- Many classic ML problems (linear/logistic regression) are **convex**, so gradient descent will find the global optimum (with proper conditions).
- Deep learning problems are usually **non-convex**, so optimization is more about finding a “good enough” minimum.
- **Feature scaling** often makes gradient descent converge much faster.

**Resources**:
- Wikipedia: Gradient descent: https://en.wikipedia.org/wiki/Gradient_descent
- CS229 notes (optimization / GD concepts): https://cs229.stanford.edu/

---

## EVALUATION METRICS

### **For Regression**:

**Mean Squared Error (MSE)**:
```
MSE = (1/n) * sum((y_true - y_pred)^2)
```
- Units: Squared units of target
- Penalizes large errors heavily (due to squaring)
- Always positive, 0 is perfect

**Root Mean Squared Error (RMSE)**:
```
RMSE = sqrt(MSE)
```
- Units: Same as target variable
- More interpretable than MSE
- Same scale as original data

**Mean Absolute Error (MAE)**:
```
MAE = (1/n) * sum(|y_true - y_pred|)
```
- Average absolute error
- Less sensitive to outliers than MSE
- More robust
- Units: Same as target

**R-squared Score (Coefficient of Determination)**:
```
R-squared = 1 - (SS_residual / SS_total)
```
- Range: (-infinity, 1]
  - 1.0 = Perfect prediction
  - 0.0 = Model as good as predicting mean
  - Negative = Model worse than predicting mean
- Represents proportion of variance explained

**Which to Use?**:
- **RMSE**: When large errors are particularly bad
- **MAE**: When all errors equally important
- **R-squared**: When want percentage of variance explained

**Extra metrics you’ll see in practice**:
- **MAPE** (Mean Absolute Percentage Error): easy to explain, but breaks near zero targets.
- **SMAPE**: a more stable percentage error variant.
- **Quantile loss / pinball loss**: when you care about predicting percentiles (e.g., P90 latency, demand upper bounds).

**Resources**:
- scikit-learn: Regression metrics: https://scikit-learn.org/stable/modules/model_evaluation.html#regression-metrics
- Wikipedia: Mean absolute percentage error: https://en.wikipedia.org/wiki/Mean_absolute_percentage_error

---

### **For Classification**:

**Confusion Matrix** (Foundation):
```
                    Predicted Positive | Predicted Negative
Actual Positive     TP (True Positive) | FN (False Negative)
                    [Hit]              | [Miss - Type II error]
                    
Actual Negative     FP (False Positive)| TN (True Negative)
                    [False alarm       | [Correct rejection]
                     Type I error]     |
```

**Example - Medical Test**:
- **TP**: Correctly diagnosed sick person
- **FP**: Diagnosed healthy person as sick (false alarm)
- **FN**: Missed sick person (dangerous!)
- **TN**: Correctly said healthy person is healthy

---

**Accuracy**:
```
Accuracy = (TP + TN) / Total
```
- "What percentage did I get right overall?"
- Range: [0, 1], higher is better

**Problem with Accuracy**: 
- Misleading with imbalanced data
- Example: 99% emails not spam ->predict "not spam" for everything = 99% accuracy but useless!

---

**Precision** (Positive Predictive Value):
```
Precision = TP / (TP + FP)
```
- "Of all my positive predictions, how many were correct?"
- "When I say positive, how often am I right?"
- **High precision**: Few false alarms

**When It Matters**: 
- False positives are costly
- Example: Spam filter - don't want to block important emails

---

**Recall** (Sensitivity, True Positive Rate):
```
Recall = TP / (TP + FN)
```
- "Of all actual positives, how many did I find?"
- "What percentage of actual positives did I catch?"
- **High recall**: Find most/all positives

**When It Matters**: 
- False negatives are costly
- Example: Cancer detection - don't want to miss cases

---

**Precision-Recall Trade-off**:
- Increasing threshold ->higher precision, lower recall
- Decreasing threshold ->higher recall, lower precision
- Can't maximize both simultaneously
- Example: To catch all fraud (high recall), flag more transactions, but more false alarms (low precision)

---

**F1-Score**:
```
F1 = 2 * (Precision * Recall) / (Precision + Recall)
```
- Harmonic mean of precision and recall
- Single number balancing both
- Range: [0, 1], 1 is perfect
- **Use when**: Need balance, can't prioritize one over other

**Why Harmonic Mean?**: Punishes extreme values more than arithmetic mean

---

**Specificity** (True Negative Rate):
```
Specificity = TN / (TN + FP) = 1 - FPR
```
- "Of all actual negatives, how many did I correctly identify?"
- Less commonly used than precision/recall

---

**ROC Curve** (Receiver Operating Characteristic):

**What**: Plot showing classifier performance across all thresholds

**Axes**:
- **X-axis**: False Positive Rate = FP / (FP + TN)
- **Y-axis**: True Positive Rate (Recall) = TP / (TP + FN)

**How It Works**:
1. Start with classifier that outputs probabilities (e.g., logistic regression)
2. Vary classification threshold from 0 to 1
3. For each threshold:
   - Calculate TPR and FPR
   - Plot point
4. Connect points to form curve

**Perfect Classifier**: 
- Curve hugs top-left corner (TPR=1, FPR=0)

**Random Classifier**: 
- Diagonal line from (0,0) to (1,1)

---

**AUC (Area Under ROC Curve)**:

**What**: Single number summarizing ROC curve

**Range**: [0, 1]
- **1.0**: Perfect classifier
- **0.9-1.0**: Excellent
- **0.8-0.9**: Good
- **0.7-0.8**: Fair
- **0.6-0.7**: Poor
- **0.5**: Random guessing (diagonal line)
- **<0.5**: Worse than random (you inverted the labels!)

**Interpretation**: 
- Probability that model ranks random positive example higher than random negative example

**Advantages**:
- Threshold-independent (single number)
- Works well with imbalanced classes
- Easy to compare models

**When to Use**: 
- Comparing different models
- Class imbalance
- Don't know optimal threshold yet

---

**Which Metric to Use?**

| Scenario | Best Metric |
|----------|-------------|
| Balanced classes, equal costs | Accuracy, F1 |
| False positives very costly | Precision |
| False negatives very costly | Recall |
| Need overall model comparison | AUC-ROC |
| Severe class imbalance | F1, Precision-Recall, AUC |
| Need interpretable probability | Log loss |

**Key Question**: "What does failure cost?" determines your metric.

**Extra details**:
- **Precision–Recall (PR) curve** is often more informative than ROC when positives are rare (fraud, disease).
- **Log loss** evaluates the quality of *probabilities* (not just the final class).
- **Calibration** matters when you take actions based on predicted probability (pricing, risk, prioritization).
- **Threshold selection**: treat threshold as a business decision, not a technical default.

**Resources**:
- scikit-learn: Classification metrics (ROC/PR/F1/log loss): https://scikit-learn.org/stable/modules/model_evaluation.html#classification-metrics
- Wikipedia: Precision and recall: https://en.wikipedia.org/wiki/Precision_and_recall
- Wikipedia: ROC curve: https://en.wikipedia.org/wiki/Receiver_operating_characteristic

---

## TRAIN/VALIDATION/TEST SPLIT

### **The Three Sets**:

**1. Training Set** (~60-80%):
- Used to train/fit the model
- Model learns patterns from this data

**2. Validation Set** (~10-20%):
- Used to tune hyperparameters
- Select best algorithm
- Early stopping
- Can be replaced by cross-validation

**3. Test Set** (~10-20%):
- Final unbiased assessment
- **NEVER touch during development!**
- Only use once at the very end
- Simulates real-world performance

**Why Three?**: 
- **Training**: Learn patterns
- **Validation**: Pick best model without overfitting to test set
- **Test**: Unbiased estimate of real performance

**Alternative Approach**: 
- Train/test split (80/20)
- Use cross-validation on training set for hyperparameter tuning
- Final evaluation on test set

**Extra details (how splits go wrong in real projects)**:
- **Time series**: split by time, not random (train on the past, validate/test on the future).
- **Groups/entities**: ensure the same user/patient/device doesn’t appear in both train and test.
- **Imbalanced classification**: use stratified splits so class ratios stay consistent.

**Resources**:
- scikit-learn: train_test_split (and stratify): https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.train_test_split.html
- scikit-learn: TimeSeriesSplit: https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.TimeSeriesSplit.html

---

## FEATURE ENGINEERING

**What**: Transforming raw data into features that help models learn better

**Why It Matters**: 
- "Better features beat better algorithms"
- Can 10x model performance
- Where data scientists spend 60-80% of time

**Extra details (practical feature engineering)**:
- **Feature selection**:
  - Filter methods (correlation, mutual information)
  - Wrapper methods (recursive feature elimination)
  - Embedded methods (L1-regularized models, tree-based importance)
- **Text features**: bag-of-words / **TF-IDF** are strong baselines for many NLP tasks.
- **High-cardinality categoricals**: consider hashing trick, target encoding (careful with leakage), or learned embeddings.
- **Pipelines**: always fit preprocessing *only on training data* (then apply to val/test) to avoid leakage.

**Resources**:
- scikit-learn: Preprocessing (scaling/encoding): https://scikit-learn.org/stable/modules/preprocessing.html
- scikit-learn: Feature selection: https://scikit-learn.org/stable/modules/feature_selection.html
- scikit-learn: Pipelines & ColumnTransformer: https://scikit-learn.org/stable/modules/compose.html

---

### **Common Techniques**:

**1. One-Hot Encoding** (Categorical ->Numerical):
```
Color:
"Red"    ->[1, 0, 0]
"Yellow" ->[0, 1, 0]
"Green"  ->[0, 0, 1]
```
- Creates binary column for each category
- **Why**: Most algorithms need numbers
- **Watch out**: Too many categories ->too many columns

---

**2. Label Encoding** (Ordinal categories):
```
Size:
"Small"  ->1
"Medium" ->2
"Large"  ->3
```
- **Only use when**: Natural ordering exists
- Don't use for nominal categories (implies order that doesn't exist)

---

**3. Normalization** (Min-Max Scaling):
```
x_scaled = (x - min) / (max - min)
```
- Scales to [0, 1]
- **When**: Features have different scales
- **Algorithms that need it**: kNN, SVM, Neural Networks
- **Sensitive to outliers**: Yes

---

**4. Standardization** (Z-score):
```
z = (x - mean) / std
```
- Scales to mean=0, std=1
- **When**: Data approximately normal
- **Preserves**: Outlier information
- **Algorithms that need it**: Logistic Regression, SVM, Neural Networks
- **Better for**: Data with outliers

---

**5. Binning/Discretization**:
```
Age ->Age Groups:
25 ->"18-30"
45 ->"31-50"
65 ->"51+"
```
- Continuous ->Categorical ranges
- **Why**: Sometimes ranges matter more than exact values
- **Helps**: Linear models capture non-linearity
- Can lose information if bins too coarse

---

**6. Handling Missing Data**:

**Options**:
1. **Drop rows**: If <5% missing and large dataset
2. **Mean/median imputation**: Fill with average
   - Mean: For normal distributions
   - Median: Better with outliers
3. **Mode imputation**: Most common value (categorical)
4. **Forward/backward fill**: Time series
5. **Indicate missingness**: Add "is_missing" binary feature
6. **Advanced imputation**: Predict missing values using other features (KNN, MICE)

**Never**: Just fill with 0 unless 0 is meaningful

---

**7. Date/Time Features**:
```
Timestamp ->Extract:
- year, month, day
- day_of_week (0-6)
- hour, minute
- is_weekend (binary)
- is_holiday (binary)
- days_since_X
- time_of_day (morning/afternoon/evening/night)
```

**Cyclical Encoding** (for periodic features):
```
hour -> sin(2*pi * hour/24), cos(2*pi * hour/24)
month -> sin(2*pi * month/12), cos(2*pi * month/12)
```
- Captures cyclical nature (23:00 close to 00:00)

---

**8. Feature Interactions**:
```
price_per_sqft = price / square_footage
BMI = weight / height^2
```
- Create new features by combining existing ones
- Multiplication, division, addition
- Helps linear models capture interactions

---

**9. Polynomial Features**:
```
x -> x, x^2, x^3
x, y -> x, y, x^2, xy, y^2
```
- Creates non-linear features
- Helps linear models fit curves
- **Watch out**: Increases dimensions rapidly

---

**10. Log Transformation**:
```
x ->log(x)
```
- For right-skewed data (income, prices)
- Makes distribution more normal
- Reduces impact of outliers

---

## QUICK ALGORITHM SELECTOR

**Need interpretability?** ->Decision Trees, Linear/Logistic Regression  
**Have categorical features?** ->Decision Trees, Random Forest  
**High-dimensional (many features)?** ->SVM, Random Forest  
**Need probabilities?** ->Logistic Regression  
**Want simple baseline?** ->Linear Regression, kNN  
**Speed critical?** ->Linear models, avoid kNN  
**Large dataset (>100k)?** ->Random Forest, Gradient Boosting  
**Quick prototype?** ->Random Forest (good defaults)  
**Best accuracy?** ->Try Random Forest and Gradient Boosting  
**Mixed data types?** ->Random Forest  

**Extra details (modern “default winners” on tabular data)**:
- **Gradient Boosting** (e.g., XGBoost/LightGBM/CatBoost) is frequently state-of-the-art for structured/tabular data.
- For linear-ish problems with lots of sparse features (ads/text), **regularized linear models** and **linear SVMs** can be excellent.
- Always baseline with something simple first (logistic/linear regression) before jumping to complex models.

**Resources**:
- Wikipedia: Gradient boosting: https://en.wikipedia.org/wiki/Gradient_boosting
- scikit-learn: GradientBoosting (and related ensembles): https://scikit-learn.org/stable/modules/ensemble.html

---

## ONE-SENTENCE SUMMARIES

**Algorithms**:
- **Linear Regression**: Fit straight line to predict numbers
- **Logistic Regression**: Predict probability using sigmoid function
- **Decision Tree**: Series of if-then rules splitting data
- **Random Forest**: Many trees voting for robust prediction
- **SVM**: Find maximum-margin separating hyperplane
- **kNN**: Predict based on k closest training examples

**Concepts**:
- **Overfitting**: Memorizes training data, fails on new data
- **Underfitting**: Too simple, poor on all data
- **Regularization**: Penalize complexity to prevent overfitting
- **Feature Engineering**: Transform raw data into useful inputs
- **Gradient Descent**: Iteratively minimize loss by following slope
- **Cross-Validation**: Test on multiple splits for reliability
- **Precision**: Of positive predictions, how many correct?
- **Recall**: Of actual positives, how many found?
- **F1-Score**: Harmonic mean of precision and recall
- **AUC-ROC**: Overall classification performance measure

**Add-on one-liners worth knowing**:
- **Naive Bayes**: Fast probabilistic classifier, great baseline for text.
- **Gradient Boosted Trees**: Sequentially add small trees to correct mistakes; top-tier on tabular.
- **Neural Network**: Flexible function approximator; shines with unstructured data (text, images, audio).

**Resources**:
- scikit-learn: Naive Bayes: https://scikit-learn.org/stable/modules/naive_bayes.html
- *The Elements of Statistical Learning* (free, deeper theory): https://hastie.su.domains/ElemStatLearn/

---

## KEY TERMS GLOSSARY

**Data & Features**:
- **Feature**: Input variable (age, income, zip code)
- **Label/Target**: What we predict (price, churn yes/no)
- **Training Data**: Examples used to build model
- **Test Data**: Unseen examples for final evaluation
- **Feature Engineering**: Creating useful features from raw data

**Model Building**:
- **Training**: Process of building model from data
- **Inference/Prediction**: Using trained model on new data
- **Hyperparameters**: Settings before training (k in kNN, tree depth)
- **Parameters**: Values learned during training (weights in linear regression)

**Optimization**:
- **Loss Function**: Measures prediction errors
- **Cost Function**: Average loss over dataset
- **Gradient Descent**: Algorithm to minimize cost
- **Learning Rate**: Step size in gradient descent

**Model Types**:
- **Linear Model**: Uses straight line/plane
- **Non-linear Model**: Can fit curves
- **Ensemble**: Multiple models combined

**Algorithms**:
- **Decision Boundary**: Separator between classes
- **Margin**: Distance to nearest points (SVM)
- **Support Vectors**: Closest points to boundary (SVM)
- **Entropy**: Measure of uncertainty (decision trees)
- **Gini Impurity**: Alternative to entropy
- **Kernel Trick**: Makes SVM handle non-linear data
- **Bootstrap**: Random sampling with replacement
- **Bagging**: Bootstrap + aggregate
- **Out-of-Bag**: Data not in bootstrap sample

**Performance**:
- **Generalization**: Performance on new data
- **Overfitting**: Too complex, memorizes training data
- **Underfitting**: Too simple, misses patterns
- **Bias**: Systematic error (underfitting)
- **Variance**: Sensitivity to training data (overfitting)

**Deployment / real-world terms**:
- **Data leakage**: Information from the future (or target) sneaks into features.
- **Concept drift**: The relationship X->y changes over time.
- **Covariate shift**: The distribution of X changes over time.
- **Calibration**: Whether predicted probabilities match observed frequencies.
- **Explainability**: Understanding drivers of predictions (often via SHAP/partial dependence).

**Resources**:
- Wikipedia: Data leakage: https://en.wikipedia.org/wiki/Leakage_(machine_learning)
- Wikipedia: Concept drift: https://en.wikipedia.org/wiki/Concept_drift
- Wikipedia: Calibration (statistics): https://en.wikipedia.org/wiki/Calibration_(statistics)

---

## STUDY CHECKLIST

**Core Concepts**:
- [ ] Understand supervised vs unsupervised learning
- [ ] Know difference between classification and regression
- [ ] Explain overfitting and underfitting with examples
- [ ] Understand bias-variance tradeoff

**Algorithms** (for each, know):
- [ ] What it does in one sentence
- [ ] When to use it
- [ ] Main advantages and disadvantages
- [ ] One real-world example

**Metrics**:
- [ ] Calculate accuracy, precision, recall from confusion matrix
- [ ] Know when to use each metric
- [ ] Understand ROC and AUC concept
- [ ] Know regression metrics (RMSE, MAE, R-squared)

**Practical**:
- [ ] Understand train/validation/test split
- [ ] Know what cross-validation is and why
- [ ] Understand feature scaling (normalization vs standardization)
- [ ] Know how to handle missing data
- [ ] Understand one-hot encoding

**Math** (conceptual understanding):
- [ ] What gradient descent does
- [ ] What regularization does (L1 vs L2)
- [ ] How Random Forest uses bootstrap and voting

**Suggested practice (fastest way to internalize)**:
- Pick 1 dataset (e.g., Titanic / house prices / churn), and build:
  1) a linear/logistic regression baseline
  2) a tree-based model (random forest / gradient boosting)
  3) a simple preprocessing pipeline (impute + scale + encode)
- Plot learning curves and tune 1–2 hyperparameters with cross-validation.
- Write down: what failed, what helped, and how you avoided leakage.

**Resources**:
- Kaggle Learn (short, hands-on lessons): https://www.kaggle.com/learn
- scikit-learn: Getting started tutorials: https://scikit-learn.org/stable/getting_started.html

---

**Good luck learning!**
