# Classes Abstratas em Java

## 1. Objetivos

Ao terminar este material, você deverá ser capaz de:

- Entender o conceito de abstração na programação orientada a objetos.
- Compreender o que é uma classe abstrata.
- Declarar classes abstratas utilizando `abstract`.
- Diferenciar classes abstratas de classes concretas.
- Criar e implementar métodos abstratos.
- Compreender a relação entre classes abstratas e herança.
- Utilizar construtores em classes abstratas.
- Entender como atributos, métodos concretos e métodos estáticos funcionam em classes abstratas.
- Diferenciar classes abstratas de interfaces.
- Identificar quando utilizar classes abstratas em um projeto.

---

# PARTE I — FUNDAMENTOS DA ABSTRAÇÃO

## 2. O que é abstração?

Abstração é um dos pilares da programação orientada a objetos. Seu objetivo é representar somente as características e os comportamentos relevantes de um objeto, escondendo detalhes que não são necessários para determinada utilização.

Imagine um sistema que representa veículos.

Um veículo possui características como:

- Modelo.
- Marca.
- Velocidade.

E comportamentos como:

- Acelerar.
- Frear.
- Ligar.

Entretanto, nem todos os veículos funcionam exatamente da mesma maneira.

Um carro pode acelerar de uma maneira, enquanto uma bicicleta possui outro mecanismo.

Podemos representar aquilo que é comum entre eles sem precisar definir todos os detalhes de funcionamento na classe geral.

É nesse contexto que entram as classes abstratas.

**Analogia:** pense em uma planta arquitetônica. Ela define características gerais de uma construção, mas não é uma casa pronta que alguém pode ocupar. Ela serve como base para construções específicas.

Na programação, uma classe abstrata pode definir uma estrutura comum e exigir que suas subclasses implementem determinados comportamentos.

## 3. O que é uma classe abstrata?

Uma classe abstrata é uma classe que não pode ser instanciada diretamente.

Ela é utilizada como base para outras classes, permitindo definir atributos, métodos concretos e métodos abstratos.

Para declarar uma classe abstrata, utilizamos a palavra-chave `abstract`.

Exemplo:

```java
public abstract class Animal {

    protected String nome;

    public void comer() {
        System.out.println(nome + " está comendo.");
    }
}
```

Observe:

```java
public abstract class Animal
```

A palavra `abstract` indica que a classe é abstrata.

Isso significa que o seguinte código não é permitido:

```java
Animal animal = new Animal(); // Erro de compilação
```

Por outro lado, podemos criar uma classe que herda de `Animal`:

```java
public class Cachorro extends Animal {

}
```

E instanciá-la:

```java
Cachorro cachorro = new Cachorro();
```

A classe `Cachorro` é concreta, portanto pode ser instanciada.

**Atenção:** uma classe abstrata não é uma classe incompleta no sentido de estar necessariamente mal implementada. Ela pode estar completamente implementada, mas foi projetada para servir como uma abstração, e não para ser instanciada diretamente.

## 4. Por que utilizar classes abstratas?

Imagine que estamos desenvolvendo um sistema de pagamento.

Existem diferentes formas de pagamento:

- Pix.
- Cartão de crédito.
- Boleto.

Todas possuem características em comum, mas o processamento de cada uma é diferente.

Podemos criar uma classe abstrata chamada `Pagamento`:

```java
public abstract class Pagamento {

    protected double valor;

    public Pagamento(double valor) {
        this.valor = valor;
    }

    public void mostrarValor() {
        System.out.println("Valor: R$ " + valor);
    }

    public abstract void processarPagamento();
}
```

Agora podemos criar subclasses:

```java
public class PagamentoPix extends Pagamento {

    public PagamentoPix(double valor) {
        super(valor);
    }

    @Override
    public void processarPagamento() {
        System.out.println("Pagamento realizado via Pix.");
    }
}
```

```java
public class PagamentoCartao extends Pagamento {

    public PagamentoCartao(double valor) {
        super(valor);
    }

    @Override
    public void processarPagamento() {
        System.out.println("Pagamento realizado via cartão.");
    }
}
```

Observe que:

- `Pagamento` define uma estrutura comum.
- `valor` é compartilhado pelas subclasses.
- `mostrarValor()` possui uma implementação comum.
- `processarPagamento()` exige uma implementação específica.

A classe abstrata permite reutilizar o que é comum e exigir que cada subclasse implemente aquilo que é particular.

---

# PARTE II — MÉTODOS ABSTRATOS

## 5. O que é um método abstrato?

Um método abstrato é um método declarado sem implementação.

Ele define que determinado comportamento deve existir nas subclasses concretas.

Exemplo:

```java
public abstract class Animal {

    public abstract void emitirSom();

}
```

Observe:

```java
public abstract void emitirSom();
```

O método possui:

- Modificador de acesso `public`.
- Palavra-chave `abstract`.
- Tipo de retorno `void`.
- Nome `emitirSom`.
- Parênteses.
- Ponto e vírgula.

Não existe corpo entre chaves.

Isso acontece porque a implementação será definida pelas subclasses.

Exemplo:

```java
public class Cachorro extends Animal {

    @Override
    public void emitirSom() {
        System.out.println("Au au!");
    }
}
```

```java
public class Gato extends Animal {

    @Override
    public void emitirSom() {
        System.out.println("Miau!");
    }
}
```

Cada classe implementa o método de uma maneira diferente.

## 6. Regras dos métodos abstratos

Existem algumas regras importantes:

**Regra 1 — Métodos abstratos não possuem corpo.**

Correto:

```java
public abstract void executar();
```

Incorreto:

```java
public abstract void executar() {
    System.out.println("Executando");
}
```

Um método abstrato não pode apresentar uma implementação tradicional.

**Regra 2 — Uma classe que possui método abstrato precisa ser abstrata.**

Incorreto:

```java
public class Animal {
    public abstract void emitirSom();
}
```

Correto:

```java
public abstract class Animal {
    public abstract void emitirSom();
}
```

**Regra 3 — Uma subclasse concreta precisa implementar os métodos abstratos herdados.**

Exemplo:

```java
public abstract class Animal {
    public abstract void emitirSom();
}
```

```java
public class Cachorro extends Animal {

    @Override
    public void emitirSom() {
        System.out.println("Au au!");
    }
}
```

**Regra 4 — Uma subclasse também pode ser abstrata.**

Se ela não implementar todos os métodos abstratos herdados, deverá ser declarada abstrata.

Exemplo:

```java
public abstract class Animal {
    public abstract void emitirSom();
}
```

```java
public abstract class Mamifero extends Animal {

}
```

`Mamifero` não implementou `emitirSom()`, mas isso é permitido porque também é abstrata.

Uma classe concreta que herdar de `Mamifero` deverá fornecer a implementação.

**Regra 5 — Métodos abstratos não podem ser `private`, `final` ou `static`.**

Isso acontece porque:

- `private`: não permite que subclasses sobrescrevam o método.
- `final`: impede a sobrescrita.
- `static`: pertence à classe e não participa do despacho dinâmico de métodos de instância.

Exemplos inválidos:

```java
abstract private void executar();
```

```java
abstract final void executar();
```

```java
abstract static void executar();
```

---

# PARTE III — MÉTODOS CONCRETOS E ATRIBUTOS

## 7. Uma classe abstrata pode possuir métodos concretos?

Sim.

Uma classe abstrata pode possuir métodos com implementação normal.

Exemplo:

```java
public abstract class Funcionario {

    protected String nome;

    public void apresentar() {
        System.out.println("Funcionário: " + nome);
    }

    public abstract double calcularSalario();
}
```

Nesse exemplo:

- `apresentar()` é concreto.
- `calcularSalario()` é abstrato.

A classe oferece uma implementação compartilhada para apresentar o funcionário, mas exige que cada subclasse defina como calcular o salário.

Subclasse:

```java
public class Gerente extends Funcionario {

    private double bonus;

    @Override
    public double calcularSalario() {
        return 5000 + bonus;
    }
}
```

O método `apresentar()` é herdado normalmente.

Não precisamos implementá-lo novamente.

## 8. Uma classe abstrata pode possuir atributos?

Sim.

Uma classe abstrata pode possuir atributos como qualquer outra classe.

Exemplo:

```java
public abstract class Pessoa {

    protected String nome;
    protected int idade;

}
```

As subclasses podem utilizar esses atributos respeitando seus modificadores de acesso.

Exemplo:

```java
public class Aluno extends Pessoa {

    public void mostrarDados() {
        System.out.println(nome);
        System.out.println(idade);
    }
}
```

Isso permite compartilhar o estado comum entre diferentes subclasses.

## 9. Uma classe abstrata pode possuir métodos estáticos?

Sim.

Uma classe abstrata pode possuir métodos estáticos, desde que eles não sejam declarados como abstratos.

Exemplo:

```java
public abstract class Matematica {

    public static double somar(double a, double b) {
        return a + b;
    }

}
```

Podemos utilizar:

```java
double resultado = Matematica.somar(5, 3);
```

Não precisamos criar um objeto.

**Atenção:** métodos estáticos não são sobrescritos polimorficamente. Eles podem ser ocultados por métodos estáticos de subclasses, mas a resolução ocorre conforme o tipo utilizado para acessar o método.

---

# PARTE IV — CONSTRUTORES EM CLASSES ABSTRATAS

## 10. Classes abstratas podem possuir construtores?

Sim.

Esse é um dos pontos que mais geram dúvidas.

Uma classe abstrata não pode ser instanciada diretamente, mas pode possuir construtores.

Por quê?

Porque quando uma subclasse é instanciada, a parte herdada da superclasse também precisa ser inicializada.

Exemplo:

```java
public abstract class Animal {

    protected String nome;

    public Animal(String nome) {
        this.nome = nome;
        System.out.println("Construtor de Animal");
    }
}
```

Agora a subclasse:

```java
public class Cachorro extends Animal {

    public Cachorro(String nome) {
        super(nome);
        System.out.println("Construtor de Cachorro");
    }
}
```

Executando:

```java
Cachorro cachorro = new Cachorro("Rex");
```

Saída:

```text
Construtor de Animal
Construtor de Cachorro
```

O construtor de `Animal` é executado antes do construtor de `Cachorro`.

Isso acontece porque a superclasse precisa inicializar sua parte do objeto antes de a subclasse concluir sua própria inicialização.

## 11. Por que não podemos instanciar uma classe abstrata, mas podemos executar seu construtor?

Porque são situações diferentes.

Não podemos criar diretamente um objeto cuja classe seja abstrata:

```java
Animal animal = new Animal(); // Erro
```

Mas podemos criar um objeto de uma subclasse:

```java
Animal animal = new Cachorro("Rex");
```

Nesse caso, o objeto real é um `Cachorro`.

Durante sua construção, o construtor de `Animal` é executado para inicializar a parte do objeto definida pela superclasse.

**Analogia:** uma classe abstrata funciona como a estrutura-base de uma construção. Não podemos ocupar diretamente a planta arquitetônica, mas ela participa da construção da casa concreta.

---

# PARTE V — POLIMORFISMO COM CLASSES ABSTRATAS

## 12. Classes abstratas e polimorfismo

Uma das principais utilidades das classes abstratas é permitir o uso de polimorfismo.

Considere:

```java
public abstract class Animal {

    public abstract void emitirSom();

}
```

```java
public class Cachorro extends Animal {

    @Override
    public void emitirSom() {
        System.out.println("Au au!");
    }
}
```

```java
public class Gato extends Animal {

    @Override
    public void emitirSom() {
        System.out.println("Miau!");
    }
}
```

Agora podemos escrever:

```java
public class Main {

    public static void main(String[] args) {

        Animal animal1 = new Cachorro();
        Animal animal2 = new Gato();

        animal1.emitirSom();
        animal2.emitirSom();

    }
}
```

Saída:

```text
Au au!
Miau!
```

Observe que as referências são do tipo `Animal`, mas os objetos reais são diferentes.

O método executado depende do tipo real do objeto.

Isso é polimorfismo.

## 13. Podemos criar arrays de classes abstratas?

Sim.

Embora não possamos instanciar diretamente uma classe abstrata, podemos criar arrays e referências desse tipo.

Exemplo:

```java
Animal[] animais = new Animal[3];

animais[0] = new Cachorro();
animais[1] = new Gato();
animais[2] = new Cachorro();
```

Depois:

```java
for (Animal animal : animais) {
    animal.emitirSom();
}
```

O resultado será:

```text
Au au!
Miau!
Au au!
```

Isso permite trabalhar com diferentes tipos de objetos por meio de uma estrutura comum.

---

# PARTE VI — CLASSE ABSTRATA VERSUS INTERFACE

## 14. Qual é a diferença entre classe abstrata e interface?

Ambas permitem definir contratos e estabelecer comportamentos que outras classes devem implementar.

Entretanto, possuem diferenças importantes.

| Característica | Classe abstrata | Interface |
|---|---|---|
| Declaração | `abstract class` | `interface` |
| Construtores | Sim | Não |
| Atributos de instância | Sim | Não |
| Métodos abstratos | Sim | Sim |
| Métodos concretos | Sim | Sim, por exemplo `default` e `static` |
| Métodos de instância com estado | Sim | Não |
| Herança/implementação | Uma superclasse direta | Várias interfaces |
| Finalidade comum | Compartilhar estrutura e implementação | Definir capacidades e contratos |

### 14.1. Exemplo de classe abstrata

```java
public abstract class Animal {

    protected String nome;

    public Animal(String nome) {
        this.nome = nome;
    }

    public abstract void emitirSom();

    public void mostrarNome() {
        System.out.println(nome);
    }
}
```

A classe abstrata mantém um estado compartilhado por meio do atributo `nome`.

Também possui um construtor e uma implementação concreta.

### 14.2. Exemplo de interface

```java
public interface Nadador {

    void nadar();

}
```

Uma classe pode implementar essa interface:

```java
public class Peixe implements Nadador {

    @Override
    public void nadar() {
        System.out.println("Nadando");
    }
}
```

A interface estabelece uma capacidade: nadar.

### 14.3. Quando utilizar cada uma?

Utilize uma classe abstrata quando:

- Existe uma relação de herança entre as classes.
- As subclasses compartilham atributos.
- As subclasses precisam compartilhar parte da implementação.
- Existe um comportamento geral que deve ser especializado.

Utilize uma interface quando:

- Queremos definir um contrato.
- Classes diferentes precisam compartilhar uma capacidade.
- Não existe necessariamente uma relação de herança entre elas.
- Uma classe precisa implementar vários contratos.

**Exemplo:**

Um `Cachorro` e um `Gato` podem herdar de `Animal`.

Já `Cachorro`, `Pato` e `Peixe` podem implementar uma interface `Movimentavel`, mesmo que tenham formas diferentes de se movimentar.

---

# PARTE VII — BOAS PRÁTICAS E CASOS ESPECIAIS

## 15. Uma classe abstrata pode não possuir métodos abstratos?

Sim.

Uma classe pode ser declarada abstrata mesmo sem possuir métodos abstratos.

Exemplo:

```java
public abstract class Documento {

    protected String titulo;

    public void mostrarTitulo() {
        System.out.println(titulo);
    }

}
```

Essa classe não possui métodos abstratos, mas continua não podendo ser instanciada diretamente.

Isso pode ser útil quando queremos impedir a criação de objetos de uma classe geral, mesmo que ela possua implementação completa.

## 16. Uma classe abstrata pode estender outra classe abstrata?

Sim.

Exemplo:

```java
public abstract class Animal {

    public abstract void emitirSom();

}
```

```java
public abstract class Mamifero extends Animal {

    public abstract void amamentar();

}
```

A classe `Mamifero` herda o método abstrato `emitirSom()` e declara outro método abstrato, `amamentar()`.

Uma classe concreta que herdar de `Mamifero` deverá implementar os dois métodos.

```java
public class Cachorro extends Mamifero {

    @Override
    public void emitirSom() {
        System.out.println("Au au!");
    }

    @Override
    public void amamentar() {
        System.out.println("Amamentando");
    }
}
```

## 17. Uma classe abstrata pode ser final?

Não.

As palavras-chave `abstract` e `final` são incompatíveis na declaração de uma classe.

Por quê?

- `abstract` indica que a classe deve servir como base para outras classes.
- `final` impede que a classe seja estendida.

Exemplo inválido:

```java
public abstract final class Animal {
}
```

Não faria sentido exigir que uma classe seja herdada e, ao mesmo tempo, impedir qualquer herança dela.

## 18. Métodos abstratos podem ser sobrescritos?

Sim.

Na verdade, a implementação de um método abstrato em uma subclasse é realizada por meio de sobrescrita.

Exemplo:

```java
abstract class Forma {

    public abstract double calcularArea();

}
```

```java
class Circulo extends Forma {

    @Override
    public double calcularArea() {
        return Math.PI * 5 * 5;
    }

}
```

A subclasse fornece a implementação exigida pela superclasse.

## 19. Uma subclasse abstrata pode deixar métodos sem implementação?

Sim.

Uma subclasse abstrata não precisa implementar todos os métodos abstratos herdados.

Exemplo:

```java
abstract class Forma {

    public abstract double calcularArea();

}
```

```java
abstract class FormaBidimensional extends Forma {

}
```

A classe `FormaBidimensional` continua abstrata, portanto pode deixar o método sem implementação.

Uma classe concreta que herdar dela precisará implementar o método.

## 20. Erros comuns ao utilizar classes abstratas

**Erro 1 — Tentar instanciar uma classe abstrata.**

```java
abstract class Animal {}

Animal animal = new Animal(); // Erro
```

**Erro 2 — Declarar método abstrato em classe concreta.**

```java
class Animal {
    abstract void emitirSom(); // Erro
}
```

A classe também precisa ser abstrata.

**Erro 3 — Implementar método abstrato com visibilidade menor.**

```java
abstract class Animal {
    public abstract void emitirSom();
}

class Cachorro extends Animal {
    @Override
    protected void emitirSom() {} // Erro
}
```

A implementação não pode reduzir a visibilidade de `public` para `protected`.

**Erro 4 — Declarar método abstrato como final.**

```java
abstract class Animal {
    public abstract final void emitirSom(); // Erro
}
```

Um método `final` não pode ser sobrescrito.

**Erro 5 — Esquecer de implementar métodos abstratos em uma classe concreta.**

```java
abstract class Animal {
    public abstract void emitirSom();
}

class Cachorro extends Animal {
    // Erro: falta implementar emitirSom()
}
```

A solução é implementar o método ou declarar `Cachorro` como abstrata.

---

# PARTE VIII — QUESTÕES TEÓRICAS

Responda antes de consultar o gabarito.

## Bloco A — Conceitos fundamentais

**1.** O que é abstração na programação orientada a objetos?

**2.** O que é uma classe abstrata?

**3.** Qual é a finalidade da palavra-chave `abstract`?

**4.** Qual é a diferença entre uma classe abstrata e uma classe concreta?

**5.** Uma classe abstrata pode estar completamente implementada? Explique.

**6.** Qual é a principal finalidade de utilizar classes abstratas em um sistema?

**7.** Uma classe abstrata pode ser utilizada como tipo de referência?

**8.** É possível criar um array cujo tipo seja uma classe abstrata?

## Bloco B — Métodos abstratos

**9.** O que é um método abstrato?

**10.** Qual é a diferença entre um método abstrato e um método concreto?

**11.** Uma classe que possui um método abstrato precisa ser abstrata?

**12.** Uma classe abstrata é obrigada a possuir métodos abstratos?

**13.** Uma subclasse concreta precisa implementar todos os métodos abstratos herdados?

**14.** Uma subclasse abstrata pode deixar métodos abstratos sem implementação?

**15.** Métodos abstratos podem possuir corpo?

**16.** Por que um método abstrato não pode ser `private`?

**17.** Por que um método abstrato não pode ser `final`?

**18.** Métodos abstratos podem ser declarados como `static`?

## Bloco C — Atributos, construtores e implementação

**19.** Uma classe abstrata pode possuir atributos?

**20.** Uma classe abstrata pode possuir métodos concretos?

**21.** Uma classe abstrata pode possuir métodos estáticos?

**22.** Uma classe abstrata pode possuir construtores?

**23.** Se não podemos instanciar uma classe abstrata, por que seus construtores são executados?

**24.** Qual é a ordem de execução dos construtores quando uma subclasse concreta é instanciada?

**25.** Uma classe abstrata pode estender outra classe abstrata?

**26.** Uma classe abstrata pode ser declarada como `final`?

## Bloco D — Polimorfismo e herança

**27.** Como as classes abstratas podem contribuir para o polimorfismo?

**28.** Considere:

```java
abstract class Animal {
    public abstract void emitirSom();
}

class Cachorro extends Animal {
    @Override
    public void emitirSom() {
        System.out.println("Au au!");
    }
}
```

É possível fazer:

```java
Animal animal = new Cachorro();
```

Explique.

**29.** O que determina qual implementação de um método abstrato será executada quando utilizamos polimorfismo?

**30.** Uma classe abstrata pode herdar atributos e métodos de outra classe?

## Bloco E — Classe abstrata versus interface

**31.** Qual é a principal diferença entre classe abstrata e interface?

**32.** Uma classe abstrata pode possuir atributos de instância? E uma interface?

**33.** Uma classe abstrata pode possuir construtores? E uma interface?

**34.** Uma classe pode estender duas classes abstratas diretamente?

**35.** Uma classe pode implementar várias interfaces?

**36.** Quando devemos preferir uma classe abstrata a uma interface?

**37.** Quando devemos preferir uma interface a uma classe abstrata?

## Bloco F — Análise de código

**38.** O código abaixo compila? Justifique.

```java
abstract class Forma {
    public abstract double calcularArea();
}

class Circulo extends Forma {
}
```

**39.** O código abaixo compila? Justifique.

```java
abstract class Documento {
    public void imprimir() {
        System.out.println("Imprimindo");
    }
}

class Relatorio extends Documento {
}
```

**40.** O código abaixo compila? Justifique.

```java
abstract final class Animal {
}
```

---

# PARTE IX — EXERCÍCIOS PRÁTICOS

Implemente os exercícios em arquivos Java. Tente resolver antes de consultar o gabarito.

## Exercício 1 — Formas geométricas

Crie uma classe abstrata `Forma` com:

- Método abstrato `calcularArea()`.
- Método concreto `mostrarTipo()`.

Crie duas subclasses:

**Circulo**
- Atributo `raio`.
- Implementação de `calcularArea()` utilizando:

\[
A = \pi \times r^2
\]

**Retangulo**
- Atributos `largura` e `altura`.
- Implementação de `calcularArea()` utilizando:

\[
A = largura \times altura
\]

Crie objetos das duas subclasses e imprima suas áreas.

## Exercício 2 — Funcionários

Crie uma classe abstrata `Funcionario` com:

- Atributo `nome`.
- Construtor.
- Método concreto `mostrarNome()`.
- Método abstrato `calcularSalario()`.

Crie duas subclasses:

**Gerente**
- Atributo `bonus`.
- Salário fixo de R$ 5.000,00 mais o bônus.

**Desenvolvedor**
- Atributo `horasTrabalhadas`.
- Recebe R$ 50,00 por hora trabalhada.

Crie objetos e mostre seus salários.

## Exercício 3 — Sistema de animais

Crie uma classe abstrata `Animal` com:

- Atributo `nome`.
- Construtor.
- Método concreto `dormir()`.
- Método abstrato `emitirSom()`.

Crie as subclasses:

- `Cachorro`.
- `Gato`.
- `Vaca`.

Cada animal deve implementar `emitirSom()` de maneira diferente.

Crie um array de `Animal` e armazene os três objetos.

Utilize um laço para executar `dormir()` e `emitirSom()` em todos.

## Exercício 4 — Construtores em classes abstratas

Crie uma classe abstrata `Veiculo` com:

- Atributo `modelo`.
- Construtor que recebe o modelo.
- Método concreto `mostrarModelo()`.
- Método abstrato `acelerar()`.

Crie duas subclasses:

- `Carro`.
- `Moto`.

Cada subclasse deve:

1. Utilizar `super(modelo)`.
2. Implementar `acelerar()` com uma mensagem diferente.

Teste a execução dos construtores e métodos.

## Exercício 5 — Hierarquia de classes abstratas

Crie a seguinte hierarquia:

- `Animal`: classe abstrata com `emitirSom()`.
- `Mamifero`: classe abstrata que estende `Animal` e declara `amamentar()`.
- `Cachorro`: classe concreta que estende `Mamifero`.

Implemente os métodos necessários em `Cachorro`.

Responda: por que `Mamifero` pode deixar os métodos abstratos sem implementação?

## Exercício 6 — Classe abstrata sem métodos abstratos

Crie uma classe abstrata `Documento` com:

- Atributo `titulo`.
- Construtor.
- Método concreto `mostrarTitulo()`.

Crie duas subclasses:

- `Contrato`.
- `Relatorio`.

Instancie as subclasses e utilize o método herdado.

Responda: por que `Documento` pode ser abstrata mesmo sem possuir métodos abstratos?

---

# DESAFIO FINAL — SISTEMA DE PAGAMENTOS

Crie um sistema de pagamentos utilizando classes abstratas.

A classe abstrata `Pagamento` deve possuir:

- Atributo `valor`.
- Construtor.
- Método concreto `mostrarValor()`.
- Método abstrato `processarPagamento()`.

Crie três subclasses:

**PagamentoPix**
- Implementa `processarPagamento()` exibindo uma mensagem de pagamento via Pix.

**PagamentoCartao**
- Implementa `processarPagamento()` exibindo uma mensagem de pagamento via cartão.

**PagamentoBoleto**
- Implementa `processarPagamento()` exibindo uma mensagem de pagamento via boleto.

Na classe `Main`:

1. Crie um objeto de cada tipo de pagamento.
2. Armazene os objetos em referências do tipo `Pagamento`.
3. Utilize um array de `Pagamento`.
4. Percorra o array utilizando `for-each`.
5. Execute `mostrarValor()` e `processarPagamento()` para cada objeto.

**Objetivo:** utilizar classes abstratas, construtores, `super`, sobrescrita e polimorfismo em um único programa.