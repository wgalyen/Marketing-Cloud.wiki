Have you ever tried to insert AMPscript into Free Form Content Block? Then you know for sure they don't like each other very much!

As a matter of fact, the WYSIWYG behind the Free Form formats the HTML every time we open the Free Form or when we click on the Content tab.

# Problem

The formatting rules are strict and therefore every AMPscript line is seen as a simple line of text. The problem occurs when we put our AMPscript inside an HTML tag that only accepts a particular tag as a child.

For example, the ***\<ul>*** tag only accept ***\<li>*** tag as a child and therefore the following code:

```html
<ul>
  <li>Item 2</li>
  %%[ IF @v == 1 THEN ]%%
  <li>Item 2</li>
  %%[ ENDIF ]%%
</ul>
```

Will result in this mess after closing and opening the Free Form or clicking on the Content tab:

```html
<ul>
  <li>
    Item 2
  </li>
  <li>
    %%[ IF @v == 1 THEN ]%%</li>
  <li>
    Item 2
  </li>
  <li>
    %%[ ENDIF ]%%</li>
</ul>
```

# Solution

The solution is pretty simple! Just wrap your AMPscript code blocks in HTML comment tags. In this way, formatting will be ignored and the AMPscript will be executed properly.

```html
<ul>
  <li>Item 2</li>
  <!--%%[ IF @v == 1 THEN ]%%-->
  <li>Item 2</li>
  <!--%%[ ENDIF ]%%-->
</ul>
```

