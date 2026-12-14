# cp (Copy)

## Lesson Content

Let’s start making some copies of these files. Much like copy and pasting files in other operating systems, the shell gives us an even simpler way of doing that. 

<pre>$ cp mycoolfile /home/pete/Documents/cooldocs</pre>

mycoolfile is the file you want to copy and /home/pete/Documents/cooldocs is where you are copying the file to.

You can copy several files at once by listing them all, with the destination last. That is also where wildcards, from the wildcards lesson, come in handy:

<pre>$ cp *.jpg /home/pete/Pictures</pre>

This will copy all files with the .jpg extension in your current directory to the Pictures directory.

A useful command is to use the -r flag, this will recursively copy the files and directories within a directory. 

Try to do a cp on a directory that contains a couple of files to your Documents directory. Didn’t work did it? Well that’s because you’ll need to copy over the files and directories inside as well with -r command.

<pre>$ cp -r Pumpkin/ /home/pete/Documents</pre>

One thing to note, if you copy a file over to a directory that has the same filename, the file will be overwritten with whatever you are copying over. This is no bueno if you have a file that you don’t want to get accidentally overwritten. You can use the -i flag (interactive) to prompt you before overwriting a file. 

<pre>$ cp -i mycoolfile /home/pete/Pictures</pre>

## Exercise

Copy over a couple of files, be careful not to overwrite anything important.

## Quiz Question

What flag do you need to specify to copy over a directory?

## Quiz Answer

-r