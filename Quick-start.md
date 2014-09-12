# Some key points

We are using a tool called 'git' to keep track of all of our files. It is a distributed revision control and source code management system developed by the creator of the Linux operating system for the purpose of helping with the development of Linux.

A git repository contains a set of files as well as all changes that have ever been made to those files. If you make an erroneous change to a file in the repository, you can always recover the previous version.

GitHub is a website that provides free hosting for open source software projects that use git. All our project data is available as a git repository at <https://github.com/vbatusov/ltef-chemistry>. By keeping it online at GitHub, we make it possible for multiple people to work on it concurrently.

To join the project, you need to create an account with GitHub at <https://github.com/join>. Having logged in, you need to go to our repository page <https://github.com/vbatusov/ltef-chemistry> and request to be added as a contributor. Once I approve the request, you will be able to edit the files.

The easiest way to edit files is via the web interface on GitHub. This, however, would not work in our situation -- you need a copy of the file on your local machine to open it with ChemDraw or MarvinSketch.

Therefore, you need to 'clone' the repository, i.e. download it. This requires git to be installed on your system. It can be downloaded from <http://git-scm.com/downloads>.

I use the original command-line 'git' tool for this purpose. This requires familiarity with the command line of whatever operating system you are using. A quick tutoral for this is below.

The alternative is to use one of the many available graphical clients <http://git-scm.com/downloads/guis> which is compatible with your operating system. I can't provide help here since I never used them.

# git basics (command line)

To set up the project on your machine, you need to create a folder and make git aware of it.

$ mkdir project
$ cd project
$ git init

Then you can clone our repository:

$ git clone https://github.com/vbatusov/ltef-chemistry.git

This will download all files. You can now edit them.
The command

$ git status

will tell you which files have been changed, as compared to the latest committed versions.
If it all makes sense and you would like to officially commit your changes to the local repository, you must explicitly tell git which files you are going to commit:

$ git add reactions/some_file.rxn

'some_file.rxn' is now ready to be committed.

$ git commit

To propagate the changes to GitHub, do

$ git push

It will ask for your GitHub credentials and upload the latest version of you repository to GitHub for everyone.

If the GitHub repository is newer than you local version, you can update yours using

$ git pull

**(To be continued...)**