# touch

## Lesson Content

Let’s learn how to make some files. A very simple way is to use the touch command. Touch allows you to the create new empty files.

<pre>$ touch mysuperduperfile</pre>

And boom, new file! Run ls and you will see it there, because the file was created in your current directory. That is true of almost every command: unless you give a path that says otherwise, files are read from and written to the directory you are in. touch /tmp/mysuperduperfile would put it in /tmp instead, wherever you happen to be.

Touch is also used to change timestamps on existing files and directories. Give it a try, do an ls -l on a file and note the timestamp, then touch that file and it will update the timestamp. 

There are many other ways to create files, using redirection or a text editor, and both are coming up shortly: nano later in this section, and redirection in the Text Manipulation section after it.

## Exercise

<ol>
<li>Create a new file</li>
<li>Note the timestamp</li>
<li>Touch the file and check the timestamp once again</li>
</ol>

## Quiz Question

How do you create a file called myfile?

## Quiz Answer

touch myfile