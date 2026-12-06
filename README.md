![linux screenshot](https://imgur.com/iUvQsso.png)

# Changing File Permissions in Linux

In this project, we will delve into the intricacies of file permissions, utilizing Linux commands to navigate and comprehend their diverse functions.

## Technologies and Environment Used

- Linux

- Linux Commands

## Check file and directory details

![linux screenshot](https://imgur.com/uZn9SqU.png)

The `cd` command is used to find a directory in Linux, in this case, it will open the projects directory. The `ls -l` command is used to list the permissions in a file or directory.

## Describe the permission string

 ![linux screenshot](https://imgur.com/DZ7HA0w.png)

The permissions string indicates which group has a permission.
- The first character indicates the file type, which the (d) stands for directory. When a hyphen (-) appears it means that it is a regular file.
- The second through fourth characters indicate the read [r], write [w], execute [x] permissions for the User group. When one of the characters is a hyphen (-) it indicates that the permission is not granted
- The fifth through seventh characters indicate the read [r], write [w], execute [x] permissions for the group.
- The eighth through tenth characters indicate the read [r], write [w], execute [x] permissions for the owner type of other. This considers all other types of users in the system separated from the user and group
- The second block of text in the expanded directory listing is the user who owns the file. The third block of text is the group owner of the file.

## Change File Permissions

![linux screenshot](https://imgur.com/drYgSel.png)

`chmod o-w project_k.txt`: this command changes file permissions and removes file permissions from incorrect users and a group. Specifically, the minus (-) is used to remove the writer (w) permission from the others (o). Below the `chmod g-w` and g-r commands remove the read and write permissions for the group for the file project_m.txt.

## Change file permissions on a hidden file

![linux screenshot](https://imgur.com/WGVEoF3.png)

The command `ls -a` displays the hidden files in a directory. Below the file .project_x.txt had the incorrect permissions, as the user and the group should only have the read permissions. The write permission was removed from the user and the group. Also, the group was granted access to the read permission by using the `chmod` command.

## Change directory permissions

![linux screenshot](https://imgur.com/p8MvuS7.png)

The above shows that the execute permissions for the group of the ‘drafts’ directory were removed. As the owner of the directory, researcher2 should only have the execute permission.

## Summary

In this project, multiple permissions were changed for files and directories. This allowed users, groups, and other users to receive the appropriate permissions. Also, the commands used provided a good demonstration of how to navigate to directories and uncover hidden files.
