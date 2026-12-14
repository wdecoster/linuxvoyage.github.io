# Wildcards (globs)

## Lesson Content

Sooner or later you will want to do something to a whole set of files at once: every compressed VCF, every sample from one run. Typing out the names is not the answer. Wildcards are.

Make a few empty files to practise on:

<pre>$ touch sample1.vcf.gz sample2.vcf.gz sample10.vcf.gz sample1.vcf.gz.tbi notes.txt</pre>

Now list only the compressed VCFs:

<pre>$ ls *.vcf.gz
sample1.vcf.gz  sample10.vcf.gz  sample2.vcf.gz</pre>

The <b>&#42;</b> means "any number of characters, including none". So *.vcf.gz matches every name that ends in .vcf.gz, whatever comes before it. The index file sample1.vcf.gz.tbi is not included, because its name does not end in .vcf.gz.

There are three wildcards worth knowing:

<ul>
<li><b>&#42;</b> matches any number of characters, including none.</li>
<li><b>?</b> matches exactly one character.</li>
<li><b>[ ]</b> matches exactly one of the characters inside the brackets, so [12] matches a 1 or a 2.</li>
</ul>

<pre>
$ ls sample?.vcf.gz
sample1.vcf.gz  sample2.vcf.gz

$ ls sample1*
sample1.vcf.gz  sample1.vcf.gz.tbi  sample10.vcf.gz
</pre>

The first leaves out sample10, because ? stands for one character and 10 is two. The second catches more than you might have meant: * does not stop at a dot, so sample1* matches the index file and sample10 as well. Be as specific as you need to be.

<b>The shell does the matching, not the command.</b> This is the important part. Before ls ever runs, the shell replaces *.vcf.gz with the list of matching filenames, and ls only receives ordinary names, as if you had typed them yourself. That means wildcards work the same way with every command, and you can always see what a pattern turns into by handing it to echo:

<pre>$ echo sample?.vcf.gz
sample1.vcf.gz sample2.vcf.gz</pre>

You will often see these patterns called <b>globs</b>, and the expansion called <b>globbing</b>. Same thing.

A few behaviours that follow from this, and that catch everyone at least once:

<ul>
<li><b>No match means no expansion.</b> If nothing matches, bash leaves the pattern as it is and passes it on. So ls *.vcf gives ls: cannot access '*.vcf': No such file or directory. That message does not mean you typed something wrong, it means there are no files ending in .vcf here. Note that *.vcf does not match sample1.vcf.gz, because that name does not end in .vcf.</li>
<li><b>Hidden files are skipped.</b> * does not match names starting with a dot, just as ls does not show them without -a.</li>
<li><b>Only the current directory, unless you say otherwise.</b> *.vcf.gz is a relative path, so it is matched in the directory you are in. data/*.vcf.gz looks in data instead.</li>
<li><b>Quotes switch it off.</b> ls "*.vcf.gz" looks for a file literally named *.vcf.gz. Usually that is a mistake, but sometimes it is exactly what you want: when a command does its own matching, like find in a later lesson, you quote the pattern so that the command receives it untouched.</li>
<li><b>Look before you delete.</b> Wildcards are at their most dangerous with rm. Run ls with the pattern first, check the list, and only then run rm with the same pattern.</li>
</ul>

Later in the course you will meet regular expressions, which also use * but give it a different meaning. A wildcard is for matching filenames in the shell; a regular expression is for matching text inside tools like grep. Keep them apart in your head.

## Exercise

<ol>
<li>Create the practice files above with touch.</li>
<li>Use echo to predict what *.gz, sample[12]* and *.vcf turn into, then run ls with each to check.</li>
<li>Write a single pattern that matches the three .vcf.gz files and nothing else. Then write one that matches only the index file.</li>
</ol>

## Quiz Question

What does the shell pass to ls when you run ls *.vcf in a directory with no files ending in .vcf?

## Quiz Answer

*.vcf
