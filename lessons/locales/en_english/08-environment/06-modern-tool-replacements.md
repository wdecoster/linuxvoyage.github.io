# Modern replacements for classic tools

## Lesson Content

The commands in this course are decades old, and that is a strength: they are on every Linux machine you will ever log into, and every script, tutorial and colleague assumes them. Learn those first.

In the last ten years or so, people have written newer versions of many of them that are faster, more colourful, and friendlier by default. None of them are required, and most servers will not have them installed. This lesson is just so you know they exist. Each one is a single conda install away, and you can try them all in a throwaway environment:

<pre>
$ conda create -n shelltools -c conda-forge ripgrep fd-find bat eza zoxide btop fzf
$ conda activate shelltools
</pre>

<ul>
<li><b>ripgrep</b>, run as <b>rg</b>, instead of grep -r. It searches a whole directory tree by default, much faster, and shows file names and line numbers. rg -z also looks inside gzipped files, which is handy for compressed data. The catch: by default it skips hidden files, binary files and anything listed in a .gitignore. If rg finds nothing where you are sure there is a match, try rg -uuu, which searches everything.</li>
<li><b>fd</b> instead of find. fd -e vcf finds every file ending in .vcf below the current directory, where find needs find . -name '*.vcf'. It skips hidden and ignored files just like rg does. The conda package is called fd-find, but the command is fd.</li>
<li><b>bat</b> instead of cat for reading a file yourself. It adds line numbers, syntax highlighting for scripts, and paging for long files. When you pipe it into another command it behaves like plain cat, so it does not break pipelines.</li>
<li><b>eza</b> instead of ls. It uses colours and icons, can show git status next to each file with eza -l --git, and eza --tree --level=2 draws the directory tree.</li>
<li><b>zoxide</b>, run as <b>z</b>, alongside cd. It remembers the directories you visit, so z proj jumps to the directory you use most whose path contains proj, wherever you are. It needs one line in your ~/.bashrc, eval "$(zoxide init bash)", which the startup files lesson explains. It does not change how paths work: plain cd with relative and absolute paths still behaves exactly as before.</li>
<li><b>btop</b> instead of htop. The same information, plus graphs of CPU, memory, disk and network over time.</li>
<li><b>fzf</b>, a fuzzy finder. Give it a list and you type a few letters to narrow it down interactively. The best-known use is searching your command history: add eval "$(fzf --bash)" to your ~/.bashrc and Ctrl-R becomes much more pleasant.</li>
</ul>

A word of caution if you take a liking to them. Some people alias the old names to the new tools, for example alias ls=eza. That works, but the output and flags are not identical, so a command copied from a tutorial can behave differently for you than for the author. And when you move to a new server or write a script someone else will run, the classic tools are the ones you can count on.

## Exercise

<ol>
<li>Create the shelltools environment above and activate it.</li>
<li>In a directory with some files in it, search for a word with grep -r and then with rg, and compare the output.</li>
<li>Run bat on a script you wrote earlier, and eza --tree --level=2 in your home directory.</li>
</ol>

## Quiz Question

Why might rg find no match in a file where grep -r does?

## Quiz Answer

rg skips hidden files, binary files and files listed in .gitignore by default
