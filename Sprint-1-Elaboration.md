### Elaboration Use-Case Diagram
![](https://i.imgur.com/HzG7XVA.png)
### Refined Use-Case Narratives
### **Scan**
**Story Narrative**
* **Name**: Scan Use-Case
* **Description**: User can select a file and scan it for a virus infection.
* **Author/Date**: Ian Russo || May 2018
* **Actor**: Product User
* **Actor Action**: Click scan button and pick a file to scan
* **System Response**:  
1. File Picker UI will ask the File Controller to find the file the user selected
2. File Controller retrieves the File ID from the selected file and sends a request to scan the file to the scan controller
3. Scan Controller receives the File ID and retrieves the Virus ID List
4. Scan Controller searches Virus ID List for File ID and delivers results to results UI

**Communication/Use-Case Story Diagram**
![](https://i.imgur.com/BibhcW7.png)

**Elaboration Deployment Diagram**
![](https://i.imgur.com/qdTykv5.png)

### Abuse Cases
### **Scan**
* **Name**: Hijack Scanner
* **Description**: Attacker takes control of the scanner to use on the persons computer
* **Author/Date**: Ian Russo || May 2018
* **Actor**: Outside Attacker
* **Actor Action**: Uses vulnerability to enter system and scans for personal data
* **Story**:  
1. Attacker exploits a vulnerability and gets into the system
2. Attacker elevates privileges
3. Attacker changes Virus ID List to include signs of personal data
4. Attacker scans computer for personal data, and exploits what is found