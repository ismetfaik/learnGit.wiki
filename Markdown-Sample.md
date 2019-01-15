# MARKDOWN

# Youtube videos
They can't be added directly but you can add an image with a link to the video like this:

<a href="http://www.youtube.com/watch?feature=player_embedded&v=evZuXPlbBuE" target="_blank"><img src="http://img.youtube.com/vi/evZuXPlbBuE/0.jpg" alt="IMAGE ALT TEXT HERE" width="240" height="180" border="0" /></a>

Or, in pure Markdown, but losing the image sizing and border:

[![IMAGE ALT TEXT HERE](http://img.youtube.com/vi/evZuXPlbBuE/0.jpg)](http://www.youtube.com/watch?v=evZuXPlbBuE)

----------------------------

# Line Breaks
Here's a line for us to start with.

This line is separated from the one above by two newlines, so it will be a *separate paragraph*.

This line is also a separate paragraph, but...
This line is only separated by a single newline, so it's a separate line in the *same paragraph*.

----------------------------

# Horizontal Rule
Hyphens

***

Asterisks

___

Underscores

----------------------------

# Inline HTML

<dl>
  <dt>Definition list</dt>
  <dd>Is something people use <font color='red'>bar</font> <strong style="color:#606">sometimes</strong>.</dd>

  <dt>Markdown in HTML</dt>
  <dd>Does *not* work **very** well. Use HTML <em>tags</em>.</dd>
</dl>

----------------------------

# Blockquotes

> Blockquotes are very handy in email to emulate reply text.
> This line is part of the same quote.

Quote break.

> This is a very long line that will still be quoted properly when it wraps. Oh boy let's keep writing to make sure this is long enough to actually wrap for everyone. Oh, you can *put* **Markdown** into a blockquote.

----------------------------

# Tables

Colons can be used to align columns.

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |

<table style="border-collapse: collapse; border-spacing: 0; margin: 1em 0;" cellpadding="10">
<tr><td style="border: 1px solid #DDD; padding: 6px 13px; background-color:FFFF99;">aaa</td><td style="border: 1px solid #DDD; padding: 6px 13px;">bbb</td><td style="border: 1px solid #DDD; padding: 6px 13px;">ccc</td></tr>
<tr><td style="border: 1px solid #DDD; padding: 6px 13px;">aaa</td><td style="border: 1px solid #DDD; padding: 6px 13px;">bbb</td><td style="border: 1px solid #DDD; padding: 6px 13px;">ccc</td></tr>
<tr><td style="border: 1px solid #DDD; padding: 6px 13px;">aaa</td><td style="border: 1px solid #DDD; padding: 6px 13px;">bbb</td><td style="border: 1px solid #DDD; padding: 6px 13px;">ccc</td></tr>
<tr><td style="border: 1px solid #DDD; padding: 6px 13px;">aaa</td><td style="border: 1px solid #DDD; padding: 6px 13px;">bbb</td><td style="border: 1px solid #DDD; padding: 6px 13px;">ccc</td></tr>
<tr><td style="border: 1px solid #DDD; padding: 6px 13px;">aaa</td><td style="border: 1px solid #DDD; padding: 6px 13px;">bbb</td><td style="border: 1px solid #DDD; padding: 6px 13px;">ccc</td></tr>
<tr><td style="border: 1px solid #DDD; padding: 6px 13px;">aaa</td><td style="border: 1px solid #DDD; padding: 6px 13px;">bbb</td><td style="border: 1px solid #DDD; padding: 6px 13px;">ccc</td></tr>
<tr><td style="border: 1px solid #DDD; padding: 6px 13px;">aaa</td><td style="border: 1px solid #DDD; padding: 6px 13px;">bbb</td><td style="border: 1px solid #DDD; padding: 6px 13px;">ccc</td></tr>
</table>

The outer pipes (|) are optional, and you don't need to make the raw Markdown line up prettily. You can also use inline Markdown.

Markdown | Less | Pretty
--- | --- | ---
*Still* | `renders` | **nicely**
1 | 2 | 3

----------------------------

# Code and Syntax Highlighting

Inline `code` has `back-ticks around` it.

```javascript
var s = "JavaScript syntax highlighting";
alert(s);
```

```python
s = "Python syntax highlighting"
print s
```

```html
<article class="@Page.IzoCss"><div class="panel pad-pnl">
	<h5>Dictionary</h5>
	@{
		var myScores = new Dictionary<string, int>();
		myScores.Add("test1", 71);
		myScores.Add("test2", 82);
		myScores.Add("test3", 100);
		myScores.Add("test4", 59);
		var testScoreThree = myScores["test3"];
	}
	<p>My score on test 3 is: @myScores["test3"]%</p>
	@{myScores["test4"] = 79;}
	<p>My corrected score on test 4 is: @myScores["test4"]%</p>
	<p>@testScoreThree</p>
</div></article>
```

```
No language indicated, so no syntax highlighting.
But let's throw in a <b>tag</b>.
```

----------------------------

# Images

Inline-style:
![alt text](http://www.monasdyas.com/img/logoson.png "Logo Title Text 1")

![](http://www.monasdyas.com/img/logoson.png)

Reference-style:
![alt text][http://www.monasdyas.com/img/logoson.png]

----------------------------

# Links

// https://www.google.com

[I'm an inline-style link](https://www.google.com)

[I'm an inline-style link with title](https://www.google.com "Google's Homepage")

[I'm a reference-style link][Arbitrary case-insensitive reference text]

[You can use numbers for reference-style link definitions][1]

Or leave it empty and use the [link text itself]

Some text to show that the reference links can follow later.

----------------------------

# Lists

1. First ordered list item
2. Another item
   * Unordered sub-list.
1. Actual numbers don't matter, just that it's a number
   1. Ordered sub-list
4. And another item.
   You can have properly indented paragraphs within list items. Notice the blank line above, and the leading spaces (at least one, but we'll use three here to also align the raw Markdown).
   To have a line break without a paragraph, you will need to use two trailing spaces.  
   Note that this line is separate, but within the same paragraph.  
   (This is contrary to the typical GFM line break behaviour, where trailing spaces are not required.)

* Unordered list can use asterisks
- Or minuses
+ Or pluses

----------------------------

# Emphasis

Emphasis, aka italics, with *asterisks* or _underscores_.

Strong emphasis, aka bold, with **asterisks** or __underscores__.

Combined emphasis with **asterisks and _underscores_**.

Strikethrough uses two tildes. ~~Scratch this.~~

-----------------------------------

# Headers
## H2
### H3
#### H4
##### H5
###### H6

Alt-H1
======

Alt-H2
------

--------------------------------------

# Flowchart

```flowchart
st=>start: Start:>http://www.google.com[blank]
e=>end:>http://www.google.com
op1=>operation: My Operation
sub1=>subroutine: My Subroutine
cond=>condition: Yes or No?:>http://www.google.com
io=>inputoutput: catch something…
st->op1->cond
cond(yes)->io->e
cond(no)->sub1(right)->op1
```

--------------------------------------

# Sequence

```sequence
Title: Here is a title
A-> B: Normal line
B -> C: Dashed line
C -> D: Open arrow
D -> A: Dashed open arrow
```