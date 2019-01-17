- Great article: https://hackernoon.com/boost-your-productivity-using-markdown-b8a84fc2a089
- Interesting tool: https://boostnote.io

### Headings

```
# h1
## h2
### h3
standard
```

### Emphasis

```
*Italic*
**Bold**
~~Negative~~
```

*Italic*
**Bold**
~~Negative~~

### Fold

```
<details><summary>Boostnote is a notepad corresponding to markdown notation, which is a tool for organizing and sharing information.</summary>
- Features - <br>
· Search function to find memos in one shot
· Supports markdown notation <br>
· Support for Mac, Windows, Linux, iOS, Android <br>
· Export and import to Plain text (.txt), Markdown (.md) format <br>
· Supports PDF saving <br>
· Can be used offline <br>
· Synchronize to dropbox etc. with setting <br>
· Supports theme colors and numerous fonts <br>
</details>
```

<details><summary>Boostnote is a notepad corresponding to markdown notation, which is a tool for organizing and sharing information.</summary>
- Features - <br>
· Search function to find memos in one shot
· Supports markdown notation <br>
· Support for Mac, Windows, Linux, iOS, Android <br>
· Export and import to Plain text (.txt), Markdown (.md) format <br>
· Supports PDF saving <br>
· Can be used offline <br>
· Synchronize to dropbox etc. with setting <br>
· Supports theme colors and numerous fonts <br>
</details>

### List

```
- List 1
- List 2
* List 3
* List 4
```

- List 1
- List 2
* List 3
* List 4

### Link

```
[Boostnote](https://boostnote.io)
```

[Boostnote](https://boostnote.io)

### Checkbox

```
- [x] Task 1
- [ ] Task 2
```

- [x] Task 1
- [ ] Task 2

### Quotation

```
> Quotation

> A long line that wraps onto a different 
line is part of the quote.
```

> Quotation

> A long line that wraps onto a different 
line is part of the quote.

### Horizontal Line

```
--------
```

--------

### Image

```
![Image title](https://boostnote.io/assets/img/logo.png)
```

![Image title](https://boostnote.io/assets/img/logo.png)

### Source Code

` ```javascript code here ``` `

```javascript
Render: function () {
  Return (
    <div className="commentBox">
      <h1> Comments </h1>
      <CommentList data={this.state.data} />
      <CommentForm onCommentSubmit={this.handleCommentSubmit} />
    </div>
  );
}
```

` ```ruby code here ``` `

```ruby 
a = [4,6,7,5]  # simple array declaration 
a.length     # => 4
a.rotate     # => [6, 7, 5, 4]
a.sort      # => [4, 5, 6, 7]
a.sort.reverse  # => [7, 6, 5, 4]
```

` ```shell code here ``` `

```shell 
sudo chown -R me:group my folder
```

### Sequence

This requires https://bramp.github.io/js-sequence-diagrams/

​```sequence
Alice->Bob: Hello Bob, how are you?
Note right of Bob: Bob thinks
Bob-->Alice: I am good thanks!
​```

### Flowchart

This requires flowchart.js http://flowchart.js.org/

​```flow
st=>start: Start
op=>operation: Your Operation
cond=>condition: Yes or No?
e=>end

st->op->cond
cond(yes)->e
cond(no)->op
​```