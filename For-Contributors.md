# Recommended Work Flow
Each time you want to develop something, do the followings:
* Update (fetch) your local repository with `ctrl` + `T` in IntelliJ
* Now you have two choices
> You can create a new branch from the latest commit on `master` branch. (In this way your code will be synced with the newest version)
> > Or you can work on an existing branch of your own. 
* ![image](https://github.com/user-attachments/assets/7d6da7cd-123a-4df5-a529-604f2888cd69)
* Happy Coding
* commit your changes
* ![image](https://github.com/user-attachments/assets/f25ceea0-1809-4148-84d2-9c71c1a1d003)
* Go to git and push your commit (upload to GitHub repository)
* ![image](https://github.com/user-attachments/assets/293c54e0-06be-487a-9deb-ed14b326dca1)
* Go Sleep :)
### Note:
* Your branch will be merged into the `master` branch now and then (or you can create a pull request or just let me (Thomas) know)
* You only need to deal with code conflicts when you are trying to merge code from `master ` to your own branch. Someone (me) will take care of merging code. 

## Branch rules
We don't use strict branch rules. It is recommended, especially in early developing phase, to commit on your own branch. However, in some cases, there is no problem to commit code to branches of others.

# Developing rules
## about debugging
Before committing your code, make sure your temporary logging ouput are in format: `Logger.log ("[ServerConnection Warning/Debug/Error]: Example Logging Information",false);` instead of `System.out.println("something");`
* `Logger.log ("something");` By using Logger, logging output will be simultaneously saved into file `asset/log/app.log`, and your logging information won't affect others.
* `Logger.log ("something", false);` adding a parameter `false` in the end will output the logging information only in file `asset/log/app.log`
* If your are just testing on your local device temporarily, then it doesn't matter.

# Comments
* When writing comments, all languages are permitted. However, it is recommended to give english or german translate beside it.
* The most beautiful codes do not need any comments. However, if you are not confident with your coding style, PLS WRITE COMMENTS.
* If a method or a class is completely copied from others (from internet or chatgpt), it is recommended to give the author of it.




