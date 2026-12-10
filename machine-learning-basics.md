---
layout: learning-entry
title: Machine Learning Basics
author: Ryan Venter
tags: [cscc, artificial-intelligence, machine-learning]
---

## Discussion Question 1: Explain AT LEAST TWO of the seven steps of Machine Learning as you would explain to a friend that knows nothing about Machine Learning

Machine learning is a process in which computers are trained to recognize patterns within datasets so as to better predictions about that data. Instead of conventional coding methods that might require the developer to hard-code rules for their program to follow, machine learning utilizes pattern recognition to derive the "rules" that dictate the outcome. This is achieved by feeding a model many classified examples so it can learn what factors impact the outcomes. 

As explained during class, a good representation is a hypothetical math equation: instead of analyzing a + b = c, machine learning seeks to understand the equation by looking at is as, for example, a = b + c. The outputs of a dataset is critical for machine learning to understand the inputs.

There are seven key steps to the machine learning process. Below, I'll dive into two that I think are of utmost importance, explaining them through the lens of a real-world example I find fascinating: using lasers to zap sea lice off salmon. This practice is primarily done in fish farms, where preserving the health of the fish in and around the farm by preventing outbreaks of lice is vital.

1. Data Collection: this is the first step in the machine learning process, and perhaps the most critical. In order to develop and train a model, it needs a foundation of data to work with. Collecting a sufficient quantity of quality data is essential. Without a large enough data set, the model might be limited in its understanding of all potential patterns and features that might dictate an outcome. If the data is of bad quality, the model might fail to interpret the inputs, or it might be trained to make faulty assumptions since the underlying data is misleading. Data collection can be performed in many ways. In the example of using lasers to zap sea lice off salmon, images or videos of the fish swimming at different angles and speeds, under different water conditions and lighting, with and without sea lice attached to them might be collected using cameras and sensors.
  
2. Data Preparation: once data has been collected, it is important to ensure it is in a location and format that the model can easily connect to and understand. Data preparation would involve storing the data in such a location, correcting errors, removing duplicate records, randomizing the order of records, and additional steps to "clean" the data. This step also typically involves splitting the data set into training and evaluation steps, where the training set would be used to actually train the model, and the evaluation set would be used to test the model's performance. In the salmon example, researchers might scrub the data to ensure fish with lice are accurately labelled, observations aren't recorded more than once, and more.

I chose to detail these two steps because I see the consequences of poor data management all the time in my day job. If the data being fed into a model is bad, the outputs will also be bad. Spending adequate time and resources to collect, refine, approve, and govern data sets is, in my opinion, the most important, but often overlooked step in the world of machine learning and data analytics. Sound data guides sound decisions.

## Discussion Question 2: What application of machine learning did you discover while researching? How does ML improve or replace existing solutions? Is the application in development or actively being used by companies / institutions?

As mentioned in my answer to question 1, the application of ML that I've researched is fish farms utilizing lasers to zap sea lice off of salmon. This is done to preserve the health of the fish as the lice can feed on and damage their skin. If lice population exceeds certain government-set limits, they can spread outside of the fish farms and negatively impact surrounding wild populations of fish. Controlling the lice leads to healthier fish, which in turn leads to thriving ecosystems and better supply for human use.

The Stingray Marine Solutions delousing system is one example of this technology being applied in the real world. Based in Norway, this company leans heavily on ML in order for their system to accurately detect and attack lice. In their own words: "Through comprehensive labeling, specialized training, and rigorous testing, detectors are continuously refined and enhanced, ensuring greater accuracy, reliability, and efficiency in their performance over time."

Through the use of ML, Stingray Marine Solutions and other companies are able to achieve much better results in drastically shorter amounts of time than if humans were solely responsible for this process. Since these machines can run autonomously for long periods of time, analyze fish in real-time at a much faster rate than humans, and provide targeted treatment for individual fish instead of having to run large groups through treatment programs, they outshine humans at this job in almost every way. The positive impact these systems have on the overall health of the salmon they treat is a vast improvement over what was likely once a time-intensive, manual process that entire teams of human researchers would oversee.

As mentioned, I find this technology fascinating. It reminds me of technology my company, Worthington Enterprises, uses out on the plant floor. When we intake rolls of steel, we need to perform a number of transformations to it in order to get it to spec for our products. One such transformation is rolling steel coils to different gauges or thicknesses. As steel is rolled, imperfections might surface or be created as a result. As such, we utilize photo and video systems to pinpoint the imperfections, log them into data bases, and correct them as the steel is processed throughout the plant. Imperfections such as scratches, cavities, rust, and holes are all captured by our systems, helping us to ensure that our steel is of good quality before being used to create our products.

## Discussion Question 3: Describe AT LEAST ONE ethical concern using ML for this application?

While this technology offers a robust way to keep salmon populations healthy, it is very dependent on accurate models and foolproof laser systems to work as intended. If the data feeding the system is faulty and results in a fish being targeted when it shouldn't be, the results can be detrimental to the animal. False positives can lead to fish being zapped and sustaining injuries as a result. If the system mistakes a fish's eye for a viable target, the fish could be left permanently blind. As is the case with most all applications of ML, ensuring that input data is accurate, execution is flawless, and results are interpretable is necessary.

## Research Sources:

https://wwweng.vetinst.no/diseases/salmon-lice

