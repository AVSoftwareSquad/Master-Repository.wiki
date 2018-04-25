### Use Case Diagram
![](https://i.imgur.com/IwJrEYv.png)

### Use Case Descriptions
**_Users_**
* **Scan** ----> A _user_ can select a specific file to scan, select a directory to scan, or press a button to automatically scan the entire host machine
* **Single Scan** ----> A _user_ can select a file or directory from windows file explorer to scan for viruses _(Subcase of Scan)_
* **Scan Machine** -----> A _user_ can scan the entire file system on the machine for viruses _(Subcase of Scan)_
* **Add Details** -----> A _user_ can add details of a virus they found that was not on the known virus list
* **Notify Users** ----> A _user_ can notify other users if they are hit by an unknown virus
* **Webcam Log Check** ----> A _user_ can check the webcam log to view recent activity
* **Toggle Keylogger Protection** ----> A _user_ can toggle whether keyboard protection is enabled or disabled

_**Admin Users**_

* **Raise User Privileges** ----> An _admin user_ can raise a user to administrator status
* **Edit Virus List** ----> An _admin user_ can choose to add a virus ID to the current list of virus IDs, remove a virus ID that is currently on the list of virus IDs, or simply view the entire virus ID list
* **Add Virus ID **----> An _admin user_ can add a virus ID to the virus list _(Subcase of Edit Virus List)_
* **Remove Virus ID** ----> An _admin user_ can remove a virus ID from the virus list _(Subcase of Edit Virus List)_
* **View Virus List **----> An _admin user_ can view the list of MD5 hashes and their associated virus _(Subcase of Edit Virus List)_