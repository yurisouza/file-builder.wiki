## Writing a file

```
var separator = ";";
var file = new WriteFile(separator)

var header = new LineBuilder();
header.AddTexts("name", "lastname", "mail");

file.AddHeader(header);

//We can create an instance of LineBuilder and add it to the file.
var line = new LineBuilder();
line.AddTexts("Iron", "Man", "man.iron@marvel.com");

//Or simply declare a new line and add the content.
//Until a new line is declared, content will be added to that current line.
file.NewLine();
file.AddTexts("Iron", "Man", "man.iron@marvel.com");

//You can also add a specific column.
file.NewLine();
file.AddText(2, "Man");
file.AddText(1, "Iron");
file.AddText(3, "man.iron@marvel.com");

Byte[] resultInByte = file.BuildFileStream();
string resultInString = file.BuildFileString();
```
The result of the file would be:
```
name;lastname;mail
Iron;Man;man.iron@marvel.com
Iron;Man;man.iron@marvel.com
Iron;Man;man.iron@marvel.com
```

## Methods available

### Adds a header to the file.
```
void AddHeader(LineBuilder line)
```

### Adds a new line on file.
```
void AddLine(LineBuilder line)
```

### Adds a text to the current line in the specific column.
* **column >** Number of column. The minimum value it's 1.
* **text >** Text to be inserted at the column.
```
void AddText(int column, string text)
```

### Adds a text to the current line in the next column available.
* **text >** Text to be inserted at the column available.
```
void AddText(string text)
```

### Adds texts to the current line in columns available sequentially.
* **texts >** Texts to be inserted.
```
void AddTexts(params string[] texts)
```

### Builds the file with the header, if any, and all added lines.
* **returns >** Returns file as array byte.
```
byte[] BuildFileStream()
```

### Builds the file with the header, if any, and all added lines.
```
string BuildFileString()
```

### Create a new line to the file.
```
void NewLine()
```