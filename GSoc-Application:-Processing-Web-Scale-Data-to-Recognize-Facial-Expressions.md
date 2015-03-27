#Contact Information#
1. Name : Krishna Bagadia   
2. Email : <krishnab.iitkgp@gmail.com>   
3. GitHub user ID : [**@krishna95**](https://github.com/krishna95)  
4. Location : [IIT Kharagpur, India, UTC+5:30](http://iitkgp.ac.in/)

#Education#
  I am a second year undergraduate student of the Department of Computer Science and Engineering at IIT Kharagpur. I am also a member of the software team of [Autonomous Ground Vehicle (AGV) Research Group](http://www.agv.iitkgp.ac.in/>), IIT Kharagpur where I have worked on Computer Vision and Machine Learning. I did my 12th from Bakhshis' Sprindales Sr. Sec. School, Kota.  
  I have taken courses like Programming and Data Structures, Discrete Structures, Introduction to Algorithms, Software Engineering in Computer Science, and Mathematics-I and II, Probability and Statistics in Mathematics.

#Synopsis#

I am aiming to integrate Ideas [3 and 4](https://docs.google.com/document/d/1QX9Dq1WTwVCc3PB14F6Iyf9tii1zM20Gil78iX_6qCc/edit) i.e. Processing Large web-scale Data to solve interesting computer vision problems and repository for computer vision tutorials and a go-to knowledge base for all things related to vision for creating an interface for *human face analysis and mood detection*.

I will explain my project details in the later sections of the proposal.

#Benefits for the Users#

We, humans are very emotional and our emotions affects the way we work, play and interact with environment. The emotions of a human being act as a best source of information as to whether they enjoy doing a particular task or not. Some of the important benefits include:

1. Facial Analysis improves human-computer and human-human interaction- For example, during a chat between two friends, the computer can automatically detect the mood of the user and modify it to express the desired feeling. 

1. Advantage for Manufacturers and Good Producers- Humans often are sensitive to the feelings of other persons and thus, a producer may possibly not hear the ground truth about their respective products. Thus, Facial Analysis is a way that many producers use to check the credibility of their products.

1. It is an important aspect of Affective Computing.

1. It is also necessary for treatment of people with psycho-affective illness(e.g. autism).

1. It can also be used by an employer for monitoring the work of his/her employees.

1. It acts as a major tool for assessing the performance of Distance Learning.

1. It can also be used during traffic surveillance for checking if the driver is in the condition to  drive or not.

#Project Details#

The project aims at not only building a web interface for human face analysis and mood detection but also making interactive tutorial that explains the same and its background. Facial expression analysis has been attracting considerable attention in the advancement of human-machine interface since it provides a natural and efﬁcient way to communicate between humans. Some application areas related to face and its expressions include personal identiﬁcation and access control, video phone and teleconferencing, forensic applications, human-computer interaction, automated surveillance, cosmetology, and so on.

Paul Ekman's six universal emotions includes surprise, anger, disgust, fear, happiness, sadness.
Most of the current state-of-the-art techniques for facial expression detection revolves only around these six emotions. Some of them are:

1. Finding face from image using skin filter, using L1 and L2 distances between eyebrows, eyes, nose and lips for features and then classifying it using an SVM. The paper describing the approach can be found [here](http://arxiv.org/pdf/1305.2827.pdf).

1. Emotion Recognition using [openCV](https://www.youtube.com/watch?v=trznYRc11Ho).

1. [Fuzzy](http://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=4801654) based approach Emotion Recognition.

These methods are extremely good but they are outperformed significantly by methods based on Deep Learning specifically [CNN](http://cs231n.github.io/). Some of the methods include using two convolutional layers and two max-pooling layers for emotion detection. Some of the papers regarding this are:

1. [A Deep Learning Approach for Subject Independent Emotion
Recognition from Facial Expressions](http://www.wseas.us/e-library/conferences/2013/Budapest/IPASRE/IPASRE-11.pdf)

1. [Deep Learning from temporal coherence in a video](http://delivery.acm.org/10.1145/1560000/1553469/p737-mobahi.pdf?ip=203.110.247.221&id=1553469&acc=ACTIVE%20SERVICE&key=045416EF4DDA69D9%2EA3AF15239BC08E05%2E4D4702B0C3E38B35%2E4D4702B0C3E38B35&CFID=481934477&CFTOKEN=43185384&__acm__=1427455963_6f08ae9ef52cc57b31eb6fd95f051efd)

1. [Subject Independent Facial Expression Recognition with robust Face Detection using a CNN](https://books.google.co.in/books?id=YQt8oeJ4D5UC&pg=PA558&lpg=PA558&dq=detection+of+facial+expressions+of+emotions+using+CNN&source=bl&ots=BH781KXfKm&sig=RZUZn8U2DRW932yPhSN7QtVuUm0&hl=en&sa=X&ei=0kcVVbzpBMarmAXOoYHgDA&ved=0CDAQ6AEwAg#v=onepage&q=detection%20of%20facial%20expressions%20of%20emotions%20using%20CNN&f=false)

1. [Robust Face Analysis using CNN](http://hci.iwr.uni-heidelberg.de/publications/dip/2002/ICPR2002/DATA/04_2_4.PDF)

1. [Facial Image Processing with CNN](https://books.google.co.in/books?id=KflvrMCXGYQC&pg=PA97&lpg=PA97&dq=detection+of+facial+expressions+of+emotions+using+CNN&source=bl&ots=4vniG2RonZ&sig=Grar-LAQGqkDNHNsikepCx0TeOc&hl=en&sa=X&ei=0kcVVbzpBMarmAXOoYHgDA&ved=0CEwQ6AEwBw#v=onepage&q&f=false)


All the above papers and books clearly demarcate the fact that Deep Learning significantly outperforms all other methods. This is because CNN acts as a visual cortex. 

Using the above papers on Facial Emotion Detection, I am planning to use the infrastructure provided to us by [Caffe](https://github.com/BVLC/caffe) in order to implement the above mentioned CNNs. Since, this is an experiment based project I will also try different modifications like extraction of features from different layers and do their training on different classifiers. I will also incorporate various old models for this type of Classification like Bayesian Neural Networks. I will be using Python for the same and then port it into Matlab.
  
The project also involves creation of web interface for the project that could be similar to the one as given [here](http://cloudcv.org/classify/). I am also planning that the user should also be allowed to give video as an input for the same. The back end of the webpage will convert this video into a sequence of images and will classify each image individually. This could be done with the help of D3.js. Thus, the flow will be something like this:

##Input##

The input from the user will be an image or a video containing faces whose expressions, the user is interested to find out. The web interface will be similar to [classification api on Cloudcv](http://cloudcv.org/classify/).

##Processing##

The major step involved in the project is processing of the information. Here, I would talk about processing on images because processing on videos comes directly from it.

The processing step is divided into three Stages:

###Face Detection###

The first and foremost thing to do when obtained an image is to localize the face and extract it. This could be easily done with the help of CNNs or we can also use the existing [CloudCV api](http://cloudcv.org/vip/).

###Facial Feature Extraction###

After Localisation of face from an image, the next step is to extract features from the images to classify the expressions. These will be done with the help of Caffe model of CNNs and other classification models like SVM's. Here we will try to have the highest accuracy. The datasets for this step are available at [JAFFE Dataset](http://www.kasrl.org/jaffeimages.zip), [kaggle](https://www.kaggle.com/c/challenges-in-representation-learning-facial-expression-recognition-challenge/data), [MMI database](http://mmifacedb.eu/), etc.

###Classification###

After Feature Extraction, we need a classifier to classify the data. Here, on all the different set of extracted features, we will use SVM's, Bayesian Neural Networks, K-Mean Clustering, etc. for their classification in various categories.

##Output##

If the input to the model is an image, then output will be an image at side out of which will be displayed the various labels and their respective confidences. If the input is a video, then output will be another video with a label with the highest confidence in each frame as its tag.

After the creation of this web interface, the project aims at building an interactive tutorial for the same, because I believe that users should know what they are doing and how a particular thing works. For example, If I am using Caffe for my project, then I should first be aware about how Caffe works and not use it blindly. Hence, for this reason, I am planning to write the tutorials on Face Detection, and Facial Expression Recognition. Th tutorials will be made interactive with the use of D3.js and will contain the details of the features that are being used for classification. These tutorials will also explain why these features work better and will also compare the results from other selected features and classifiers. In order to make the tutorial interactive, I am planning to use the following things:

1. The tutorial will be in the question-answer form.

1. It will contain the very basics of machine learning algorithms implemented with examples. The machine learning algorithms that will be implemented are SVM's, K-mean Clustering, Radial Basis Function, etc.

1. At each and every point of time, the user will be allowed to upload a test case to see how that part of code works on that case.

At the end of the  day, the tutorials will be able to explain all the important concept related to above mentioned Computer Vision Problems.


#Deliverables#

The project will create an interface where the person will upload an image or video and will get the output in the form of same image or video with label tag along with confidence written besides it. It will also create list of interactive tutorials related to the Computer Vision Problem of Facial Expression Detection and Face Detection.

#Project Schedule(Tentative)#
  
#### Community Bonding period (27th April - 24th May) and Week 1  
  - I don't know everybody yet, neither did I get enough time to know at least a few developers in the community before the application. This will be a great time to get to know everybody and the fellow students. My summer vacation will start from 29th of April.  

#### Week 2 and Week 3
  - I can get up to speed by reading the documentation and getting to know the practices followed in the community. I will also use this time to read the documentation for the tools I will be using, so that I am aware of the best way to achieve the result and make informed decisions.
  - Apart from this, I will start reading the papers related to above mentioned problem. I will also jolt down the similarities and differences between papers to guess the best possible algorithm.

#### Week 4 and Week 5  
  - Implementation of the algorithm using Python and [protobuf](https://developers.google.com/protocol-buffers/). 
  - Extraction of features from various layers of the algorithms and its classification on various classifiers. Finally, comparing the results obtained. 
 
#### Week 6
  - If the algorithm does not provide the required accuracy, then finding new CNNs and incorporating the previous techniques. Changing the algorithms according the suggestions acquired.
  - Start making the front end for the api.

### Week 7 and Week 8
  - Submission for the api's and code and  writing proper patch for the submission. This could act as my Mid- Term Evaluation

#### Testing and Week 9
  - Documentation of the Code and start writing the api for the tutorials.

#### Testing, Week 10 and Week 11
  - Writing the code for the the tutorials and running it on the test cases.  

#### Week 12
  - Seeing the interaction level for the whole tutorial and modifying it.
  - Submitting the patch for the same. 

#### Buffer Period and Week 13
  - cleaning up the code, fixing bugs, documentation
  - addition of more tests, examples and everything that's pending
  - Make sure the installation works on all systems

#### Post GSoC
  - I will try to complete within the next few weeks, if not completed.
  - I will work on integrating some other Computer Vision Problems like Scene Recognition.

1. What is one long-term vision for something you'd like scientific software to be able to do.  Think big picture, not necessarily realistic in the short term.  
  A time when the software is so intelligent that the programmer/user need not worry about anything other than the algorithm (s)he is going to use. Nothing like what platform will it run on, how large values can it handle, what are the data structures it is going to use, what libraries does it have, etc. The software just gets the job done with the least effort on the user side. All the low level implementations are taken care by the software.  
  A very good measure would be that the code for the algorithm that the user came up with, occupies lesser number of lines than the number of lines (s)he would use in plain language to explain it to a colleague, and the code is just as understandable as the natural language.

#Time#

  - Due to my end-semester exams starting on 20th April and ending on 28th April, I will be able to start contributing from 29th April.
  - I will be able to contribute full forty hours a week. In between I will pose the following hindrances: 
  -*7 Days* for [The 23rd Annual Intelligent Ground Vehicle Competition](http://www.igvc.org/) from June 5 - 8. (3 Days for travel making it from 3 to 9)  
  - *5 Days* for [IISc Undergraduate Summer School on Computer Science](https://www.facebook.com/IISc.CSA.UGSummerSchool.2014) most probably from June 24 - 28.
  - After the start of next semester which is 10th July,2015 I will be able to still contribute 40 hours a week because I will not have any test or examinations during the next one and half month.

#Motivation#

Right from the beginning, I have developed a huge interest in Research related to Computer Vision. After doing the relevant course from [Caltech](https://work.caltech.edu/telecourse.html), I could understand that Machine Learning is the best area to advance in order to tackle the problems and challenges that Computer Vision faces. I am a part of Autonomous Ground Vehicle, IIT Kharagpur where I am a Machine Learning and Computer Vision Member. I have implemented various papers to tackle the problems related to Obstacle and Lane Detection. In the month of March, I was introduced to CloudCV by my senior [Mr. Kumar Krishna Agarwal](https://kumarkrishna.github.io/) as he thought that it was related to the same interests that I cater. I wanted to contibute to the open source community and with GSoC coming , I thought it is the best possible time to start contributing to CloudCV. Then, I started solving task as given to us and became interested in the same.

After successfully completing the project, apart from getting a huge relief I will also want the mentors to let me contribute for the rest of time as this organisation not only do research in terms of experimenting new stuff but also caters to the need of people which are in need of implementation of these algorithms like I was(:P).

#Bio#

I am a 2nd Year Undergraduate of the Department of Computer Science and Engineering studying at IIT Kharagpur. I am extremely interested in Computer Vision and Machine Learning. I have been implementing Machine Learning and Computer Vision algorithms for the past two  years. I am proficient at using both python and C++. I am also a part of Autonomous Ground Vehicle, IIT Kharagpur which is an Official Research Group of IIT Kharagpur, aiming to build the 'First Self-Driving Car of India'. I am an Artificial Intelligence and Software Member and mainly works on developing algorithms and software for perception of the environment which involves the above mentioned technical aspects. Apart from detecting the drivable region of a car, I have also implemented machine learning algorithms(mainly SVM and PCA) for object segmentation. I am very much familiar with github and use the same for contributing it AGV Software. Being a 2nd Year, I also teach Image Processing to 1st Years and thus, do know the difficulties that comes in the process.

#Experiences#

I have been working with Computer Vision for the past two years now and I developed various algorithms for the same. Some of them includes:

1. I have implemented the algorithm for Grass Removal. It uses SVM Classifier and hue, saturation and luminosity as features for classification between Grass and Lanes. The details can be found [here](https://github.com/AGV-IIT-KGP/freezing-batman/tree/master/environment/interpretation/lane_detector/src/learner)

1. I have implemented the code for Shadow Removal using Adaptive thresholding by separating the regions into umbra, penumbra and lighted regions. The code can be found [here](https://github.com/krishna95/Computer-Vision). It contains certain flaws which I m trying to remove.

I am also a present member of Team Indic View which aims at a building an application that analyses image and converts the text in the image from Indic Languages(like Sanskrit, Hindi) to Foreign Languages. This project is sponsored by Google, India under the head of IIT Pilot programme. I have implemented skew correction techniques, deblurring techniques and bounding blocks algorithms as the subtasks for the same.

#Open Source Contibutions#

Apart from contributing to [AGV](https://github.com/AGV-IIT-KGP) and its various repos, I haven't contributed to any other Open Source organisation yet.

#Progress with the Task#

I choose CNN task as I want to work on Ideas 3 and 4.

###Step1###
To go about the whole task I first need to know what CNN actually was which I learned from [cs231n](http://cs231n.github.io/). 

###Step2###
Then I started to look into caffe and its various documents as was mentioned in the task. 

###Step3### 
To understand the various concepts of layers I read about Google Protobuf and the [caffe.proto](https://github.com/BVLC/caffe/blob/master/src/caffe/proto/caffe.proto)

###Step4###
I downloaded the attributes dataset for [clothing](http://www.google.com/url?q=http%3A%2F%2Fwww.stanford.edu%2F~hchen2%2Fdataset%2FClothingAttributeDataset.tar.gz&sa=D&sntz=1&usg=AFQjCNGqHYopVrL6fkNlS1pEy0anzBLd2g) and used Alexnet for my feature extraction purposes.

###Step5###

Now the [tutorial](http://caffe.berkeleyvision.org/gathered/examples/feature_extraction.html) gave me the features that I wanted. But the problem arised when I found that the 

```bash
find `pwd`/examples/images -type f -exec echo {} \; > examples/_temp/temp.txt
```
did not made the file temp with the names of the images in the ascending order.

###Step6###

I wrote a code for sorting the names and add the label 0 in front of each and everybody.

###Step7###

First I divided my dataset into training and testing. As I knew Python and IPython Notebook I started writing the code for the same.

###Step8###

I extracted features for the same using
```bash
for line in f:
    line1 = line.split()
    net.blobs['data'].data[...] = transformer.preprocess('data', caffe.io.load_image(line1[0]))
    out = net.forward()
    feat = (net.blobs['fc7'].data[0])
    feat1 = (net.blobs['fc8'].data[0]) #Creating a new array each time because feat is the reference of  
    features_fc7_train.append(feat)           # each time blob changes, the feat also changes. therefore,                                           
    features_fc8_train.append(feat1)
    feat = (feat,feat1)
    features_fc7_fc8_train.append(feat)
```
which to my amaze I found that all the sample images contain the same feature vectors(:O). To which I realized that net.blobs always overwrite the information and does not create a new array each time. Hence, I used
```bash
for line in f:
    line1 = line.split()
    net.blobs['data'].data[...] = transformer.preprocess('data', caffe.io.load_image(line1[0]))
    out = net.forward()
    feat = np.array(net.blobs['fc7'].data[0])
    feat1 = np.array(net.blobs['fc8'].data[0]) #Creating a new array each time because feat is the refer
    features_fc7_train.append(feat)           # each time blob changes, the feat also changes. therefore, 
    features_fc8_train.append(feat1)
    feat = np.append(feat,feat1)
    features_fc7_fc8_train.append(feat)
```
to rectify the code.

###Step8###

I implemented the code and trained it on different classifiers using sklearn library.

The implementation of my code can be found [here](https://github.com/krishna95/caffe/tree/task/examples/task).