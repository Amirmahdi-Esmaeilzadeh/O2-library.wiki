# Welcome to the O2-library wiki!
## let's have an excellent example of using SVM on mnist

![HD-wallpaper-python-amoled-coding-coding-dark-dark-programming-python-sky-universe](https://user-images.githubusercontent.com/68315512/188579826-7dfc9001-49c6-4e63-a257-f9d3b1437218.jpg)

importing libraries:
`import O2`

`import cv2`


First, you should read the picture dataset:
`(images,imlabels)=O2.read_dataset('D:/robotic/Python/trainingSet/',list(range(0,10)),0,asize=(28,28))`

then you can fit that to an algorithm for example svm:
`(model,x_test,y_test)=O2.fitmodel(images,imlabels,'SVM') model.predict(x_test,y_test)`

In the end, you can predict a test image or get the score by:
`model.predict()`
or 
`model.score()`

_###**O2 is just like oxygen for data scientists**_

_###**Read and fit models in Only2 line**_

