# Introduction
It is often very helpful to me to be able to see the environment that you are experiencing issues in. This allows me to check for any changes in the structure of the webpage (possibly from a YouTube update which is not yet global) and to run my code changes against your specific environment to check if I have fixed the problem.

# Privacy Concerns
Firstly I will never share *any* information that you pass to me with a third party. Secondly the steps detailed below will only allow me to see a copy of the webpage as you see it, I cannot act or log in as you, I cannot view any details of your account. I cannot access any other pages other than the one you choose to send me. The steps below will create a html file and associated pictures which allow me to see the page as you do, I do not receive any login credentials or cookies from these files. If you are concerned at all you can click the generated link to see exactly what I will be able to view or send me an email at matt@mattie432.com with any further concerns/questions.

# Capturing page information.
## Capture all of the page.
This is probably the most useful to me as I am able to see all of the webpage environment and can run my code against *exactly* the same page you are.

### Chrome
1. Go to the YouTube page you are encountering the problem.
1. Click the `menu` button in the top right of chrome.
2. Go to more tools -> Save Page as (or click `Ctrl`+ `S`).
3. Select a destination to save the webpage copy to.
4. Go to that destination in your file manager. There should be a webpage (.html extension) and a folder with a similar name.
5. TO be able to send this to me it is easiest to ZIP the files into one file.
6. Select both the file and the folder.
7. Right click -> Send To -> Compressed folder (for windows)
   Right click -> Compress Items (for Mac)

## Capturing part of the page.
This is not as useful to me as you may miss a change in another part of the webpage or I simply may not have enough information to find the cause of your problem. This may be useful to some users concerned about privacy.

### Chrome
1. Get the site to a state where the problem you experience is occurring.
1. Right Click area you expect the action to occur in. 
2. Click `Inspect Element`
3. A Developer tools window should appear.
4. Hover over the code in this window and you will notice things become highlighted on the main page.
5. Move up the code, hovering over the items, until the section you wish to send is highlighted, like this: 
![image](https://cloud.githubusercontent.com/assets/3811007/10469055/92fb07a8-71fa-11e5-8685-692edf32bd6e.png)
6. Right click that item
7. Edit as html
8. Copy the entire code in the box that shows up.
9. When sending to me please state where this code is from (e.g. selected from the titlebar at the top of the YouTube homepage).

# Sending the page to me.
## Issue
If you have created an issue on github you can upload/paste the relevant information directly into the comments box. This will upload the relevant files and alert me to your reply.

## Email
If you wish to email me directly please do so at matt@mattie432.com with the relevant file attached and the issue/problem that you are experiencing described.