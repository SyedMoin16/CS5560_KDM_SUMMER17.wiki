**Name : Syed Moin**

**Class id : 28**

***

**Write a simple spark program to read a dataset and do the following tasks**

**a.Extract Triplets using OpenIE**

Output:
[(Ricky Ponting,provided,Damien Martyn,1.0), (Ricky Ponting,provided,main support,1.0), (Ricky Ponting,provided,support,1.0)][(Adam Gilchrist,taking,five catches,1.0), (New Zealand,slumped in,reply,1.0), (New Zealand,slumped to,73-6,1.0)][(Daniel Vettori,made,rapid 83,1.0)][(New Zealand,take,series,1.0), (New Zealand,must win,three remaining matches,1.0), (New Zealand,must now win,three remaining matches,1.0)][(Skipepr Stephen Fleming,chose with,former rugby star Jeff Wilson included in New Zealand team,1.0), (Skipepr Stephen Fleming,chose with,former rugby star Jeff Wilson included in New Zealand team for his first one-day international,1.0), (Skipepr Stephen Fleming,chose with,former star Jeff Wilson included in New Zealand team for his first international since March 1993,1.0), (Skipepr Stephen Fleming,chose with,former star Jeff Wilson included since March 1993,1.0), (Skipepr Stephen Fleming,chose with,former star Jeff Wilson included in New Zealand team for his first one-day international since March 1993,1.0), (Skipepr Stephen Fleming,chose with,former rugby star Jeff Wilson included in New Zealand team for his first international,1.0), (Skipepr Stephen Fleming,chose with,former rugby star Jeff Wilson included since March 1993,1.0), (Skipepr Stephen Fleming,chose with,former star Jeff Wilson included,1.0), (Skipepr Stephen Fleming,chose with,former star Jeff Wilson included in New Zealand team for his international,1.0), (Skipepr Stephen Fleming,chose with,former rugby star Jeff Wilson included in New Zealand team for his international since March 1993,1.0), (Skipepr Stephen Fleming,chose with,former star Jeff Wilson included in New Zealand team for his one-day international,1.0), (Skipepr Stephen Fleming,chose with,former rugby star Jeff Wilson,1.0), (Skipepr Stephen Fleming,chose with,former rugby star Jeff Wilson included in New Zealand team for his first one-day international since March 1993,1.0), (Skipepr Stephen Fleming,chose with,former rugby star Jeff Wilson included,1.0), (Skipepr Stephen Fleming,chose with,former star Jeff Wilson included in New Zealand team for his one-day international since March 1993,1.0), (Skipepr Stephen Fleming,chose with,former star Jeff Wilson included in New Zealand team,1.0), (Skipepr Stephen Fleming,chose with,former star Jeff Wilson included in New Zealand team for his first one-day international,1.0), (Skipepr Stephen Fleming,chose with,former star Jeff Wilson included in New Zealand team for his first international,1.0), (Skipepr Stephen Fleming,chose with,former rugby star Jeff Wilson included in New Zealand team for his one-day international,1.0), (Skipepr Stephen Fleming,chose with,former rugby star Jeff Wilson included in New Zealand team for his one-day international since March 1993,1.0), (Skipepr Stephen Fleming,chose with,former rugby star Jeff Wilson included in New Zealand team for his international,1.0), (Skipepr Stephen Fleming,chose with,former rugby star Jeff Wilson included in New Zealand team since March 1993,1.0), (Skipepr Stephen Fleming,chose with,former star Jeff Wilson,1.0), (Skipepr Stephen Fleming,chose with,former star Jeff Wilson included in New Zealand team for his international since March 1993,1.0), (Skipepr Stephen Fleming,chose with,former star Jeff Wilson included in New Zealand team since March 1993,1.0), (Skipepr Stephen Fleming,chose with,former rugby star Jeff Wilson included in New Zealand team for his first international since March 1993,1.0)][(He,was taught,lesson,1.0), (He,was taught,harsh lesson,1.0), (his overs,cost,57 runs,1.0), (his six overs,cost,57 runs,1.0)]

**b.Extract Semantic Meaning using ConceptNet**

Code:

![1_2q](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%204/documentation/1_2q.JPG)

Output:

![1_2a](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%204/documentation/1_2a.JPG)

**c.Extract Synonyms using WordNet**

Code:

![1_3q](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%204/documentation/1_3q.JPG)

Output:

![1_3a](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%204/documentation/1_3a.JPG)

**d.Group the Data into LDA in below given pipeline and compare results**

**i.Data=>LDA**

code:

![4_1q](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%204/documentation/4_1q.JPG)

output:

![4_1a](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%204/documentation/4_1a.JPG)

**ii.Data=> NLP =>LDA**

Code:

![4_2q](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%204/documentation/4_2q.JPG)

Output:

![4_2a](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%204/documentation/4_2a.JPG)

**iii.Data=>NLP=>StopWord=>LDA**

Code:

![4_3q](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%204/documentation/4_3q.JPG)

Output:

![4_3a](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%204/documentation/4_3a.JPG)

**iv.Data=>NLP=>StopWord=>TFIDF=>LDA**

Code:

![4_4q](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%204/documentation/4_4q.JPG)

output:

![4_4a](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%204/documentation/4_4a.JPG)

**Report your insights on each of the task.**

***

**2.Take home QuestionCreate a simple question answering system as an extension of the dataset and tasks done in (1).Continuation from Tutorial 3.**

Applied the openIE on the dataset and taken questions from the command line and applied the NLP on the questions and then extracted the relevant answers according to the openIE triplets.

![qna](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%202/documentation/QndA.JPG)

Question1:How?

![howq](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%204/documentation/HowQ.JPG)

Answer:

![howA](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%204/documentation/howA.JPG)

Question2:What?

![whatQ](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%204/documentation/whatQ.JPG)

Answer:

![whatA](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%204/documentation/whatA.JPG)

Question3:Who?

![whoq](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%204/documentation/whoQ.JPG)

Answer:

![whoa](https://github.com/SyedMoin16/CS5560_KDM_SUMMER17/blob/master/KDM/LAB%20Assignments/LAB%204/documentation/whoA.JPG)

