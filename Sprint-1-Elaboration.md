### Refined Use-Case Narratives
### **Scan**
**Story Narrative**
* **Name: ** Scan Use-Case
* **Description: ** Use can select a file and scan it for a virus infection.
* **Author/Date: ** Ian Russo || May 2018
* **Actor: ** Product User
* **Actor Action: ** Click scan button and pick a file to scan
* **System Response: ** 
1. File Picker UI will ask the File Controller to find the file the user selected
2. File Controller retrieves the File ID from the selected file and sends a request to scan the file to the scan controller
3. Scan Controller receives the File ID and retrieves the Virus ID List
4. Scan Controller searches Virus ID List for File ID and delivers results to results UI

**Communication/Use-Case Story Diagram**
![](https://i.imgur.com/SLNHGo3.png)