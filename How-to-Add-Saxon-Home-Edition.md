1. The software comes as a zip file. Download it [here](https://sourceforge.net/projects/saxon/files/latest/download?source=files). Unzip it into Applications.

2. Open Terminal and paste the command:

vim .bash_profile 

3. paste the following into the file: 

export PATH
export PATH=$PATH:/Applications/saxon
export SAXON=/Applications/saxon/
export CLASSPATH=$CLASSPATH:/Applications/saxon/saxon9he.jar

make sure the jar file name is the same: saxon9he.jar may be out of date. 

4. Hit the ESC key to get into Normal (command) mode then type :q and press Enter.

