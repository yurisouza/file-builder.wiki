## Escrevendo um arquivo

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

### Adiciona um cabeçalho ao arquivo.
```
void AddHeader(LineBuilder line)
```

### Adiciona uma nova linha no arquivo.
```
void AddLine(LineBuilder line)
```

### Adiciona um texto à linha atual na coluna específica.
* **column >** Número da coluna. O valor mínimo é 1.
* **text >** Texto a ser inserido na coluna.
```
void AddText(int column, string text)
```

### Adiciona um texto à linha atual na próxima coluna disponível.
* **text >** Texto a ser inserido na coluna disponível
```
void AddText(string text)
```

### Adiciona textos à linha atual nas colunas disponíveis sequencialmente.
* **texts >** Textos a serem inseridos.
```
void AddTexts(params string[] texts)
```

### Cria o arquivo com o cabeçalho, se houver, e todas as linhas adicionadas.
* **returns >** Retorna o arquivo como byte da matriz.
```
byte[] BuildFileStream()
```

### Cria o arquivo com o cabeçalho, se houver, e todas as linhas adicionadas.
```
string BuildFileString()
```

### Crie uma nova linha para o arquivo.
```
void NewLine()
```