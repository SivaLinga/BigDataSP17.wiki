# **Linear Regression:**
Build a linear regression model for the chimpanzee problem with two parameters.

input: [Chimp Data with two variables](https://github.com/SivaLinga/BigDataSP17/blob/master/LAB3/Linear/data/chimp.data)

used the [Regression Code](https://github.com/SivaLinga/BigDataSP17/blob/master/LAB3/Linear/src/main/scala/LinearRegressionwithSGD.scala) to predict the performance.

Output:
![](https://github.com/SivaLinga/BigDataSP17/blob/master/LAB3/screenshots/linear%20regression.png)


# **K-means Clustering**

Build the K-means clustering for the given Input chimpanzee problem with two parameters.

Input:[Chimpanzee data set](https://github.com/SivaLinga/BigDataSP17/blob/master/LAB3/kMeans/data/chimp.txt)

Code used: [K-means clustering code](https://github.com/SivaLinga/BigDataSP17/blob/master/LAB3/kMeans/src/main/scala/kMeansClustering.scala)

Output:
The given data set is arranged into 4 Clusters.
![](https://github.com/SivaLinga/BigDataSP17/blob/master/LAB3/screenshots/clustering.png)

# **Video Annotation**

Build the annotations for the given input video.

Video used for the input:
[sample animation Video](https://github.com/SivaLinga/BigDataSP17/blob/master/LAB3/Clarifai/input/bunny.mkv)

Code for splitting Video into Frames:
https://github.com/SivaLinga/BigDataSP17/blob/master/LAB3/Clarifai/src/main/java/KeyFrameDetection.java

after executing the above code, frames are extracted into the folder
[Frames Folder](https://github.com/SivaLinga/BigDataSP17/tree/master/LAB3/Clarifai/output/frames)

Out of all the Frames extracted, two main frames are chosen with major differences and stored in the [ Main Frames Folder](https://github.com/SivaLinga/BigDataSP17/tree/master/LAB3/Clarifai/output/mainframes)

Then [Annotation Code] (https://github.com/SivaLinga/BigDataSP17/blob/master/LAB3/Clarifai/src/main/java/ImageAnnotation.java)
is used for annotations on those two images.

Output:
![](https://github.com/SivaLinga/BigDataSP17/blob/master/LAB3/screenshots/videoannotations.png)


![](https://github.com/SivaLinga/BigDataSP17/blob/master/LAB3/screenshots/annotations2.png)