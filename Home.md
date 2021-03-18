Welcome to the LAB9 wiki!

After changing the activation and adding additional layers the accuracy of the model did not change. Tanh is usually a better function to use but overall accuracy did not change to be that significant. Based on the data generated initial accuracy of the model of the 'tanh' was lower but as the model progressed the difference went away. For this model either activation is feasible to use. 

a. Description about the ICP

- Use image dataset on hand written digits. 

b. Objective 

- There are four objective that needed to be performed this ICP. The first one was using source code provided, plot the loss and accuracy for training and validation data. Second question was to plot the image in the test data, and then do inferencing to check what is the prediction of the model on any of the image selected. The third question asks to change the number of hidden layer and activation to 'tanh', or 'sigmoid' to if accuracy changes. Finally, for the fourth question the source code was run but without scaling the images to see how the performance is affected. 
  
c. Design/ implementation(include screenshots with explanations)

1. Importing the required packages/libraries. Loading the train and test data from mnist. Then the images are reshaped and data scaled. 
![](https://github.com/irfancheemaa/LAB9/blob/main/screenshot/1.JPG)

2. Sequential model is loaded and three dense layers added and test data is compiled. The model fit is applied and stored in the history variable. 
![](https://github.com/irfancheemaa/LAB9/blob/main/screenshot/2.JPG)

3. Function is created to plot the data. 
![](https://github.com/irfancheemaa/LAB9/blob/main/screenshot/3.JPG)

4. Data is plotted visually. 
![](https://github.com/irfancheemaa/LAB9/blob/main/screenshot/4.JPG)

5. One of the data point is passed in plotted to check the accuracy of the prediction. 
![](https://github.com/irfancheemaa/LAB9/blob/main/screenshot/5.JPG)

6. The process is repeated again. Loading the train and test data from mnist. Then the images are reshaped and data scaled. 
![](https://github.com/irfancheemaa/LAB9/blob/main/screenshot/6.JPG)

7. The model is created and the activation is changed to 'tanh' to see how it affects the model. 
![](https://github.com/irfancheemaa/LAB9/blob/main/screenshot/8.JPG)

8. Function is created to plot the data. 
![](https://github.com/irfancheemaa/LAB9/blob/main/screenshot/9.JPG)

9. Visual plots of the compiled data 
![](https://github.com/irfancheemaa/LAB9/blob/main/screenshot/10.JPG)

10. Using non scaled data to run the model.
![](https://github.com/irfancheemaa/LAB9/blob/main/screenshot/11.JPG)

11. Compiled data plotted.
![](https://github.com/irfancheemaa/LAB9/blob/main/screenshot/12.JPG)


d. Video link 

-https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=c9924e1f-35a7-44c2-9f98-acef018005f0

e. Conclusion 

i. What you have learned from the ICP

- Learned how to image shape and scaling the data before passing into sequential model. Also, adding additional layers and changing the activation to 'tanh' to see how it affects the accuracy of the model. 
 
ii. What the challenge you have faced

- Figuring out why changing the shape was required before passing the data into the model. 