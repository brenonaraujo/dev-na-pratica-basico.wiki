O que podemos fazer com TypeScript
---
### Testando o TypeScript
Acesse: [https://www.typescriptlang.org/Playground](https://www.typescriptlang.org/Playground). O Playground é um pequeno editor TypeScript que, além de checar possíveis erros de sintaxe, também compila automaticamente o código para Javascript, no qual você pode testá-lo. 

### Tipos de variáveis
Uma das funcionalidades do TypeScript é criar variáveis com tipos definidos, assim como é feito no Java.

### Tipos primitivos
```typescript
const nome: string = "Fulano de tal";
``` 

* boolean: Pode assumir os valores true ou false
* number: Assume qualquer número, como inteiro ou ponto flutuante.
* string: Tipo texto, pode ser atribuído com aspas simples ou duplas.
```typescript
const nome: string = "Fulano de tal";
``` 


### Arrays
Arrays no TS podem ser criados através de duas formas. A primeira delas, usa-se [] na definição do tipo da variável e a segunda é mais conhecida como “generics” e usa <> para definir o tipo.

```typescript
const list:number[] = [1, 2, 3];
const list:Array<number> = [1,2,3];
``` 

Pode-se usar tipos complexos na criação de arrays:

```typescript

class Pessoa{
    nome:string;
    constructor(nome:string){
        this.nome = nome;
    }
    sayHello():string{
        return "Hello, " + this.nome;
    }
}

const fulano = new Pessoa("fulano");
const beltrano = new Pessoa("beltrano");

const pessoas:Pessoa[]= new Array();
pessoas.push(fulano);
pessoas.push(beltrano);



let div = document.createElement('div');
div.style.padding = "30px";
div.style.textAlign = "center";
div.style.minHeight = "300px";
div.style.height = "auto";
div.style.width = "100%";
div.style.fontSize = "50px";

let texto: string = "";

pessoas.forEach( (p:Pessoa) =>
    texto = `${texto} ${p.sayHello()} \n` 
);

div.innerText = texto;

document.body.appendChild(div);

``` 

Neste exemplo, criamos uma classe chamada Pessoa, adicionando a propriedade nome, o método construtor e o método sayHello. Depois, criamos duas variáveis fulano e beltrano, e adicionamos à variável pessoas, que é um array de vaiáveis do tipo Pessoa.
Após usar o método push para adicionar as variáveis no array, usamos o método forEach para percorrer cada item deste array e exibir uma mensagem na div.

### Enum
Enums são velhos conhecidos do C#, e usados como “datatype”, que podem definir um status por exemplo.

```typescript
enum Color {Red, Green, Blue};
const c: Color = Color.Green;

enum Color {Red = 'Red', Green = 'Green', Blue = 'Blue'};
const co: Color = Color.Green;
``` 

### Any
Uma variável do tipo Any pode assumir qualquer valor.
```typescript
let notSure: any = 4;
notSure = "maybe a string instead";
notSure = false;

let list:any[] = [1, true, "free"];
list[1] = 100;
``` 

### Void
O void é usado para determinar que um método não retorna nenhum valor, conforme o exemplo a seguir.

```typescript
function getName(): void {
    alert("My Name is");
}
``` 

### Classes
O conceito de classes no TypeScript é o mesmo de uma classe em qualquer linguagem orientada a objetos. As classes no TypeScript seguem o padrão ECMAScript 6. A classe possui uma sintaxe muito familiar com c#.

```typescript
class Pessoa{
    nome: string;
    constructor(nome:string){
        this.nome = nome;
    }
    sayHello(){
        return "Hello, " + this.nome;
    }
}
const p = new Pessoa("Fulano de tal");
``` 
O construtor é definido pela palavra constructor. Métodos não necessitam da palavra function, bastando apenas usar(). Perceba que, no exemplo apresentado, não definimos visibilidade das propriedades da classe, nem o tipo de retorno do método sayHello. É claro que podemos definir estes parâmetros seguindo os conceitos de orientação a objeto.

```typescript
class Pessoa{
    private nome: string;
    constructor(nome:string){
        this.nome = nome;
    }
    public sayHello(): string{
        return "Hello, " + this.nome;
    }
}
const p = new Pessoa("Fulano de tal");
``` 

### Visibilidade de métodos e propriedades
Métodos e propriedades de uma classe podem assumir a visibilidade: private, public e protected.

### Herança
A herança entre uma classe e outra é definida pela palavra extends. Pode-se sobrecarregar métodos e usar a palavra super para chamar o método da classe pai.

```typescript
class Animal {
    name:string;
    constructor(theName: string) { this.name = theName; }
    move(meters: number = 0) {
        alert(this.name + " moved " + meters + "m.");
    }
}

class Snake extends Animal {
    constructor(name: string) { super(name); }
    move(meters = 5) {
        alert("Slithering...");
        super.move(meters);
    }
}

class Horse extends Animal {
    constructor(name: string) { super(name); }
    move(meters = 45) {
        alert("Galloping...");
        super.move(meters);
    }
}

const sam = new Snake("My Python Snake");
const tom: Animal = new Horse("My fire horse");

sam.move();
tom.move(34);
```

### Accessors (ou métodos get/set)
Os Accessors visam proteger as propriedades de uma classe, pois você já deve saber que expor propriedades de uma classe não é algo legal 🙂

Os accessors do TypeScript são feitos pelas palavras get e set, e claro, deixe a sua propriedade como private
```typescript
class Pessoa {
    private _password: string;

    get password(): string {
        return this._password;
    }

    set password(p : string) {
        if (p != "123456") {
            this._password = p;
        }
        else {
            alert("Ei, senha não pode ser 123456");
        }
    }
}

const p = new Pessoa();
p.password = "123456";
```

### Métodos estáticos
É possível criar métodos estáticos definindo a palavra static antes do método. Existem dezenas de aplicações para métodos estáticos, sendo uma delas não precisar instanciar uma classe.

```typescript
class SystemAlert{

    static alert(message:string):void{
        alert(message);
    }

    static warm (message:string):void{
        alert("Atenção: " + message);
    }

    static error(message:string):void{
        alert("Erro: " + message);
    }

}

SystemAlert.alert("Oi");
SystemAlert.warm("Aviso!");
SystemAlert.error("Não foi possível conectar na base de dados");
```
### Interfaces
Uma interface define um contrato para a classe. A interface é criada da seguinte forma:

```typescript
interface Ponto{
 x: number;
 y: number;
 z: number;
}
```
Para implementar a interface, usamos implements
```typescript
class Ponto3d implements Ponto{
   public x = 1;
   public y = 2;
   public z = 3;
}
```

### Funções
Vamos exemplificar algumas particularidades de uma função em TypeScript. A função pode ser criada fora de uma classe ou dentro, sendo as observações que faremos a seguir podem ser aplicadas em ambas.

Tome nota apenas que, em uma classe, não precisamos usar a palavra function para definir uma função, mas fora da classe precisamos.

### Parâmetros com valores padrão
Pode-se definir um valor padrão para um parâmetro de uma função da seguinte forma:

```typescript
function buildName(firstName: string, lastName : string = "Smith") {
}
//ou
class Person{
  buildName(firstName: string, lastName : string = "Smith") {
  }
}
```
### Parâmetros opcionais
Use o caractere ? para definir um parâmetro opcional.

```typescript
class Person{
  buildName(firstName: string, lastName? : string) {
     if (lastName){
           // ...
     }
  }
}
```

### Parâmetros REST
Pode-se repassar um array de valores diretamente para um parâmetro. É válido lembrar que este modo só pode ser usado no último parâmetro da sua função.

```typescript
class Person{
 static alertName(firstName: string, ...restOfName: string[]) {
    alert(firstName + " " + restOfName.join(" "));
 }
}
Person.alertName("Fulano","de","Tal");
```
### Parâmetros no formato JSON
Umas das maiores facilidades do Javascript é repassar parâmetros no formato JSON. Com TypeScript é possível utilizar este mesmo comportamento, conforme o exemplo a seguir.

```typescript
class Ponto{

    private _x : number = 0;
    private _y : number = 0;
    private _z : number = 0;

    constructor( p: {x:number;y:number;z?:number;}){
        this._x = p.x;
        this._y = p.y;
        if (p.z)
            this._z = p.z;
    }

    is3d():boolean{
        return this._z!=0;
    }

}

const p1 = new Ponto({x:10,y:20});

alert(p1.is3d());
```
Observe que no construtor da classe Ponto criamos o parâmetro p e na definição do seu tipo repassamos um objeto anônimo com três parâmetros, sendo que o parâmetro z é opcional.

[Avançando nos estudos](./rxjs)