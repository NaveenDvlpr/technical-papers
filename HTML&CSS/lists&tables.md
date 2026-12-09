# Lists and Tables
In HTML we have three type of lists.
* Unordered list
* Ordered lists
* Descriptive lists

### Unordered lists
A list without any specific order like numbers and alphabets. We use bulletin points for each list item.
```HTML
<h4>Shopping list</h4>
<ul>
    <li>Milk</li>
    <li>Ground nuts</li>
    <li>Eggs</li>
    <li>Rice</li>
    <li>Cleaning produts</li>
    <ul>
        <li>Detergent</li>
        <li>Washing soda</li>
        <li>Washing bar</li>
        <li>Fabric softener</li>
    </ul>
</ul>

```

### Ordered list
Ordered list contains ordered list items. We have a number prefix for ordered list items.
```HTML
<h4>To Do</h4>
<ol>
    <li>Prepare technical papers</li>
    <li>Submit practice drills</li>    
</ol>
```

### Descriptive lists
A description list is made of key value pair.

```HTML
<h4>Mythical creatures</h4>
<dl>
    <dt>dragon</dt>
    <dd>Description of dragon...</dd>
    <dt>phoenix</dt>
    <dd>Description of phoenix...</dd>
    <dt>vampire</dt>
    <dd>Description of vampire...</dd>
</dl>
```

## Tables
* \<table></table> creates a table element. The table content will be present between the closing and opening tags.
* \<tr></tr> creates a new row in the table. It contains \<th> and \<td> tags as content.
* \<th>heading</th> This tag mentions the table header
* \<td>data</td> This tag has actual data values.

Align attribute aligns the text in a specified manner.

```HTML
<table border=2px>
    <tr>
        <th>month:</th>
        <th>January</th>
        <th>Febrauary</th>
        <th>March</th>
        <th>April</th>
    </tr>
    <tr>
        <th>income:</th>
        <td>1238</td>
        <td>3438</td>
        <td>1597</td>
        <td>6789</td>
    </tr>
    <tr>
        <th>expenses:</th>
        <td>2234</td>
        <td>2500</td>
        <td>1233</td>
        <td>3003</td>
    </tr>
</table>

```

### References
[HTML&CSS - Shay Howe](https://learn.shayhowe.com/)
[MDN HTML](https://developer.mozilla.org/en-US/docs/Web/HTML)
