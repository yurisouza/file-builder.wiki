### Ler um arquivo
É possível ler arquivos com ou sem header e mapear as propriedades caso tenham nome diferente. Veja um exemplo de leitura de arquivo com header:

Pessoa.txt
```
nome;sobrenome;email
Iron;Man;man.iron@marvel.com
Captain;America;america.captain@marvel.com
```

Considere a classe:
```
public class Pessoa
{
    public string Email { get; set; }
    public string Nome { get; set; }
    public string Sobrenome { get; set; }
}
```
```
var stream = new FileStream("Pessoa.txt", FileMode.OpenOrCreate);

//Stream, Separador, Tem Header
var file = new ReadFile(stream, ";", true);

while (file.NextLine())
    var pessoa = file.ReadCurrentLine<Pessoa>();
```

Se o header do seu arquivo possui nomes distintos da sua entidade, basta usar o Mapping:
Anonimous.txt
```
first;second;third
Iron;Man;man.iron@marvel.com
Captain;America;america.captain@marvel.com
```

```
public class PessoaMapping : EntityMapping<Pessoa>
    {
        public PersonMapping()
        {
            MapProperty("first", p => p.Nome);
            MapProperty("second", p => p.Sobrenome);
            MapProperty("third", p => p.Email);
        }
    }
```
```
var stream = new FileStream("Anonimous.txt", FileMode.OpenOrCreate);

//Stream, Separador, Tem Header
var file = new ReadFile(stream, ";", true);

var mapping = new PessoaMapping();

while (file.NextLine())
    Pessoa pessoa = file.ReadCurrentLine(mapping);
```

É possível ler palavra por palavra da linha caso não deseje mapear diretamente para uma entidade.
```
var stream = new FileStream("Pessoa.txt", FileMode.OpenOrCreate);

//Stream, Separador, Tem Header
var file = new ReadFile(stream, ";", true);

while (file.NextLine())
{
   var nome = readFile.ReadText("nome");
   var sobrenome = readFile.ReadText("sobrenome");
   var email = readFile.ReadText("email");
   
   //Faz alguma coisa...
}
```

## Métodos disponíveis

### Obtém a posição da linha atualmente sendo lida. A posição inicial é 1.
* **returns >** Retorna um número que corresponde à linha que está sendo lida atualmente.
```
int GetCurrentLine()
```

### Retorne se o arquivo estiver vazio ou não.
* **considerHeader >** O cabeçalho é considerado para dizer se o arquivo está vazio.
* **returns >** Retorne true se o arquivo estiver vazio.
```
bool IsEmpty(bool considerHeader = false)
```

### Retornar se o arquivo tiver cabeçalho.
```
bool HasHeader()
```

### Vá para a próxima linha do arquivo, se existir.
* **returns >** Retorna true se houver uma nova linha no arquivo.
```
bool NextLine()
```

### Obtém a linha atual como objeto.
* **T >** Onde T é uma classe
* **returns >** Retorna um objeto da linha atual.
```
T ReadCurrentLine<T>()
```

### Obtém a linha atual como objeto usando o mapeamento.
* **TEntity >** Onde T é uma classe e uma nova instância.
* **returns >** Retorna um objeto da linha atual.
```
TEntity ReadCurrentLine<TEntity>(EntityMapping<TEntity> mapping)
```

### Obtém o texto da próxima coluna disponível.
* **returns >** Retorne o texto da próxima coluna disponível.
```
string ReadNextText()
```

### Obtém um texto em uma coluna da linha atual.
* **position >** Número da coluna que você deseja obter a palavra.
* **returns >** Retorna o texto da linha atual de uma coluna específica.
```
string ReadText(int position)
```

### Obtém um texto em uma coluna da linha atual.
* **headerName >** Número da coluna que você deseja obter a palavra.
* **returns >** Retorna o texto da linha atual de uma coluna específica.
```
string ReadText(string headerName)
```

### Retorna o texto da linha atual de uma coluna específica....
```
void ResetLinePosition()
```