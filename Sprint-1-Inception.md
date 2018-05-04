### Requirements: Use Case Diagram and Use Case Descriptions
![](https://i.imgur.com/bcFOfNW.png)

* Single File Scan ---> A _user _can select a file from windows file explorer to scan for viruses​

* Webcam Log Check ---> A user can check the webcam log to view recent activity​

* Toggle Keylogger Protection ---> A user can toggle whether keyboard protection is enabled or disabled

**Non-Functional Requirements**
* Users can navigate easily through a simple UI.​
* Application does not interfere with the usability of a computer

**Security Requirements**
* Only user admin has the ability to add/remove from list of known viruses. ---  Single Scan.​
* Keylogger protection will encrypt inputs and decrypt them for safe applications. --- Enable Keylogger Protection​
* Webcam activity is silently logged. --- Webcam Log Check.

### Tech Plan and Training Plan
![](https://i.imgur.com/JOyD0RI.png)

**C++ Training​**

Udemy Course: Beginning C++ Programming​

Udemy Course: Learning C++ By Creating​

Study Documentation: http://devdocs.io/cpp/​

**Scan Algorithm Research​**

JackkTutorials: How to Make a Basic Anti-Virus Scan​

https://www.youtube.com/watch?v=OU0Ar2LeSgU​

**Keylogger Research​**

Udemy Course: Build an Advanced Keylogger using C++ for Ethical Hacking​


### Architectural Design
![](https://i.imgur.com/FOJJvxD.png)

***

**Determining NOP:**

**Screens**

Keylogger Protection ---> Simple(1)

Single File Scan ---> Simple(1) + Additional four screens: Type of scan, scan, results, and quarantine. 1 + 4 = 5

Webcam Log Check ---> Simple(1)

Notify Users ---> Simple(1)

**Reports**

None
***
**3GL Components**

Server Side (md5 Comparisons) – 2 Components --- > Difficult(10) * 2 = 20

Effort Estimate:

Effort = (28 x (1 – 0/100))/13 = 2.15 Person Months

Calendar Estimate:

Assume we can each work 12hr/week.

12 hours x 4 weeks = 48 x 4 people = 192hr/month

There are 140 hours in a standard person month.

192/140 = 0.57
***
**Months = 2.15 x 1/1.37 = 1.57 Months**