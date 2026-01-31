## Paper Name: Enhancing Privacy-Preserving Machine Learning with Self-Learnable Activation Function in Fully Homomorphic Encryption

### Understanding Heading-
- Fully Homomorphic Encryption (FHE):
Basically, this is a kind of encryption technique in which the output of the calculations performed on the encrypted data is equivivalent to that on the plaintext.
Thus, user can send the encrypted data (sensitive data like that of medical sector) to the cloud containing the model, which performs the calculation on the encrypted data and give the result accordingly, back to the user. Now user with his/her keys, decrypts the result and finally gets and understandable output.
Below image describes above process.
![FHE](./assets/Homomorphic-Encryption-Algorithm-Projects.png)
According to the paper formal definition of the FHE is as follows:
The concept of Fully Homomorphic Encryption (FHE) was originally known as privacy homomorphism and was introduced by Rivest et al. in 1978. FHE is a special type of encryption that allows computations to be performed on encrypted data without the need for decryption to obtain the result.

- Activation Function:
Formally, activation function is a component of an artificial neuron that determines its output by transforming the weighted sum of its inputs.
But the question arises that why is it important?
the answer is simple, it introduces non-linearity into a neural network, if it is not present in any network than the network works similar to a decision tree.

### About the Paper-
- The Author has worked on UTKFace dataset ([link](https://www.kaggle.com/datasets/jangedoo/utkface-new)), which has various facial features under different scenerios like age (spans upto 116 age).

- current scenerios discussed by author: 
        At present FHE is widely used in field of biometrics, like, Morampudi et al. developed a secure and verifiable iris authentication system based on classification using homomorphic encryption. Furthermore, Choi et al. addressed privacy concerns related to storing and processing biometric data on servers by implementing fingerprint authentication on encrypted data through homomorphic encryption. Pradel et al. proposed a homomorphic encryption based biometric authentication protocol, where biometric samples are collected by local devices, and the remote server performs template matching on encrypted data. These studies demonstrate the significant application prospects and practical value of homomorphic encryption technology in protecting biometric data privacy.

- Problems: The main problem is the noise introduced by HE can accumulate and ultimately degrade the result accuracy. Therefore HE friendly networks are constrained by depth hence we need low-degree polynomial activation function.

- Below Table shows the various activation functions implemented by different models:

![table1](./assets/table1.png)

- Result: As a result, the author developed two modes, one optimised for rapid response and the other for high precision.

### Important Take Aways-
- BootStraping: It is a technique used for resucing the noise in the ciphertext without actually decrypting it.

- Why Bootstraping is not used by Author?: Because although it is a breakthorough but yet it is computationally expensive and requires more resources and time.

- im2col function: The im2col function (image to column function) is a common technique used in deep learning frameworks to implement the convolution operation as a single, large matrix multiplication.

![im2col](./assets/im2col.png)

- Halevi and Shoup Diagonal Method: This a clever method to multiply a matrix by an encrypted vector. In FHE doing matrix calculations are hard because the data is usually packed into slots. Thus instead of using rows and column this method uses diagonals of the matrix.

    How it works:
    1- Decompose into Diagonals: You take your matrix and break it down into its diagonals (the main diagonal, the one above it, the one below it, etc.).

    2- Rotate the Vector: You take your encrypted data and "shift" or rotate it so that the right numbers line up with the right diagonal.

    3- Multiply and Sum: You multiply the rotated vector by the diagonal and add everything together. By the time you’ve gone through all the diagonals, you have the final answer.



### Steps in Calculating Self Learning Activation Function (SLAF)

1) Basis Function Selection: Select a basis function like Taylor polynomial basis or the Chebyshev basis.
 
2) The Activation function is the weighted sum of these basis functions. These weights are learned during training phase.

3) Normalization: Done with following formula.

![normalization](./assets/normalization.png)

4) Parameter Updation: The final step is to update the parameters of the activation function. Author has done this with the help of back propogation.

### My Implementations/Research

- To verify that how different activation functions affect the accuracy and rpecision of a given model.

- To realize the relation between accuracy and the degree of polynomial activation function.