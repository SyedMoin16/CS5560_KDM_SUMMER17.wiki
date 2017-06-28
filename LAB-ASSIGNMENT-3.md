**Name : Syed Moin**

**Class id : 28**

***

**1.In Class Question Generate the output (changes or transformations in the data) manually when the following tasks are applied on the input text. Show your output in details.**

**Input:**

**Doc#1: The dog saw John in the park**

**Doc#2: The little bear saw the fine fat trout in the rocky brook.**

**Doc#3: The dog started chasing John.**

**Doc#4: The little bear caught a fish in the rocky brook.**

**Tasks:**

**a.Find out the top TF-IDF words for the above input.**

Output:

(fine,0.9162907318741551)

(started,0.9162907318741551)

(park,0.9162907318741551)

(fat,0.9162907318741551)

(caught,0.9162907318741551)

(chasing,0.9162907318741551)

(fish,0.9162907318741551)

(a,0.9162907318741551)

(trout,0.9162907318741551)

(rocky,0.5108256237659907)

(little,0.5108256237659907)

(brook,0.5108256237659907)

(saw,0.5108256237659907)

(John,0.5108256237659907)

(bear,0.5108256237659907)

(dog,0.5108256237659907)

(in,0.22314355131420976)

(the,0.22314355131420976)

(The,0.0)

**b.Find out the top TF-IDF words for the lemmatized input**

Output:

(fine,0.9162907318741551)

(park,0.9162907318741551)

(fat,0.9162907318741551)

(catch,0.9162907318741551)

(fish,0.9162907318741551)

(chase,0.9162907318741551)

(start,0.9162907318741551)

(a,0.9162907318741551)

(trout,0.9162907318741551)

(see,0.5108256237659907)

(rocky,0.5108256237659907)

(little,0.5108256237659907)

(brook,0.5108256237659907)

(John,0.5108256237659907)

(bear,0.5108256237659907)

(dog,0.5108256237659907)

(in,0.22314355131420976)

(the,0.0)

**c.Find out the top TF-IDF words for the n-gram based input.**

Output:

(fat trout,0.9162907318741551)

(caught a,0.9162907318741551)

(bear caught,0.9162907318741551)

(fine fat,0.9162907318741551)

(the park,0.9162907318741551)

(the fine,0.9162907318741551)

(dog saw,0.9162907318741551)

(trout in,0.9162907318741551)

(saw the,0.9162907318741551)

(bear saw,0.9162907318741551)

(started chasing,0.9162907318741551)

(a fish,0.9162907318741551)

(chasing John,0.9162907318741551)

(John in,0.9162907318741551)

(fish in,0.9162907318741551)

(saw John,0.9162907318741551)

(dog started,0.9162907318741551)

(The dog,0.5108256237659907)

(the rocky,0.5108256237659907)

(rocky brook,0.5108256237659907)

***

**2.In Class Question**

**Write a simple spark program to read a dataset and find the W2V Synonyms for the Top TF-IDF Words**

**a.Try without NLP**

Code:

![withoutNLP](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%203/documentation/2_1withoutNLP.JPG)

Output:

Synonyms for John:

dog 6.380080398033057E-4

park 5.172858663396528E-4

in 5.087652541175444E-4

The 4.692270897133099E-4

rocky 3.437118454735725E-4

Synonyms for caught:

bear 6.798945591665026E-4

dog 6.185775640231738E-4

﻿The 4.299925528788974E-4



**b.Try with Lemmatization**

Code:

![withlemma](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%203/documentation/2_2qwithlemma.JPG)

Output:

Synonyms for Fine:

The 8.713233708040252E-4

John 5.456893775785099E-4

started 3.3536475137531396E-4

fish 3.013059033037166E-4

John. 2.1825895982814292E-4

Synonyms for Park:

The 4.6677654687335E-4

John 4.3175463488619956E-4

caught 2.928778318369419E-4

brook. 2.6030819920509193E-4


**c.Try with NGrams**

![ngram](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%203/documentation/2_3qNgram.JPG)

Output of data Set:

![ngram](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%203/documentation/ngram.JPG)

***

**3.Take home QuestionCreate a simple question answering system as an extension of the dataset and tasks done in (2). Continuation from Tutorial 2. Question Answering system should be able to enrich the questions and answers based TF-IDF, W2V and N-Gram approaches.**


Storing the dataset after performing TF-IDF 👍 

Code:

![code](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%203/documentation/removingStopwords.JPG)

Output file saved after removing stop words:

![outputfile](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%203/documentation/outputOfFile.JPG)

Question and Answering based on the above output file:

1Q) Who?

![3q](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%203/documentation/3_1qwho.JPG)

Output:

![3a](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%203/documentation/3_1a.JPG)

2Q)

![3_2q](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%203/documentation/3_2qwhere.JPG)

Output:

![3_2a](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%203/documentation/3_2a.JPG)

3Q)

![3_3q](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%203/documentation/3_3qWhat.JPG)

Output:

![3-3a](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%203/documentation/3a.JPG)
















