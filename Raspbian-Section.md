###  If you have time sync problems:
you can use the htpdate tool which retrieves time from a given website.
- First, install htpdate using apt-get:
```bash
sudo apt-get install htpdate 
```

- Next, type this commnad everytime you open a terminal:
```bash
sudo  htpdate -q -d -s www.raspberrypi.org
```

- If you don't want to write it everytime. You can put this command in the '.bashrc' file. The '.bashrc' file is a bash script that runs everytime you open a terminal. To add the command to the basrc file, open it with the "nano" text editor as follows (with sudo for root privilege-equivelent to admin rights in windows PC):
```bash
 sudo nano ~/.bashrc
```
Once opend, add the command to the last line of the file. Save it with <kbd>ctrl</kbd>+<kbd>X</kbd>, press <kbd>y</kbd> (yes), then <kbd>Enter</kbd>.


###  What is the ".bashrc" file?
The ```bashrc``` file is a hidden file (that's why it starts with a '.') in the home directory ``` /home/pi ```. This file is a bash script (bash commands are what your write in the terminal). This script is executed by the system everytime a user opens a shell (terminal). So even if you use ```ssh```, the file will also be executed.