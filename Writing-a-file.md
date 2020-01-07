## Escrever um arquivo
Quando vamos escrever um arquivo, construimos linha por linha.

```
var separator = ";";
var file = new WriteFile(separator)

var header = new LineBuilder();
header.AddTexts("nome", "sobrenome", "email");

file.AddHeader(header);

//Podemos criar uma instancia de LineBuilder e adicioná-la ao arquivo.
var line = new LineBuilder();
line.AddTexts("Iron", "Man", "man.iron@marvel.com");

//Ou simplesmente declarar uma nova linha e adicionar o conteúdo. 
//Enquanto não for declarado uma nova linha, o conteúdo será adicionado nessa linha atual.
file.NewLine();
file.AddTexts("Iron", "Man", "man.iron@marvel.com");

//Também é possível adicionar em uma coluna específica.
file.NewLine();
file.AddText(2, "Man");
file.AddText(1, "Iron");
file.AddText(3, "man.iron@marvel.com");

Byte[] resultInByte = file.BuildFileStream();
string resultInString = file.BuildFileString();
```
O resultado do arquivo seria:
```
nome;sobrenome;email
Iron;Man;man.iron@marvel.com
Iron;Man;man.iron@marvel.com
Iron;Man;man.iron@marvel.com
```

## Métodos disponíveis

### Adds a header to the file.
```
void AddHeader(LineBuilder line)
```

### Adds a new line on file.
```
void AddLine(LineBuilder line)
```

### Adds a text to the current line in the specific column.
* **column >** Number of column. Minimum value it's 1.
* **text >** Text to be insert at column.
```
void AddText(int column, string text)
```

### Adds a text to the current line in the next column available.
* **text >** Text to be insert at column available.</param>
```
void AddText(string text)
```

### Adds texts to the current line in columns available sequentially.
* **texts >** Texts to be insert.
```
void AddTexts(params string[] texts)
```

Builds the file with the header, if any, and all added lines.
* **returns >** Returns file as array byte.
```
byte[] BuildFileStream()
```

Builds the file with the header, if any, and all added lines.
```
string BuildFileString()
```

Create a new line to the file.
```
void NewLine()
```