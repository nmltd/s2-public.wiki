
The structure of the repository is as shown below:

| Topic                                                 | Description                                                  |
| ----------------------------------------------------- | ------------------------------------------------------------ |
| [Accuray Calculator](https://github.com/nmltd/s2-public/blob/main/Math%20Programming%20for%20Kids/handwritten_recog/src/main/java/nm/handwritten/cnn/AccuracyCalculator.kt)                                     | Validating model performance                         |
| [Convolution](https://github.com/nmltd/s2-public/blob/main/Math%20Programming%20for%20Kids/handwritten_recog/src/main/java/nm/handwritten/cnn/Convolution.kt)                         | Mathematical matrix to manipulate pixels              |
| [CNN](https://github.com/nmltd/s2-public/blob/main/Math%20Programming%20for%20Kids/handwritten_recog/src/main/java/nm/handwritten/cnn/ConvolutionalNeuralNetwork.kt)       | Network of convolution          |
| [Edge detection](https://github.com/nmltd/s2-public/blob/main/Math%20Programming%20for%20Kids/handwritten_recog/src/main/java/nm/handwritten/cnn/EdgeDetection.kt)                     | Detecting edges of the data                 |
| [LenetMnist](https://github.com/nmltd/s2-public/blob/main/Math%20Programming%20for%20Kids/handwritten_recog/src/main/java/nm/handwritten/cnn/LenetMnistExample.kt)                      | Simple CNN on Mnist data            |
| [Neural network](https://github.com/nmltd/s2-public/blob/main/Math%20Programming%20for%20Kids/handwritten_recog/src/main/java/nm/handwritten/nn/NeuralNetwork.kt)      | Training all the incoming data |
| [Run](https://github.com/nmltd/s2-public/blob/main/Math%20Programming%20for%20Kids/handwritten_recog/src/main/java/nm/handwritten/Run.kt)      | Project entry point|
| [POM](https://github.com/nmltd/s2-public/blob/main/Math%20Programming%20for%20Kids/handwritten_recog/pom.xml)      | Project configuration details|
| [Libraries](https://github.com/nmltd/s2-public/tree/main/Math%20Programming%20for%20Kids/handwritten_recog/lib)  | Dependent libraries|

***
# GIF file below
![ezgif com-gif-maker](https://user-images.githubusercontent.com/25583131/188000245-22814ba3-a929-4656-9f72-e8f789ae7336.gif)


***
<br>
<br>

### _The following project demonstrates **HAND RECOGNITION** using Kotlin as primary language. Project is developed and managed at IntellJ platform. References for the projects are detailed at end of this wiki._

<br>
<br>

***

![image (2)](https://user-images.githubusercontent.com/25583131/188002934-a5c4e0ab-6a9b-4746-8d1a-c15fbb3d27fc.png)
## ACCURACY
<br>

Accuracy is a metric that generally describes how the model performs across all classes. It is useful when all classes are of equal importance. It is calculated as the ratio between the number of correct predictions to the total number of predictions. <br>

This section handles the overall accuracy of the Handwritten recognizer project by making use of libraries like MnistDataSetIterator for digit classifications. ScoreCalculator for ScoreCalculator interface is used to calculate a score for a neural network. MultiLayerNetwork is a neural network with multiple layers in a stack, and usually an output layer. The LoggerFactory is a utility class producing Loggers for various logging APIs, most notably for log4j, logback and JDK 1.4 logging.
<br>
<br>

***
![image (3)](https://user-images.githubusercontent.com/25583131/188003843-11e57bbc-6660-4988-96e3-8cff8a640d48.png)
## Convolution
<br>

A convolution converts all the pixels in its receptive field into a single value and that is exactly what we need.

Here we are dealing with convolutional for applying the convolution operator.
The libraries that are involved are Java Abstract Window Toolkit for color and a thread of execution in a program which Applies the convolution2D algorithm to the input array as many iterations.
We have taken two types of convolutions for the iteration of the images with the use of parameters like
Input(2d array of image) , width, height, kernel(2d array for kernel), kernel Width, kernelHeight, iterations for convolution.

Further it Takes an image (gray-levels) and a kernel and a position, applies the convolution at that position and returns the new pixel value. Similarly we process for different convolution functions like convolutionsinglePixel, convolution2D, convolution2DPadded, convolutionDouble,  ConvolutionDoublePadded. After completing it we convert the double to valid pixels. Finally putting all the pieces together we make a function convolution_image

***


