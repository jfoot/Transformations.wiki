# TroubleShooting Tool
The troubleshooting tool is designed to help distinguish the cause of any problems or errors you may have. The troubleshooting tool is unlikely to resolve these errors but should help find the causes of the problem. To start the tool, you need to launch the program sending a start-up argument of “-fix” or “-troubleshoot”. One method of doing so is to create a new program shortcut. Right click on the program shortcut and select “properties” from the menu. The Windows® Shortcut properties window should then appear. Navigate if not already on it to the “shortcut” tab and locate the “Target” field. Here navigate to the end of the text field and add to the end a space and then “-fix” or “-troubleshoot”. Then press apply, ok, and launch the new shortcut. If done correctly a console window should then appear. Some versions of windows may encapsulate the file director in speech marks, if so leave the speech marks in.
![shortcut](https://i.imgur.com/gDVF729.png)

For example:

`"C:\Users\Public\Transformations.exe" -fix`


![Troubleshooter](https://i.imgur.com/TO0fRJC.png)

Once loaded the troubleshooting window should look similar to this, there are five stages, each stage will have a number of different checks/ tasks. If the task has been completed a tick will be displayed next to it. If a check has failed a cross will be displayed indicate a possible cause for concern. 