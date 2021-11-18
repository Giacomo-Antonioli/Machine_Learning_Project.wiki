The implemented Neural network is made of different submodules:
## Layers
The Layers class is the main building block of the given simulator. It implements a single layer of an MLP and specializes in two different types: a Dense layer and a Dropout layer. These two specializations both implement a forward_pass method to propagate the computation from the input to the output and also a backwards_pass method to propagate to the origin of the error.

## Initializers
In order to prevent layer activation output to explode or vanish some strategies to initialize both weights and biases were implemented. Each dense layer can choose between different strategies and apply different matrices' initialization heuristics. Some of the implemented heuristics are the constant initialization, the glorot_uniform, glorot_normal, and the he_normal, he_uniform.

## Error Functions
Loss functions are used by the simulator to measure the distance between the predicted value of the net and the target values of the labeled training set. These distance functions have been implemented in their normal form and in their derivative form in order to be used even during the back-propagation phase. To do this a Function class was created and specialized in a DerivableFunction class in order to access the needed version of the function at the needed time.

## Regularizations
Different regularization techniques were implemented in order to keep the overfitting phenomenon under control. Bot the Lasso regression and the Ridge regression were implemented as regularization functions to be given to each layer with a specific parameter as the penalty term. 

## Gradient Optimizers
Three different optimizers have been implemented during the project's development. These are:

- Stochastic Gradient Descent (SGD) with a learning rate and momentum parameter. Also, the Nesterov Accelerated Momentum method has been implemented and it can be toggled by a Boolean parameter. 
- Root Mean Square Propagation (RMSProp) with a learning rate, momentum, and rho parameter. This algorithm advantage is that it divides the learning rate for weight by a running average of the magnitudes of recent gradients for that weight.
- Adaptive Moment Estimation (Adam) with a learning rate, momentum, beta1, beta2, and epsilon parameter. This algorithm is for first-order gradient-based optimization of stochastic objective functions, based on adaptive estimates of lower-order moments.

All the optimizers have a method called optimize that cycles on the given epochs and check if the early stopping regularization is used. Then based on the batch_size it splits the training data-set into \frac{data\_set}{batch\_size} subsets and cycles on every subset. For each subset it propagates forward every input of the batch it accumulates the gradient and depending on the optimizer, it applies different regularization techniques. Successively the optimizer updates the biases and weights matrices of each dense layer. Once this is done, then it proceeds, if specified in the parameters, to the evaluation of the model using a validation data-set. Finally, it reports the results of all the epochs based on the specified loss and metric, of the training phase, and of the validation phase (if a validation data-set was fed to the model).




