On this page, we describe what you should know when you use mcfly. This manual should be understandable without too much knowledge of deep learning, although you should be familiar with the concepts of hidden layers, convolutional layers and recurrent layers. However, if mcfly doesn't give you a satisfactory model and you want to debug the models, a deep knowledge of deep learning really helps.

Some recommended reading to make you familiar with deep learning:
<TODO>
http://scarlet.stanford.edu/teach/index.php/An_Introduction_to_Convolutional_Neural_Networks


# FindBestArchitecture
The function `find_best_architecture` generates a a variety of architectures and hyperparameters, and returns the best performing model. There is two types of architectures that it will try out (for more information, see the Technical documentation):

**CNN**: `[Conv - Relu]*N - Dense - Relu - Dense - Relu - Softmax`

**DeepConvLSTM**: `[Conv - Relu]*N - [LSTM]*M - Dropout - TimeDistributedDense - Softmax - TakeLast`

The hyperparameters that the function will generate and optimize are the following:
* learning rate
* regularization rate
* model_type: _CNN_ or _DeepConvLSTM_
* if modeltype=CNN:
 * number of Conv layers
 * for each Conv layer: number of filters
 * number of hidden nodes for each dense layer
* if modeltype=DeepConvLSTM:
 * number of Conv layers
 * for each Conv layer: number of filters
 * number of LSTM layers
 * for each LSTM layer: number of hidden nodes


You have the possibility to influence the behavior of the function with the arguments that you give to it. These are the options:
* **number_of_models**: the number of models that should be generated and tested
* **nr_epochs**: The models are tested after only a small number of epochs, to limit the time. Setting this number higher will give a better estimate of the performance of the model, but it will take longer
* **model_type** Specifies which type of model ('CNN' or 'DeepConvLSTM') to generate. With default value None it will generate both CNN and DeepConvLSTM models. 
* Ranges for all of the hyperparameters: The hyperparameters (as described above) are sampled from a uniform or log-uniform distribution. The boundaries of these distributions can be set.


## FAQ
### None of the models that are tested in FindBestArchitecture perform better than random
There are several things that you could try:
* More models: you should try enough models to cover a large enough part of the hyperparameter space
* More epochs: it could be that the model needs more epochs to learn (for example when the learning rate is small). Sometimes this is visible from the learning curve plot
* Larger subset size: it could be that the subset of the train data is too small to 
* Extend hyperparameter range
