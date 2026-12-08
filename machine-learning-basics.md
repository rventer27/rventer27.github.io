---
layout: post
author: Ryan Venter
tags: [cscc, artificial-intelligence, machine-learning]
---

# Machine Learning Basics

## Discussion Question 1: Explain AT LEAST TWO of the seven steps of Machine Learning as you would explain to a friend that knows nothing about Machine Learning

Machine learning is a process in which computers are trained to recognize patterns within datasets so as to better predictions about that data. Instead of conventional coding methods that might require the developer to hard-code rules for their program to follow, machine learning utilizes pattern recognition to derive the "rules" that dictate the outcome. This is achieved by feeding a model many classified examples so it can learn what factors impact the outcomes. 

As explained during class, a good representation is a hypothetical math equation: instead of analyzing a + b = c, machine learning seeks to understand the equation by looking at is as, for example, a = b + c. The outputs of a dataset is critical for machine learning to understand the inputs.

There are seven key steps to the machine learning process. Below, I'll dive into two that I think are of utmost importance, explaining them through the lens of a real-world example I find fascinating: using lasers to zap sea lice off salmon. This practice is primarily done in fish farms, where preserving the health of the fish in and around the farm by preventing outbreaks of lice is vital.

1. Data Collection: this is the first step in the machine learning process, and perhaps the most critical. In order to develop and train a model, it needs a foundation of data to work with. Collecting a sufficient quantity of quality data is essential. Without a large enough data set, the model might be limited in its understanding of all potential patterns and features that might dictate an outcome. If the data is of bad quality, the model might fail to interpret the inputs, or it might be trained to make faulty assumptions since the underlying data is misleading. Data collection can be performed in many ways. In the example of using lasers to zap sea lice off salmon, images or videos of the fish swimming at different angles and speeds, under different water conditions and lighting, with and without sea lice attached to them might be collected using cameras and sensors.
  
2. Data Preparation: once data has been collected, it is important to ensure it is in a location and format that the model can easily connect to and understand. Data preparation would involve storing the data in such a location, correcting errors, removing duplicate records, randomizing the order of records, and additional steps to "clean" the data. This step also typically involves splitting the data set into training and evaluation steps, where the training set would be used to actually train the model, and the evaluation set would be used to test the model's performance. In the salmon example, researchers might scrub the data to ensure fish with lice are accurately labelled, observations aren't recorded more than once, and more.

I chose to detail these two steps because I see the consequences of poor data management all the time in my day job. If the data being fed into a model is bad, the outputs will also be bad. Spending adequate time and resources to collect, refine, approve, and govern data sets is, in my opinion, the most important, but often overlooked step in the world of machine learning and data analytics. Sound data guides sound decisions.

## Discussion Question 2: What application of machine learning did you discover while researching? How does ML improve or replace existing solutions? Is the application in development or actively being used by companies / institutions?



## Discussion Question 3: Describe AT LEAST ONE ethical concern using ML for this application?


## Research Sources:

https://wwweng.vetinst.no/diseases/salmon-lice

