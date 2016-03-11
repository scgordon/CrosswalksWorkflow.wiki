The software comes as a zip file. Download it [here](https://sourceforge.net/projects/saxon/files/latest/download?source=files). Unzip it into Applications.

Open Terminal and paste the command:

vim .bash_profile 

paste the following into the file: 

export PATH
export PATH=$PATH:/Applications/saxon
export SAXON=/Applications/saxon/
export CLASSPATH=$CLASSPATH:/Applications/saxon/saxon9he.jar

make sure the jar file name is the same: saxon9he.jar may be out of date. 

Hit the ESC key to get into Normal (command) mode then type :q and press Enter . To quit without saving any changes, type :q! and press Enter .

