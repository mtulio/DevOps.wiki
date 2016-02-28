
# MARKDOWN 

* [TABLES](#tables)
* [REFERENCES](#references)

## TABLES

### TABLES - EXAMPLE 01

<table>
<thead>
<tr>
  <th>First Header</th>
  <th>Second Header</th>
</tr>
</thead>
<tbody>
<tr>
  <td>Content Cell</td>
  <td>Content Cell</td>
</tr>
<tr>
  <td>Content Cell</td>
  <td>Content Cell</td>
</tr>
</tbody>
</table>

### EXAMPLE 02

| First Header  | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |

### EXAMPLE 03

| Item      | Value |
| --------- | -----:|
| Computer  | $1600 |
| Phone     |   $12 |
| Pipe      |    $1 |

### EXAMPLE 04

| Function name | Description                    |
| ------------- | ------------------------------ |
| `help()`      | Display the help window.       |
| `destroy()`   | **Destroy your computer!**     |

### EXAMPLE 05

| First Header  | Second Header | Third Header         |
| :------------ | :-----------: | -------------------: |
| First row     | Data          | Very long data entry |
| Second row    | **Cell**      | *Cell*               |
| Third row     | Cell that spans across two columns  ||

### EXAMPLE 06

| MODULE | DESCRIPTION | PRIMARY [MODULE(S)] DEPENDENCE | FILE | PACKAGE |
|:-:|:-:|:-:|:-:|:-:|
| [*mtulio-roles*](#mtulio-roles) | Puppet Business Layer | [stdlib](#stdlib), [mtulio-roles](#mtulio-profiles) |

### EXAMPLE 07

| a | a | a | a | a |
|---|---|---|---|---|
| b | b | b | b | b |
| c | c | c | c |   |
| d | a | a | c |   |

*** 

| a | a | a | a | a |
|:--|:--|:--|:--|:--|
| b | b | b | b | b |
| c | c | c | c |   |
| d | a | a | c |   |

*** 

| a | a | a | a | a |
|--:|--:|--:|--:|--:|
| b | b | b | b | b |
| c | c | c | c |   |
| d | a | a | c |   |

*** 

| a | a | a | a | a |
|:-:|:-:|:-:|:-:|:-:|
| b | b | b | b | b |
| c | c | c | c |   |
| d | a | a | c |   |

***

| Tables   |      Are      |  Cool |
|----------|:-------------:|------:|
| col 1 is |  left-aligned | $1600 |
| col 2 is |    centered   |   $12 |
| col 3 is | right-aligned |    $1 |
    


## REFERENCES

### BLOCKQUOTE

> > > > This is a text with blockquote

### DEFINITION LISTS
<dl>
  <dt>Definition list</dt>
  <dd>Is something people use sometimes.</dd>

  <dt>Markdown in HTML</dt>
  <dd>Does *not* work **very** well. Use HTML <em>tags</em>.</dd>
</dl>

### FOOTNOTE

<p>That's some text with a footnote.
   <sup id="fnref-1"><a href="#fn-1" class="footnote-ref">1</a></sup></p>

<div class="footnotes">
<hr />
<ol>

<li id="fn-1">
<p>And that's the footnote.
   <a href="#fnref-1" class="footnote-backref">&#8617;</a></p>
</li>

</ol>
</div>


*** 
# BOOKMARKED

* [Byword MultiMarkdown Guide](https://bywordapp.com/markdown/guide.html)
* [php Markdown Extra](https://michelf.ca/projects/php-markdown/extra/#table)
