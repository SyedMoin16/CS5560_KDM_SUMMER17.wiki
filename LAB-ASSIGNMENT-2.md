**Name : Syed Moin**

**Class id : 28**

***

**1.In Class QuestionGenerate the output (changes or transformations in the data) manually when the following Spark tasks are applied on the input text. Show your output in details.**

**Input:**

**The dog saw John in the park**

**The little bear saw the fine fat trout in the rocky brook.Spark Tasks:**

**a.Map vs FlatMap**
![1ans](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%202/documentation/1.JPG)


**b.Map Reduce**

![2a](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%202/documentation/2.JPG)



**c.Group by Starting Letter (Draw diagram how the spark methods used changes the data similar wordcount diagram as shown below)**

![3a](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%202/documentation/3.JPG)

***
**Write a simple spark program to read a dataset and group each word by the starting letter of its lemmatized word (in this exercise, we assume case-not-sensitive).**

**a.Write a function Fin Java using CoreNLP to extract Lemmatized Words**

![java](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%202/documentation/java.JPG)

**b.Call the function F from a SparkTransformationfunction**

![scala fn calling](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%202/documentation/callingFn.JPG)

**Output**

![output](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%202/documentation/output1.JPG)

***

**3)Create a simple question answering system as an extension of the dataset and tasks done in (2). Continuation from Tutorial 1B. Make sure to use at least two Spark Transformations and two Spark Actions.**

![qndA](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%202/documentation/QndA.JPG)

Spark transformations and Actions for getting answers

![spark](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%202/documentation/SparkTransformatnAndActions.JPG)

**Output of Q and A*

1)Who?

![1q](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%202/documentation/1q.JPG)

Answer:

![1a](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%202/documentation/1a.JPG)

2)Where?

![2q](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%202/documentation/2q_where.JPG)

Answer:

![2a](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%202/documentation/2a.JPG)

3)What?

![3q](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%202/documentation/3q.JPG)

Answer:

![3a](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%202/documentation/3a.JPG)












