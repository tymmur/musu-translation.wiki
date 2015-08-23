Here is a guide for proof-readers who wish to join the translation team and help out directly on the git repository. It does not require any advanced knowledge, the guide will explain what you need to know.

Firstly, you'll need these programs:

1) SmartGit - [Download page](http://www.syntevo.com/smartgit/download)<br>
2) Notepad++ - [Download page](https://notepad-plus-plus.org/download/v6.8.2.html)

## Setting up SmartGit

After downloading, unpack the zip file and run the installer. You can just click through it and choose to install with default options.

Next, open up SmartGit and check "I understand and agree to all terms and conditions...". Then, make sure the option for "Non-commercial use only" is highlighted and click next. In the pop-up window, you can confirm non-commercial use and click OK.

In the next page, the default highlighted "Use SmartGit as SSH client" is fine, click next.

Next, you can type in the username and e-mail you used to make your github account. (If you don't have a github account, you can make one now. [Click here.](https://github.com/)

Next, the default selected <don't configure a hosting provide now> is fine, click next. Then, for "existing repositories", you won't have any yet, so just click next again. Lastly, you can choose if you want to send crash reports.

Now the main SmartGit window will open with a pop-up asking if you want add a repository. Choose the option for "Clone existing repository", and copy and paste the following url into the box:

`https://github.com/tymmur/musu-translation.git`

Then hit next, and click through with next again. Finally, you can choose the local directory you want to add the repository to your computer. (It comes in a big folder called "musu-translation", so I just chose to put it in my C:\Users\"replace_with_your_username" directory.)

Now it'll download the current files we have for the translation to the directory you chose. There's a lot of stuff there, besides just the game script files. You can take a look at it briefly.

## Editing files

If you haven't already, make sure you've installed Notepad++. 

The game script files that we edit directly will be in musu-translation.git/scripts directory. This directory contains all the scripts that the game uses. The scripts are simple text files.

To edit one, you can simply open up a text file with Notepad++. Try going into the "prologue" folder and opening "youzyo.txt". This is the first script of the game, so if you've played through it, you'll recognize the lines. (Note: if you have any issues with Japanese text display, you can use Applocale with Notepad++, or switch your OS to Japanese locale.)

You'll notice there is, in additon to the English translated lines, Japanese lines above them with a "#" character at the beginning of each line. The "#" comments out the Japanese text from appearing in the game.

There is also many other codes that are used by the game, but don't worry about these. If you're just proof-reading and fixing typos, all you have to do is find the line you want to fix in a text file in the "scripts" directory and edit it.

If you noticed a typo in the game, a useful way to find the text in the "scripts" folder is by using the "Find in files" function of Notepad++. This function searches an entire directory of files for a specific search string.

To use the search function, click "Search" at the top menu --> "Find in files" in the drop-down menu. Specify the directory you want to search in. It'll be something like  "...[path].../musu-translation.git/scripts" (you can browse to the folder itself). Next, you can type in the text you want to edit in the "Find what" field and click "Find all". 

After you've found the specific line of text in the text file, go ahead and edit it and fix the typo. Then you can save the change to the file.

## Applying changes to the online git repository

To apply your typo fixes, you can open up SmartGit again. In the main window, it'll show you the file you've modified, and if you click on that, the specific location in the file you modified. Don't worry if some characters don't show up properly.

If it looks good, you can "Commit" your changes by clicking on the big "Commit" button at the top. A window will pop up asking you to confirm -- make sure all the files you want to change are listed. Next, you can add a commit message to describe the changes you've made (e.g. "Typo fixes"). 

Once you've committed your changes, hit "Push". This will send the changes to the online git repository, and allow other users to be updated with the changes.

Other useful things to know about git: 

- You should periodically also "pull" changes from the online git repository to your own local one. This way, you'll be updated with the latest translations, or other changes.<br>
- You can view a detailed history of all the "Commits" that were made to the git repository by hitting the "Log" button.