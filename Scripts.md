### Delete lines in a text file that contain a specific string

$sed -i '/pattern/d' filename

$sed --in-place '/some string here/d' yourfile

-------------------------------------------------------------------------------

### Deletes all lines containing a specified word [duplicate]

$ cat foo.txt 
apple
pear
peach
banana
orange

$sed -ie '/pea/d' foo.txt

$ cat foo.txt 
apple
banana
orange

This just searches for pea and deletes it with the d (delete) command.

-------------------------------------------------------------------------------

### Shell command to tar directory excluding certain files/folders

$ tar --exclude='./folder' --exclude='./upload/folder2' -zcvf /backup/filename.tgz .
$ tar -czf backup.tar.gz --exclude=PATTERN1 --exclude=PATTERN2 /path/to/backup

-------------------------------------------------------------

### To check if a directory exists in a shell script you can use the following:
```
if [ -d "$DIRECTORY" ]; then
  # Control will enter here if $DIRECTORY exists.
fi
````
to check if a directory doesn't exist:
```
if [ ! -d "$DIRECTORY" ]; then
  # Control will enter here if $DIRECTORY doesn't exist.
fi
```
------------------------------------------------------------------------------

### How do I prompt for Yes/No/Cancel input in a Linux shell script?

```
echo "Do you wish to install this program?"
select yn in "Yes" "No"; do
    case $yn in
        Yes ) make install; break;;
        No ) exit;;
    esac
done
```

#### Another method

```
while true; do
    read -p "Do you wish to install this program?" yn
    case $yn in
        [Yy]* ) make install; break;;
        [Nn]* ) exit;;
        * ) echo "Please answer yes or no.";;
    esac
done
```
---------------------------------------------------------------------------------
