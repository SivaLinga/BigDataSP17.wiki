# **Image Classification**

# Task:
Create your own dataset for Image Classification Problem. Use the workflow as discussed in the Tutorial 4 Session using Decision Tree Algorithm. Report the accuracy and confusion matrix obtained

[Own Data Set](https://github.com/SivaLinga/BigDataSP17/tree/master/LAB4/source%20code/ImageClass/data/train)

Split the [DataSet](https://github.com/SivaLinga/BigDataSP17/tree/master/LAB4/source%20code/ImageClass/data/train) into [Training Data](https://github.com/SivaLinga/BigDataSP17/tree/master/LAB4/source%20code/ImageClass/data/train) and [Testing Data](https://github.com/SivaLinga/BigDataSP17/tree/master/LAB4/source%20code/ImageClass/data/test2) by 70% and 30% respectively.


Then extract the key descriptors from all the Images.
![](https://github.com/SivaLinga/BigDataSP17/blob/master/LAB4/Documentation/Keydescriptors.png)

then calculated the mean square error
![](https://github.com/SivaLinga/BigDataSP17/blob/master/LAB4/Documentation/MSSE.png)

Histograms are generated for every image

![](https://github.com/SivaLinga/BigDataSP17/blob/master/LAB4/Documentation/histogram.png)

and the Decision trees are generated for every possible pair of sets.
![](https://github.com/SivaLinga/BigDataSP17/blob/master/LAB4/Documentation/confusion%20matrices.png)

and the consusion matrix is generated for trains as fountain drinks with an accuracy 79%

![](https://github.com/SivaLinga/BigDataSP17/blob/master/LAB4/Documentation/confusion%20Matrix.png)

The data related to the key descriptors, clusters, cluster centers and histograms are stored in the [Model folder](https://github.com/SivaLinga/BigDataSP17/tree/master/LAB4/source%20code/ImageClass/data/model)


# Rest API

By using the [Image classification model](https://github.com/SivaLinga/BigDataSP17/blob/master/LAB5/SourceCode/ImageClassification/image_classification/src/main/scala/SimpleServer.scala), testing is done from Remote application

Web application for testing:
![](https://github.com/SivaLinga/BigDataSP17/blob/master/LAB5/Documentation/Rest_API/Screenshot%20from%202017-02-26%2022-34-00.png)

predictions:

![](https://github.com/SivaLinga/BigDataSP17/blob/master/LAB5/Documentation/Rest_API/Screenshot%20from%202017-02-26%2022-31-24.png)

![](https://github.com/SivaLinga/BigDataSP17/blob/master/LAB5/Documentation/Rest_API/Screenshot%20from%202017-02-26%2022-31-00.png)