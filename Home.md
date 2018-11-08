# Short Name

Build a Customer Churn Predictor using Watson Studio and Jupyter Notebooks

# Short Description

Use IBM Watson Studio to go through the whole data science pipeline to solve a business problem and predict customer churn using Telco customer churn dataset.

# Offering Type

Cognitive

# Introduction

This journey will walk you through the full cycle of a data science project. You will begin by understanding the business perspective of the problem, here we used customer churn. Then, you will use the available dataset to gain insights and build a predictive model for use on future data. You will deploy the model into production and use it to score on data collected from a user interface.

# Author
by [Heba El-Shimy](https://developer.ibm.com/code/community/advocates/heba.elshimy1) and [Scott D'Angelo](https://developer.ibm.com/code/community/advocates/scott.dangelo)

# Code
* https://github.com/IBM/customer-churn-prediction

# Demo
* https://customer-churn-webapp.mybluemix.net/

# Video
* https://youtu.be/13Y_AI1s9k8

# Overview
Customer churn is one of the most basic factors in determining the revenues of a business. You need to know which of your customers are loyal and which are in the risk of churning and you need to know the factors that affect these decisions from a customer perspective.
In this journey, you will build a machine learning model and use it to predict whether a customer will churn or not. This is a full data science project from A-Z. You can use the findings of your model for prescriptive analysis later or for targeted marketing.

When the reader has completed this journey, they will understand how to:
* Use [Jupyter Notebooks](http://jupyter.org/) to load, visualize, and analyze data
* Run Notebooks in [IBM Watson Studio](https://dataplatform.ibm.com/)
* Load data from [IBM Cloud Object Storage](https://console.bluemix.net/catalog/services/cloud-object-storage)
* Build, test and compare different machine learning models using [Scikit-Learn](http://scikit-learn.org/)
* Deploy a selected machine learning model to production using Watson Studio
* Create a front-end application to interface with the client and start consuming your deployed model.

# Flow
![](https://github.com/IBM/customer-churn-prediction/blob/master/doc/source/images/architecture.png)

1. Understand the business problem.
2. Load the provided notebook into the Watson Studio platform.
3. [Telco customer churn data set](https://community.watsonanalytics.com/wp-content/uploads/2015/03/WA_Fn-UseC_-Telco-Customer-Churn.csv) is loaded into the Jupyter Notebook.
4. Describe, analyze and visualize data in the notebook.
5. Preprocess the data, build machine learning models and test them.
6. Deploy a selected machine learning model into production.
7. Interact and consume your model using a frontend application.

# Included Components
* [IBM Watson Studio](https://www.ibm.com/us-en/marketplace/data-science-experience): Analyze data using RStudio, Jupyter, and Python in a configured, collaborative environment that includes IBM value-adds, such as managed Spark.

# Featured Technologies
* [Jupyter Notebooks](http://jupyter.org/): An open-source web application that allows you to create and share documents that contain live code, equations, visualizations, and explanatory text.
* [Pandas](https://pandas.pydata.org/):  An open source library providing high-performance, easy-to-use data structures, and data analysis tools for the Python programming language.
* [Seaborn](https://seaborn.pydata.org/): A Python data visualization library based on matplotlib. It provides a high-level interface for drawing attractive and informative statistical graphics.
* [Scikit-Learn](http://scikit-learn.org/): Machine Learning in Python. Simple and efficient tools for data mining and data analysis.
* [Watson Machine Learning Client](https://pypi.org/project/watson-machine-learning-client/): A library that allows working with Watson Machine Learning service on [IBM Cloud](https://console.bluemix.net/catalog/services/machine-learning). Train, test and deploy your models as APIs for application development, share with colleagues using this python library.
* [NodeJS](https://nodejs.org/): A JavaScript runtime built on Chrome's V8 JavaScript engine, used for building full stack Javascript web applications.
* [ExpressJS](https://expressjs.com/): A minimal and flexible Node.js web application framework that provides a robust set of features for web and mobile applications.

# Blog
In today's world, all businesses are collecting vast amounts of data to gain an advantage in the market. One of the uses of the data they are collecting is tracking their customers' behaviors and finding the patterns that may lead to them churning. This gives companies a lot of handy tools as where to spend on marketing campaigns, offers, service enhancements, etc.

Usually, this process is not straightforward and requires a lot of teams involved and cooperating. From the business executives who understand the problem and the needed outcomes, to IT specialists who store the data and maintain it, to data scientists who access the data, collect it from multiple places where it may reside, to engineers who deploy the models and maintain them in production with the help of data scientists and the latter should communicate the findings and results back to the business executives so they can make informed decisions.

This full cycle is called CRISPDM (Cross-Industry Process for Data Mining), and it's widely used when applying Data Science to business problems. In this pattern, you will learn how to use this methodology in practice and apply it to a real-world scenario using IBM Watson Studio.

# Links
* [Demo Video on Youtube](https://youtu.be/13Y_AI1s9k8)
* [Read more about CRISPDM](https://www.ibm.com/support/knowledgecenter/en/SS3RA7_15.0.0/com.ibm.spss.crispdm.help/crisp_overview.htm)