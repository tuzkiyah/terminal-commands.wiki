
Important terminal commands are as follows:

### Command list

* [wget](https://github.com/tuzkiyah/terminal-commands/wiki/Important-Ubuntu-Terminal-Commands#wget)
* [sudo](https://github.com/tuzkiyah/terminal-commands/wiki/Important-Ubuntu-Terminal-Commands#sudo)
* [ln](https://github.com/tuzkiyah/terminal-commands/wiki/Important-Ubuntu-Terminal-Commands#ln)
* [touch](https://github.com/tuzkiyah/terminal-commands/wiki/Important-Ubuntu-Terminal-Commands#touch)
* [ls](https://github.com/tuzkiyah/terminal-commands/wiki/Important-Ubuntu-Terminal-Commands#ls)
* [cd](https://github.com/tuzkiyah/terminal-commands/wiki/Important-Ubuntu-Terminal-Commands#cd)
* [grep](https://github.com/tuzkiyah/terminal-commands/wiki/Important-Ubuntu-Terminal-Commands#grep)
* [tab](https://github.com/tuzkiyah/terminal-commands/wiki/Important-Ubuntu-Terminal-Commands#tab)
* [mkdir](https://github.com/tuzkiyah/terminal-commands/wiki/Important-Ubuntu-Terminal-Commands#mkdir)
* [rm](https://github.com/tuzkiyah/terminal-commands/wiki/Important-Ubuntu-Terminal-Commands#rm)
* [tar](https://github.com/tuzkiyah/terminal-commands/wiki/Important-Ubuntu-Terminal-Commands#tar)
* [apt](https://github.com/tuzkiyah/terminal-commands/wiki/Important-Ubuntu-Terminal-Commands#apt)


***

### wget

This command will help to download a file from download link online:

```

wget

Example:

$ wget http://download.api.software.com/download-link -O software.tar.gz

```

The purpose of -O flag is to copy the download file into software.tar.gz new file that will be created by this command. so this command create a new file with the name software.tar.gz and copy the content of downloaded file into it. if you don't use -O flag than the file name stay the same as the original downloaded file name.

[Back to top](https://github.com/tuzkiyah/terminal-commands/wiki/Important-Ubuntu-Terminal-Commands#command-list)

***

### sudo

This command will help to run any command as a super user:

```

sudo

Example:

$ sudo wget http://download.api.software.com/link -O software.tar.gz

```

This will make sure to download a file even if the user has no rights (for local machine) to download it, for this the terminal may ask for super user password, if its not been given already.

[Back to top](https://github.com/tuzkiyah/terminal-commands/wiki#command-list)

***

### ln

This command will create link to executable:

```

ln

Example:

sudo ln -s /opt/software-exe-ver1/server /usr/bin/software-exe

```

Create a link to the executable file.

[Back to top](https://github.com/tuzkiyah/terminal-commands/wiki#command-list)

***

### touch

This command will create file

```

touch

Example:

touch filename.txt

```

Empty file will be created with the name filename.txt

[Back to top](https://github.com/tuzkiyah/terminal-commands/wiki#command-list)

***

### ls

This will list the files and folders of the current directory. using it with the | grep can be very handy.

```

ls

Example:

ls

```

List will be shown of the current directory of the terminal.

[Back to top](https://github.com/tuzkiyah/terminal-commands/wiki#command-list)

***

### cd

It will change the current directory.

```

cd

examples:

cd ..
It will take you one directory level backward.

cd /path/to/dir
It will take you to that specific directory.

cd folder-name
It will take you inside folder name folder-name

```

[Back to top](https://github.com/tuzkiyah/terminal-commands/wiki#command-list)

***

### grep

This command used with other commands that shows list e.g. ls and many other commands also shows listing therefore simply append at the end of them to limit the listings. 

```

| grep

example:

ls | grep name

```

It will only show the files or folder list with the name "name" in their name.

[Back to top](https://github.com/tuzkiyah/terminal-commands/wiki#command-list)

***

### tab

It is not a command rather this is a keyboard key when pressed will automatically complete the commands that are incomplete usually works for completing directory path.

```

Example:

cd name

When pressed "tab" than it will list all the files and folders that starts with the text "name" 

name1name name2name

Thus entering "1" or "2" and than again pressing the "tab" will complete the rest of the file or folder name for you.

```

[Back to top](https://github.com/tuzkiyah/terminal-commands/wiki#command-list)

***

### mkdir

It will make a new directory in a current directory.

```

Example:

$ mkdir new-dir

```

It will make a new directory with the name "new-dir"

[Back to top](https://github.com/tuzkiyah/terminal-commands/wiki#command-list)

***

### rm

Will delete files or folders or files within folder.

```

Example:

$ sudo rm -rf /usr/bin/software

```

It will delete the software directory and all the files within.

[Back to top](https://github.com/tuzkiyah/terminal-commands/wiki#command-list)

***

### tar

Used to unzip files.

```

Example:

$ sudo tar -zxvf ~/Downloads/software.tar.gz -C /opt/

```

It will unzip the file named "software.tar.gz" and paste the content within /opt/ folder.

[Back to top](https://github.com/tuzkiyah/terminal-commands/wiki#command-list)

***

### apt

Used to install apps/libraries on ubuntu with simple commands.

```

Example:

$ sudo apt install libssl-dev

```

It will install "libssl-dev" library.

[Back to top](https://github.com/tuzkiyah/terminal-commands/wiki#command-list)

***