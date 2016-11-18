## Display first 10 lines of a file

head -10 bar.txt

## Find out which process uses a file

lsof NameOfFile

## Show all files in a folder (including hidden one)

ls -a ?

## Change shell

echo $0

## Source profile

[Q] Ce inseamna "source profile"?

change shell: 

bash

execute

. fileName

## Show System prop

df -h

## Rename folder

mv /home/user/oldname /home/user/newname

## Test connection

scp  puttyUser@puttyAddr:/path . (to see if a script can access a file)


## Copy Files

Locally or to shared folder

cp source ~ (dest = user home)

cp -avr /tmp/conf/ /tmp/backup  (destination inside source)

Remote machine

scp -r userLoginPutty@machineName_putty:/path
	
## Delete folder 	

rm -rf folder (including containing files)

rm -rf * (tre sa fim pozitionati in folderul pe care vrem sa il stergem)

## Open/search in file

tail -f filename

cat fileName

https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/4/html/Step_by_Step_Guide/s1-viewingtext-terminal.html

https://github.com/dimitar9/apache_spark_answers/blob/master/lab2.py

## Search in folder
grep -rIl "pattern/name" src

## Show folder contents
ll -lrt          -> sort by file date

ls -lhS          -> sort by file size, or can be used to display size for given filename

find *pattern*   -> show filenames with the given pattern
                 -> search recursivly in path
http://stackoverflow.com/questions/5914370/list-file-names-based-on-a-filename-pattern-and-file-content-grep





