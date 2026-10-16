# ssh keys

## Lesson Content

<b>This lesson is optional.</b> Logging in with your password, as in the previous lesson, works perfectly well, and nothing in this course requires keys. They are a convenience: once set up, you connect without typing your password at all. That starts to matter when you connect many times a day, when you copy files back and forth with scp and rsync, and especially with VS Code, which reconnects often and asks for your password every time. So skip this for now if you like, and come back when the password prompts start to annoy you.

A key pair is two matching files. The <b>private key</b> stays on your laptop and is yours alone. The <b>public key</b> is the half you hand out, and you put a copy on every server you want to log in to. The server uses the public key to check that you hold the matching private one. The private key never leaves your machine and is never sent to the server.

<b>Make the key on your own laptop, not on the server.</b> That is the whole point: the private key has to be on the machine you connect <i>from</i>. If you are still logged in to the server from the previous lesson, log out first with exit, and check your prompt shows your laptop again. On Windows, use PowerShell; on a Mac or Linux laptop, a terminal.

<pre>
pete@server:~$ exit
pete@laptop:~$ ssh-keygen -t ed25519
</pre>

If you already made one on the server by mistake, it does no harm, but it does not help either: it lets the server log in to other machines, not your laptop log in to the server. Make another one on your laptop and carry on from there.

It asks where to save the key, and the default (~/.ssh/id_ed25519) is fine. Then it asks for a passphrase. It is tempting to leave it empty, but a passphrase means that someone who copies your private key still cannot use it. Your system will usually remember the passphrase for you after the first use each session, so you are not typing it constantly.

You now have two files:

<pre>
~/.ssh/id_ed25519       your private key, keep it secret
~/.ssh/id_ed25519.pub   your public key, safe to share
</pre>

Copy the public half to the server. This also runs on your laptop, and it is ssh-copy-id that reaches over to the server for you:

<pre>pete@laptop:~$ ssh-copy-id pete@server.example.org</pre>

This asks for your password one last time, then appends your public key to a file on the server called ~/.ssh/authorized_keys. Any key listed in that file is allowed to log in as you.

Windows does not come with ssh-copy-id. You can do the same thing by hand from PowerShell, which is worth reading anyway, because it shows exactly what ssh-copy-id does:

<pre>PS C:\Users\pete&gt; type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh pete@server.example.org "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"</pre>

From now on:

<pre>
pete@laptop:~$ ssh pete@server.example.org
pete@server:~$
</pre>

goes straight in, without asking for your password. If you set a passphrase, you may be asked for that instead, but usually only once per session.

If it still asks for a password, the usual cause is permissions. ssh deliberately refuses to use keys if the files are readable by other people, and it tends to fail quietly rather than explain itself. Log in with your password as before and fix them on the server, where ~/.ssh should be 700 and authorized_keys should be 600:

<pre>
pete@server:~$ chmod 700 ~/.ssh
pete@server:~$ chmod 600 ~/.ssh/authorized_keys
</pre>

If you have several servers, or your username differs from machine to machine, you can write it all down once in ~/.ssh/config on your laptop:

<pre>
Host work
    HostName server.example.org
    User pete
</pre>

Now <b>ssh work</b> is enough. That short name works with scp and rsync too, and, as you will see in the next lesson, with VS Code.

## Exercise

This exercise is optional, like the lesson. It also needs an account on a server. If you have already received login information, a username and a server address, try it now. If not, do the first step only, then move on; you can come back for the rest once you have an account.

<ol>
<li>On your laptop, not on the server, generate a key pair with ssh-keygen -t ed25519. Check your prompt before you press Enter.</li>
<li>Copy the public half to your server with ssh-copy-id, then log in again and confirm you are not asked for your password.</li>
<li>Add a short Host entry to ~/.ssh/config and connect using just that name.</li>
</ol>

## Quiz Question

Which half of your key pair gets copied to the server?

## Quiz Answer

the public key