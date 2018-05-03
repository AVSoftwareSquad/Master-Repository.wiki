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