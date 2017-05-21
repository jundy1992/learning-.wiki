发现了中文翻译版，挺好。http://www.36dsj.com/archives/22728
1.learning = representation + evalutation + optimation
Representation
  Instances: KNN/SVM
  Hyperplanes: Naive Bayes, Logistic regression
  Decision trees
  Sets of rules: Propositional rules, Logic programs
  Neural networks
  Graphical models: Bayesian networks, Conditional random fields
Evaluation
  Accuracy/Error rate
  Precision and recall
  Squared error
  Likelihood
  Posterior probability
  Information gain
  K-L divergence
  Cost/Utility
  Margin
Optimization
  Combinatorial optimization
     Greedy search, Beam search, Branch-and-bound
  Continuous optimation
     Unconstrained
        Gradient descent, Conjugate gradient, Quasi-Newton methods
     constrained
        Linear programming, Quadratic programming
2. split the training sets and the test sets specifically, do not contaminate the test data.
It's the generalization that counts!
3. "no free lunch" theorems. Without the assumptions of the data, all the models are the same.
4. overfitting
consider bias and variance. low bias and high variance may mean overfitting.
Strong false assumptions can be better than weak true ones, because a learner with the latter needs more data to avoid overfitting.
two ways try to avoid overfitting: add a regularization term, perform a statistical significance test before adding a structure, adding false discovery rate.