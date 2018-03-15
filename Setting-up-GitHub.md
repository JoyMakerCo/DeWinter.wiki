## WHY ARE WE BOTHERING WITH GITHUB?
GitHub is a site that hosts repositories that use a Version Control system called Git. Version Control is a project management system that stores not only the project and all associated files, but the entire history of changes to the project as well. This allows a team to work synchronously, and provides a way to roll back the project to an earlier version if needed. It also gives every team member a way to have a copy of the same up-to-date state of the project.

Yeah, it's really easy to pass files through DMs in Slack or e-mail, but that means only the people who sent and received the file will have them. You could send those files to everybody, but then everybody has to make the same changes to the project simultaneously. When a project on a repository is continuously updated by every team member, there's no duplicated effort, and everyone has access to the final product of the cumulative effort of the entire team.

GitHub is the weapon of choice for our team's purposes. There's other options, like SVN and Perforce. GitHub was chosen because A) It's free, B) it has a massive user community and support base, and C) there's a plethora of tools that expand its capabilities or make it easier to use.

## HOW DO I GET ACCESS TO THE PROJECT?
1. Got to https://github.com/.
2. Create a new, free account if you don't already have one.
3. Send a message to Mike or Luther on Slack with the username or e-mail address associated with your GitHub account.
4. We will contact you when you have been added to the project. That means you will have access to all project files, and will be able to make changes.

## HOW DO I DOWNLOAD THE PROJECT?
1. Download [SourceTree.](https://www.sourcetreeapp.com/) You can do this while we're adding you to the project.
2. Setup SourceTree with the e-mail address you used to setup your account in GitHub.
3. For 'Authentication,' use "https."
4. You will see an empty list of repositories. You will be able to make a new one by choosing New…->Clone from URL.
5. Enter https://github.com/JoyMakerCo/DeWinter.git as the URL.
6. Click the ... button and navigate to where you want the project to live on your computer.
7. Name the folder that will contain your project.
8. Click on Clone. This will download the project files to your computer at the directory you specified.

## SO NOW I CAN OPEN THE PROJECT, RIGHT?
We're going to be doing all of our work in Unity. We update our version of Unity as a team at the end of every month (after our monthly meetings), so you're safe to download the latest version of Unity at https://unity3d.com/get-unity/update.

Once that's installed, open Unity, and when you're prompted to Start a new Project or open an existing one, you can Open the project where you cloned it from GitHub. Navigate into the folder that you created. You don't need to select a specific file, just hit Open.

## GREAT. NOW WHAT?
Now that you have Unity and a local copy of the project, you can modify and add files to the game. Once you have made your changes, you will need to submit them to be merged back into the master branch so they can be included in the final build of the game. But first, you need to make a branch to work on. [So let's jump into making Pull Requests.](https://github.com/JoyMakerCo/DeWinter/wiki/Making-Pull-Requests)