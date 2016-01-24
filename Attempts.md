First attempts:

1. First of all I based my project on code about convolutional networks from the lecture.
* Firstly I've changed dataset and all needed dimensions (MNIST database has 1x28x28 images compared to 3x32x32 in CIFAR10)
* Secondly I've created multiple classes to make code more modular and easier to configure (with automatic shape/dimensions deducing)- it was very annoying and slow process to change code for any new network architecture
2. I've started with running initial network on cifar dataset obtaining ~34% test error rate [2 convolution layers with one fully connected at the end]
3. I've decided to add one more convolution network. Obtaining ~30% test error rate.
Network had two main problems- it was learning very slowly and was overfitting (<5% train error vs 30% validation error)
* To solve first problem I came up with idea to normalize data and increase learning rate.

#Normalization
It helps with too big activation values passed to ReLU layer 
Local response normalization(http://www.cs.toronto.edu/~fritz/absps/imagenet.pdf)
We take few neighbouring kernels and normalize them (more or less according to L2 norm)
I've tried to implement it but I had problems with theano and wasn't able to compile and run code

Batch normalization(http://arxiv.org/pdf/1502.03167.pdf)

We normalize like normal distribution (subtract mean ,divide by std) and then apply some affine transformation with parameters learned during training.
It significantly improved performance of network achieving >25% test error rate.

#Learning rate
I decided to manually adjust  learning rate: when validation error stopped decreasing during training I divided learning by factor of 10, and continued process. My current network has three different learning rates:
* 4e-3 for 10 epochs (giving <30% validation error)
* 1e-4 for next 10 epochs (<26% validation error)
* 1e-5 after 20 epochs

Using above techniques I got ~25.5% validation and error rate, compared to <3% training error

# Overfitting
I've encountered many problems when getting from <26% level to <25%

Firstly I've implemented dropout(https://www.cs.toronto.edu/~hinton/absps/JMLRdropout.pdf) layer and put it just after reading data (0.2 drop prob.) and after first conv. layer (0.5 drop prob.). This turned out to be wrong idea: network was learning very slowly and I couldn't obtain anything below 30%
I don't know if it just matter of adopting network to dropout layer, increasing number of neurons in layers of rebuilding the net.
Other option is wrong implementation: I'm not entirely sure if I drop neurons (and not for example other dimensions). Also maybe my dropout layer drops always the same neurons- but  I think I pass after each update another mask matrix to this layer, so this should work.

Second idea was to somehow change data a little:
*I decided to add Gaussian blur (https://en.wikipedia.org/wiki/Gaussian_blur):
It takes some small neighbourhood and convolve it with 2d Gaussian distribution to 'average' each pixel and blur image.
It wasn't good attempt either as I got only 30% and big problems with learning.
*Flipping input: With probability 0.2 I reversed input images.
This slightly improved performance of my net (increasing training error and decreasing validation rate). But I got to 25.2% with this approach
*RGB to YUV tranformation(https://en.wikipedia.org/wiki/YUV) -my next attempt tried to change 'coordinates' of each image: so I expressed images in YUV 'coordinated'. This turned out to be very good choice within 22 epochs I got 24.5% validation rate and 24.25% test error rate.
