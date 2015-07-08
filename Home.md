# Welcome to the Lightweight-PGO-LLVM-Visualization wiki!

### Setting up CSmith
Homepage: [http://embed.cs.utah.edu/csmith/](http://embed.cs.utah.edu/csmith/)
1. Make sure git is install on your system.
2. Create a new directory somewhere
3. Run ‘git clone https://github.com/csmith-project/csmith.git’
4. cd into the root folder where you made a new directory (from step 2)
5. Then run ‘./configure’
a. I got an error initially about not having a few Unix programs (note I was running on a virtual machine, so this is expected):
i.	‘sudo apt-get install m4’
ii.	‘sudo apt-get install autoconf’
iii.	Run ‘./configure’ once more.
6. Then run ‘make’
7. From the CSmith folder, you should then be able to find an executable in the /src folder.
