### Table of Contents

* [Who can contribute ?](#whocancontribute)  
* [How to contribute ?](#howtocontribute)  
* [First Method: GitHub](#firstmethod)  
  * [Select a File you want to edit](#selectafileyouwanttoedit)  
  * [Fork Project and edit the File](#forkprojectandeditthefile)  
  * [Find the Section you want to edit](#findthesectionyouwanttoedit)  
  * [Edit the Source-Code and submit the Changes](#editthesourcecodeandsubmitthechanges)  
  * [Review the Changes and Submit Pull-Request](#reviewthechangesandsubmitpullrequest)  
* [Second Method: git Client for members](#secondmethod)  
  * [Initialize Repository](#initializerepository)  
  * [Pull the Repository](#pulltherepository)  
  * [Create a new Branch](#createanewbranch)  
  * [Make your Changes](#makeyourchanges)  
  * [Commiting the new Version](#commitingthenewversion)  
  * [Push the Changes](#commitingthenewversion)  
  * [Make the Pull-Request](#makethepullrequest)  
* [Third Method: git Client for non-members](#thirdmethod)  
* [Fourth Method: Shortcut](#fourthmethod)

<a name="whocancontribute"/>

# Who can contribute ?

**Everyone** can contribute to this project. **If you know LaTeX** you can help out on every part of this project by correcting mistakes or adding new sections or additions to the code.

You can also help out **if you don't know LaTeX** you can still help us out a lot by finding and correcting smaller mistakes like ***mathematical errors*** and ***spelling mistakes*** or other ***typos***.

The only thing necessary to contribute is, that **you have to create yourself an account for GitHub**.

<a name="howtocontribute"/>

# How to contribute ?

If you want to contribute to our project, there are two major ways to do so:

1. Create Pull-Requests directly on **GitHub**

   Please note that you should only edit the raw `.tex` file and the source-code within it via this Method.

2. Create new branch locally on **your PC** to make a Pull-Request

   This Method is **only** meant **for BigThonkers members**. There will soon come an equivalent Guide for **outsiders**.

   With this Method you can edit the LaTeX file in your preferred editor and commit the changes via a git client.

3. Same as 2. Method but not yet available

   Same Method but for non-members of BigThonkers

4. The **Shortcut**

   A shorter version for people that find the other three ways a little to hard

<a name="firstmethod"/>

# First Method: GitHub

Use this method if you only want to make smaller changes or if you are fine with the fact that the text-editor on GitHub is not as practicable as your TeX-editor.

<a name="selectafileyouwanttoedit"/>

## Select a File you want to edit

At first log in to your account on GitHub and search the repository that contains the LaTeX scripts. Then just click on the `.tex` file that you want to make a change in like shown in the following picture.

___
![Alt-Text](https://raw.githubusercontent.com/BigThonkers/LaTeX-Mitschriebe-Semester-4/assets/1_select_file3.png "selecting a file")
___

**Note:**

The `.tex` files that are shown in the repository next to all the `.pdf` files only contain the preamble with all the used packages and commands and the titlepage of the document. If you want to edit something in Section I.2 inside the Ex-script for example you will find this inside the `Ex_Chapter_1.tex` file inside the Chapters folder.

<a name="forkprojectandeditthefile"/>

## Fork Project and edit the File

At the top of the source-code of the file you can find a button shaped like a pencil as shown in the picture below.

___
![Alt-Text](https://raw.githubusercontent.com/BigThonkers/LaTeX-Mitschriebe-Semester-4/assets/2_edit_file3.png "edit the file")
___

If you click on this button you can Edit the file and the result will be stored in a seperate fork of the project.

<a name="findthesectionyouwanttoedit"/>

## Find the Section you want to edit

If you are trying to correct a spelling mistake or typo its probably the fastest way to just search the website for the incorrect string. To do that press <kbd>Strg</kbd> + <kbd>f</kbd> on your keyboard and type in the string eg. `spelling mitake` to find it quickly.

If you want to find Section I.2 for example you won't find it by searching the page for `I.2`. LaTeX generates the numbering of sections automatically and you don't have to type them in the source-code. Instead try searching for the name of the section eg. `I.2 Lorenz transformation`.

If you found the part you want to edit (in the example it is the `% Document` line) it will look like in the following picture:

___
![Alt-Text](https://raw.githubusercontent.com/BigThonkers/LaTeX-Mitschriebe-Semester-4/assets/3_search_mistake2.png "search line to edit")
___

<a name="editthesourcecodeandsubmitthechanges"/>

## Edit the Source-Code and submit the Changes

After you edited the code, you can add a title for your changes that describes the fix. If necessary you can also add a more detailed description for example if you changed multiple things.

In this example I changed the line `% Document` into `% Content` and inserted a new line below it. I also added a title for this change clarity.

If thats done you can **propose the file change**. This **will create a new branch** that can later be compared to the orginal branch via the Pull-Request method.

___
![Alt-Text](https://raw.githubusercontent.com/BigThonkers/LaTeX-Mitschriebe-Semester-4/assets/4_correct_it2.png "fixed mistake")
___

<a name="reviewthechangesandsubmitpullrequest"/>

## Review the Changes and Submit Pull-Request

In this step you can check if everything you did is correct. In the upper right corner under "Comparing changes" you can see the name of the new branch. In the example on the picture below this will be `patch-1`.

Highlighted below ist the **"Create pull request"** button. If you click it you are basically done. The request will be looked over by our team and either accepted, declined or changed before accepting. The pull request will be visible if you click on the "Pull request" tab on our repository.

Below that you can see all the changes you made. It is highlited what was deleted and what was added to the source-code. This can also be seen before in the step "Edit the source-code and submit the changes.

___
![Alt-Text](https://raw.githubusercontent.com/BigThonkers/LaTeX-Mitschriebe-Semester-4/assets/5_review_changes2.png "review changes")
___

<a name="secondmethod"/>

# Second Method: git Client for members

Use this method if you want to use your own TeX-editor or maybe work on the project offline.

If you want to use this method, you will need to install a git client. In this example I will show how you can create a branch and make a Pull-Request using the console (Terminal on Linux, cmd on Windows). There are also GUI versions for git clients but those are not strictly necessary for such a simple application.

<a name="initializerepository"/>

## Initialize Repository

In the very begining you will need to initialize a repository on your PC. This is done by typing
```
git init
```
into the command line. Next you will need to add the repository you want to work on by typing
```
git remote add rep1 https://github.com/BigThonkers/LaTeX-Mitschriebe-Semester-4
```
This will allow you to later use the command `rep1` instead of always typing in the URL.

Optionally you can also type
```
git remote add rep1 https://<user_name>@github.com/BigThonkers/LaTeX-Mitschriebe-Semester-4
```
This will ensure that the repository is accessed from the correct account every time.

<a name="storelogindataoptional"/>

### Store login Data (optional)

If you want to store your login, so you don't have to type in your account name and email address every time you commit a change, you can do so as follows. (commiting will be explained later)
```
git config --global user.name <user_name>
```
```
git config --global user.email <email_address>
```
```
git config credential.helper store
```
You will be asked to type in your password only the first time you commit a change.

<a name="pulltherepository"/>

## Pull the Repository

To download the repository from GitHub inside the created repository folder type in

```
git pull rep1 master
```

<a name="createanewbranch"/>

## Create a new Branch

If you type `git branch` you should see a list of all branches with a `*` next to the one that you are working on. You can also check the branch you are working on be typing `git status`.

You can create a new branch of the project by typing

```
git branch <branch_name>
```

Select a branch Name that shortly tells something about the changes you are going to make. To change to this new branch type

```
git checkout <branch_name>
```

If you did everything correctly type in `git branch`. You should see the list of branches extended by the new branch and the `*` next to it.

You are now working in your newly created branch of the project.

<a name="makeyourchanges"/>

## Make your Changes

Now you can work on the `.tex` file and compile it as usual.

**Disclaimer:**

Please note that you should only commit changed `.tex` files (and all the other files that emerge when you compile it, like the `.aux `, `.log`, `.out`, `.gz`, `.toc` or the `.log` file, except the `.pdf`).

---

**Never commit a changed `.pdf` file!!!**

---


**Please never commit a changed `.pdf` file** as GitHub has trouble finding the single changes within the file and therefore your branch won't be automatically mergable with the master branch (the original repository before your changes).

To **prevent this issue** save the PDF of the script, you want to change, to another location. Then you can work an the `.tex` file and compile it as usual. If you are done and want to commit your changes, just delete the new PDF and replace it with the old copied version.

After we accept your Pull-Request, we will compile the `.tex` file and also update the PDF file.

<a name="commitingthenewversion"/>

## Commiting the new Version

If you made your changes and swapped the new PDF with the copy of the old one you are ready to commit your changes. This is done in the console with

```
git commit -a -m "<commit message>"
```

The option `-a` will ensure that all changes files are added to the commit. The option `-m``will allow you to type in the commit message directly afterwards (you have to type in the quotation marks).

<a name="pushthechanges"/>

## Push the Changes

If everything is done you can push your branch to GitHub by typing

```
git push rep1
```

This will upload your changes to GitHub where the new branch will be shown on the repository website.

<a name="makethepullrequest"/>

## Make the Pull-Request

On GitHub you can now make a pull-request by selecting the uploaded branch.

<a name="thirdmethod"/>

# Third Method: git Client for non-members

Still in progress. This part will be available soon.

<a name="fourthmethod"/>

# Fourth Method: Shortcut

This method is for everyone who isnt that tech-affine and thinks the other two methods are just a litte bit too complicated. Just open up the site of our repository and press <kbd>Strg</kbd>+<kbd>Alt</kbd>+<kbd>F4</kbd>.

Now please consider to read through the tutorial for the [First Method](#firstmethod). It is pretty easy and well explained. The only thing you need for this method is a GitHub account.