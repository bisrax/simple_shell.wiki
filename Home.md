# ls * .c Behind the Scenes
![ls command](https://miro.medium.com/max/1400/1*yrG8b0Zc79cs6_7PbJOt7g.jpeg)

In this article, I’ll be explaining what goes on behind the scenes when you type ls * .c and hit enter in a Linux prompt. For those who like the bottom line up front, typing ls * .c essentially lists all files or directories in the current directory that end with .c. For those who don’t like spoilers and would rather like to read the steps involved, ignore the previous sentence and read on.

## What is ls ?

According to the ls manual page (man page) ls is a command that is used in bash that’s supposed to “list directory contents.” When ls is used without any options, it just shows the contents of the directory that you are currently in. Additionally, if you list a directory after ls, it displays the contents of the directory that was passed as an argument.

## What the * ?

The asterisk represents any number of characters. Usually in programming languages, the asterisk is used in combination with other commands to perform tasks on certain types of types specified in the arguments that the asterisk accepts. For example, if you specified cd*, the wildcard makes it possible for the system to search for objects that start with cd. Conversely, *cd would return all objects that end with cd.

## ls * .c < return >

Now that we know what lsand *do, it becomes fairly apparent what the two commands combined would do. As I mentioned earlier, (for those who ignored the sentence in the intro, you can pay attention to it now) typing ls * .c lists all files or directories in the current directory that end with .c. It’s quite handy when you would rather not manually search for specific files or directories yourself.