### Reading a file
You can read files with or without header and map as properties if they have a different name. Here's an example of reading header file:

Person.txt
```
name;lastname;mail
Iron;Man;man.iron@marvel.com
Captain;America;america.captain@marvel.com
```

Consider the class:
```
public class Person
{
    public string Mail { get; set; }
    public string Name { get; set; }
    public string Lastname { get; set; }
}
```
```
var stream = new FileStream("Person.txt", FileMode.OpenOrCreate);

//Stream, Separator, Has Header
var file = new ReadFile(stream, ";", true);

while (file.NextLine())
    var person = file.ReadCurrentLine<Person>();
```

If your file header has different names of your entity, just use Mapping:
Anonimous.txt
```
first;second;third
Iron;Man;man.iron@marvel.com
Captain;America;america.captain@marvel.com
```

```
public class PersonMapping : EntityMapping<Person>
    {
        public PersonMapping()
        {
            MapProperty("first", p => p.Name);
            MapProperty("second", p => p.Lastname);
            MapProperty("third", p => p.Mail);
        }
    }
```
```
var stream = new FileStream("Anonimous.txt", FileMode.OpenOrCreate);

//Stream, Separator, Has Header
var file = new ReadFile(stream, ";", true);

var mapping = new PersonMapping();

while (file.NextLine())
    Person person = file.ReadCurrentLine(mapping);
```

You can read word for word from the line if you do not want to map directly to an entity.
```
var stream = new FileStream("Person.txt", FileMode.OpenOrCreate);

//Stream, Separator, Has Header
var file = new ReadFile(stream, ";", true);

while (file.NextLine())
{
   var name = readFile.ReadText("name");
   var lastname = readFile.ReadText("lastname");
   var mail = readFile.ReadText("mail");
   
   //Make something...
}
```

## Methods available

### Gets the position of the line currently being read. The begin position is 1.
* **returns >** Returns a number that corresponds to the line currently being read.
```
int GetCurrentLine()
```

### Return if file is empty or not.
* **considerHeader >** Header is considered to tell if the file is empty
* **returns >** Return true if the file is empty.
```
bool IsEmpty(bool considerHeader = false)
```

### Return if o file has header
```
bool HasHeader()
```

### Go to next line of file if exists.
* **returns >** Returns true if there is a new line in the file.
```
bool NextLine()
```

### Gets the current line as object.
* **T >** Where T is a class.
* **returns >** Returns an object of the current line.
```
T ReadCurrentLine<T>()
```

### Gets the current line as object using mapping.
* **TEntity >** Where TEntity  is a class and a new instance.
* **returns >** Returns an object of the current line.
```
TEntity ReadCurrentLine<TEntity>(EntityMapping<TEntity> mapping)
```

### Gets text of next column available.
* **returns >** Return the text of next column available.
```
string ReadNextText()
```

### Gets a text in a column of the current line.
* **position >** Column number you want to get the word.
* **returns >** Returns the text of the current line of a specific column.
```
string ReadText(int position)
```

### Gets a text in a column of the current line.
* **headerName >** Column number you want to get the word.
* **returns >** Returns the text of the current line of a specific column.
```
string ReadText(string headerName)
```

### Set the first line of the file to the current line. Header is disregarded, if there is.
```
void ResetLinePosition()
```