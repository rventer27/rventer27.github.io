---
layout: learning-entry
title: Survival of the Best Fit
author: Ryan Venter
tags: [cscc, artificial-intelligence, SurvivalOfTheBestFit]
---

## Survival of the Best Fit

## Discussion Question 1: What was the motivating factor or factors during the game which resulted in the integration of a Machine Learning model to evaluate job candidates through automated resume review?

When playing the game, the first set of criteria used to determine whether to accept or reject a candidate were the candidate's skill, school prestige, work experience, and ambition. I took into account each of these factors to determine whether they should be hired or not. I sifted through many candidates, hiring somewhere between 15-30. As the game progressed, the time to hire candidates shortened, while the population of candidates grew in size, making the process stressful. I had less time and was required to choose more candidates, so I selected several based off general "feel".

Once through the hiring phase, I was told that a machine learning algorithm would be developed to help me with this process by sorting more candidates faster. The first factor it used was to read through past applicants' CVs and whether they were hired or not. This process helped the algorithm learn what made a candidate more likely to be hired. This process required a large amount of data in order to get accurate results, so it utilized hiring data from Amazon to train the model.

Once trained, the algorithm hired 18 candidates at a much faster rate. I was asked for input on a select number of candidates who were rejected, despite having very strong credentials. Bias was brought up as a potential concern, as blue people were being rejected at a much higher rate than orange people, despite having the same average performance results. I learned that this was likely a result of me hiring more orange people when manually selecting candidates, so I adjusted the model with this information in mind.

## Discussion Question 2: What “good” situations existed in the game?

As mentioned, the primary criteria for analyzing candidates during the game were their skill, school prestige, work experience, and ambition. At one point during my playthrough, while the autonomous algorithm was running, a candidate who had been rejected reached out to let me know their CV should have been more closely considered. Upon analysis, I determined they were right. Their CV was one of the strongest I had come across during the game. This led to a deeper investigation of the candidate and why the model may have rejected them, helping me pinpoint the issue (the candidate was blue, not orange) and why the model rejected them. I tweaked the model and results were a bit better after that point.

I see this as a "good" situation because the direct communication from the candidate led to an improved model. I view feedback like this as essential. In order to ensure algorithms continue running as expected, producing accurate, understandable, and unbiased results, historic results must be scrutinized and accounted for when adjusting the model.

## Discussion Question 3: What “bad” situations existed in the game?

The primary "bad" situation I ran into was biased training data "poisoning" the model. During the manual selection process, I apparently selected more orange candidates than blue candidates, despite the candidates having comparable CVs and similar performance results. This bias made its way into the algorithm, resulting in many orange candidates being hired while few blue ones were. Unfortunately as a result, the company was shut down and investors pulled out.

## Discussion Question 4: How would you advise the business leader about when and how to implement a Machine Learning model to automate or improve the throughput of a hiring process?

Having run through this simulation, it is clear there are a number of factors any business leader must take into account when using machine learning to automate their hiring process. For one, there must be ample data for the model to train upon in order to develop a strong foundation for classifying future records. If the input training data is too small, bias might leak into the algorithm, much like it did for me during the game. The model may also be unable to identify which parameters matter most during the hiring process without enough training data to reference. 

Another consideration any hiring leader must account for is the need for continuous review of results. As the algorithm continues running and hiring persists into the future, the results of the model's decisions must be inspected thoroughly. Candidate populations change constantly, as do the company's needs. As CV characteristics shift and hiring decisions are made, the company should understand what new data is being fed into the algorithm to make sure it continues operating seamlessly.

Finally, one last thing a hiring leader might want to take into account is the overall demand for candidates. For example, if their department is heading an intense, years-long project, they might need to tweak the model to be less selective when hiring in order to bring on as many new hires as possible to support the initiative. Conversely, if only a few, specialized, highly-qualified candidates are required, the algorithm may be adjusted to be more critical of candidate CVs, favoring certain attributes over others based off the specific needs of the project at the time.
