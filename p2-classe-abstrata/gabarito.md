# Gabarito — Classes Abstratas em Java

Este documento contém as respostas das 40 questões teóricas e as soluções dos seis exercícios práticos e do desafio final.

# PARTE I — QUESTÕES TEÓRICAS

## Bloco A — Conceitos fundamentais

**1. O que é abstração?**

É o princípio da POO que permite representar as características e os comportamentos relevantes de um objeto, escondendo detalhes desnecessários para determinada utilização.

**2. O que é uma classe abstrata?**

É uma classe que não pode ser instanciada diretamente e que serve como base para outras classes.

**3. Qual é a finalidade de `abstract`?**

Indicar que uma classe ou método é abstrato.

Quando aplicado a uma classe, impede sua instanciação direta. Quando aplicado a um método, declara um comportamento sem fornecer sua implementação.

**4. Diferença entre classe abstrata e concreta?**

Uma classe abstrata não pode ser instanciada diretamente. Uma classe concreta pode ser instanciada, desde que não existam outras restrições.

**5. Uma classe abstrata pode estar completamente implementada?**

Sim. Uma classe abstrata pode possuir atributos, construtores e métodos concretos. Ela não precisa obrigatoriamente possuir métodos abstratos.

**6. Finalidade das classes abstratas?**

Compartilhar estrutura e implementação entre classes relacionadas, além de definir comportamentos que as subclasses concretas precisam implementar.

**7. Uma classe abstrata pode ser tipo de referência?**

Sim.

```java
Animal animal = new Cachorro();
```

A referência é do tipo abstrato `Animal`, enquanto o objeto real é `Cachorro`.

**8. É possível criar arrays de classes abstratas?**

Sim.

```java
Animal[] animais = new Animal[3];
```

O array pode armazenar objetos de subclasses concretas de `Animal`.

## Bloco B — Métodos abstratos

**9. O que é um método abstrato?**

É um método declarado sem implementação, que define um comportamento a ser implementado pelas subclasses concretas.

**10. Diferença entre método abstrato e concreto?**

O método abstrato não possui corpo. O método concreto possui uma implementação.

**11. Uma classe que possui método abstrato precisa ser abstrata?**

Sim. Uma classe que declara diretamente um método abstrato precisa ser declarada como abstrata.

**12. Uma classe abstrata precisa possuir métodos abstratos?**

Não. Uma classe pode ser abstrata mesmo sem possuir métodos abstratos.

**13. Uma subclasse concreta precisa implementar todos os métodos abstratos herdados?**

Sim, caso não tenha herdado implementações concretas correspondentes. Caso contrário, precisará ser declarada abstrata.

**14. Uma subclasse abstrata pode deixar métodos sem implementação?**

Sim. Como continua abstrata, não é obrigada a implementar todos os métodos abstratos herdados.

**15. Métodos abstratos podem possuir corpo?**

Não. Eles são declarados sem implementação e terminam com ponto e vírgula.

**16. Por que um método abstrato não pode ser `private`?**

Porque um método privado não é acessível para sobrescrita pelas subclasses. Um método abstrato precisa permitir que uma subclasse forneça sua implementação.

**17. Por que um método abstrato não pode ser `final`?**

Porque `final` impede a sobrescrita, enquanto um método abstrato exige que uma implementação seja fornecida por uma subclasse concreta.

**18. Métodos abstratos podem ser `static`?**

Não. Métodos abstratos são métodos de instância, enquanto métodos estáticos pertencem à classe e não participam do mecanismo de sobrescrita dinâmica.

## Bloco C — Atributos, construtores e implementação

**19. Uma classe abstrata pode possuir atributos?**

Sim. Pode possuir atributos de qualquer tipo, respeitando as regras normais da linguagem.

**20. Uma classe abstrata pode possuir métodos concretos?**

Sim. Pode possuir métodos com implementação, que serão herdados pelas subclasses.

**21. Uma classe abstrata pode possuir métodos estáticos?**

Sim. Pode declarar métodos estáticos concretos, mas não métodos estáticos abstratos.

**22. Uma classe abstrata pode possuir construtores?**

Sim. Os construtores inicializam a parte herdada do objeto quando uma subclasse é instanciada.

**23. Por que os construtores de classes abstratas são executados?**

Porque a construção de um objeto de uma subclasse também exige inicializar a parte do objeto definida pela superclasse.

**24. Qual é a ordem de execução dos construtores?**

O construtor da superclasse é executado antes do construtor da subclasse. Em uma hierarquia, a execução começa na classe mais alta e segue até a classe concreta.

**25. Uma classe abstrata pode estender outra classe abstrata?**

Sim. Uma classe abstrata pode herdar de outra classe abstrata e deixar métodos abstratos sem implementação.

**26. Uma classe abstrata pode ser `final`?**

Não. `abstract` exige que a classe possa ser estendida, enquanto `final` impede sua extensão.

## Bloco D — Polimorfismo e herança

**27. Como classes abstratas contribuem para o polimorfismo?**

Elas permitem que diferentes subclasses sejam tratadas por referências de um tipo comum, enquanto cada objeto executa sua própria implementação dos métodos sobrescritos.

**28. É possível fazer `Animal animal = new Cachorro()`?**

Sim. A referência é do tipo `Animal`, mas o objeto criado é `Cachorro`. Isso é permitido porque `Cachorro` herda de `Animal`.

**29. O que determina a implementação executada?**

O tipo real do objeto em tempo de execução determina qual implementação sobrescrita de um método de instância será executada.

**30. Uma classe abstrata pode herdar atributos e métodos?**

Sim. Uma classe abstrata pode estender outra classe e herdar seus membros, respeitando as regras de acesso.

## Bloco E — Classe abstrata versus interface

**31. Diferença entre classe abstrata e interface?**

A classe abstrata permite compartilhar estado, construtores e implementação entre subclasses. A interface define contratos e capacidades que diferentes classes podem implementar.

**32. Classe abstrata pode possuir atributos de instância? E interface?**

Uma classe abstrata pode possuir atributos de instância. Uma interface não possui atributos de instância: seus campos são implicitamente `public static final`.

**33. Classe abstrata pode possuir construtores? E interface?**

Classe abstrata pode possuir construtores. Interface não possui construtores.

**34. Uma classe pode estender duas classes abstratas diretamente?**

Não. Java permite apenas uma superclasse direta, seja ela concreta ou abstrata.

**35. Uma classe pode implementar várias interfaces?**

Sim. Java permite implementar várias interfaces.

**36. Quando preferir classe abstrata?**

Quando as classes possuem uma relação de herança e precisam compartilhar atributos, construtores e implementações comuns.

**37. Quando preferir interface?**

Quando queremos definir um contrato ou capacidade que pode ser compartilhada por classes diferentes, sem exigir uma relação de herança entre elas.

## Bloco F — Análise de código

**38. O código compila?**

```java
abstract class Forma {
    public abstract double calcularArea();
}

class Circulo extends Forma {
}
```

Não compila.

`Circulo` é uma classe concreta e não implementou o método abstrato `calcularArea()`.

Duas soluções seriam possíveis:

Implementar o método:

```java
class Circulo extends Forma {
    @Override
    public double calcularArea() {
        return 0;
    }
}
```

Ou declarar `Circulo` como abstrata:

```java
abstract class Circulo extends Forma {
}
```

**39. O código compila?**

```java
abstract class Documento {
    public void imprimir() {
        System.out.println("Imprimindo");
    }
}

class Relatorio extends Documento {
}
```

Sim.

`Documento` é abstrata, mas não possui métodos abstratos. `Relatorio` herda o método concreto `imprimir()` e pode ser instanciada normalmente.

**40. O código compila?**

```java
abstract final class Animal {
}
```

Não.

As palavras-chave `abstract` e `final` são incompatíveis em uma declaração de classe.

`abstract` permite que a classe seja estendida, enquanto `final` proíbe que ela seja estendida.

---

# PARTE II — EXERCÍCIOS PRÁTICOS

## Exercício 1 — Formas geométricas

**Objetivo:** utilizar classe abstrata, método abstrato e sobrescrita.

### Forma.java

```java
public abstract class Forma {

    public abstract double calcularArea();

    public void mostrarTipo() {
        System.out.println("Forma geométrica");
    }
}
```

### Circulo.java

```java
public class Circulo extends Forma {

    private double raio;

    public Circulo(double raio) {
        this.raio = raio;
    }

    @Override
    public double calcularArea() {
        return Math.PI * raio * raio;
    }

    @Override
    public void mostrarTipo() {
        System.out.println("Círculo");
    }
}
```

### Retangulo.java

```java
public class Retangulo extends Forma {

    private double largura;
    private double altura;

    public Retangulo(double largura, double altura) {
        this.largura = largura;
        this.altura = altura;
    }

    @Override
    public double calcularArea() {
        return largura * altura;
    }

    @Override
    public void mostrarTipo() {
        System.out.println("Retângulo");
    }
}
```

### Main.java

```java
public class Main {

    public static void main(String[] args) {

        Forma circulo = new Circulo(5);
        Forma retangulo = new Retangulo(4, 6);

        circulo.mostrarTipo();
        System.out.println("Área: " + circulo.calcularArea());

        retangulo.mostrarTipo();
        System.out.println("Área: " + retangulo.calcularArea());

    }
}
```

Saída aproximada:

```text
Círculo
Área: 78.53981633974483
Retângulo
Área: 24.0
```

**Explicação:**

`Forma` define um contrato: toda forma concreta deve implementar `calcularArea()`.

`Circulo` e `Retangulo` fornecem implementações diferentes.

As referências são do tipo `Forma`, demonstrando polimorfismo.

## Exercício 2 — Funcionários

**Objetivo:** compartilhar atributos e métodos por meio de uma classe abstrata.

### Funcionario.java

```java
public abstract class Funcionario {

    protected String nome;

    public Funcionario(String nome) {
        this.nome = nome;
    }

    public void mostrarNome() {
        System.out.println("Funcionário: " + nome);
    }

    public abstract double calcularSalario();
}
```

### Gerente.java

```java
public class Gerente extends Funcionario {

    private double bonus;

    public Gerente(String nome, double bonus) {
        super(nome);
        this.bonus = bonus;
    }

    @Override
    public double calcularSalario() {
        return 5000.0 + bonus;
    }
}
```

### Desenvolvedor.java

```java
public class Desenvolvedor extends Funcionario {

    private int horasTrabalhadas;

    public Desenvolvedor(String nome, int horasTrabalhadas) {
        super(nome);
        this.horasTrabalhadas = horasTrabalhadas;
    }

    @Override
    public double calcularSalario() {
        return horasTrabalhadas * 50.0;
    }
}
```

### Main.java

```java
public class Main {

    public static void main(String[] args) {

        Funcionario gerente = new Gerente("Ana", 1500);
        Funcionario desenvolvedor =
            new Desenvolvedor("Carlos", 160);

        gerente.mostrarNome();
        System.out.println(
            "Salário: R$ " + gerente.calcularSalario()
        );

        desenvolvedor.mostrarNome();
        System.out.println(
            "Salário: R$ " + desenvolvedor.calcularSalario()
        );

    }
}
```

Saída:

```text
Funcionário: Ana
Salário: R$ 6500.0
Funcionário: Carlos
Salário: R$ 8000.0
```

**Explicação:**

A classe `Funcionario` centraliza o atributo `nome` e o método `mostrarNome()`.

Cada subclasse implementa `calcularSalario()` conforme sua regra.

O uso de `Funcionario` como tipo das referências permite trabalhar com os dois tipos de funcionários de maneira uniforme.

## Exercício 3 — Sistema de animais

**Objetivo:** utilizar classe abstrata, construtor, array e polimorfismo.

### Animal.java

```java
public abstract class Animal {

    protected String nome;

    public Animal(String nome) {
        this.nome = nome;
    }

    public void dormir() {
        System.out.println(nome + " está dormindo.");
    }

    public abstract void emitirSom();
}
```

### Cachorro.java

```java
public class Cachorro extends Animal {

    public Cachorro(String nome) {
        super(nome);
    }

    @Override
    public void emitirSom() {
        System.out.println(nome + ": Au au!");
    }
}
```

### Gato.java

```java
public class Gato extends Animal {

    public Gato(String nome) {
        super(nome);
    }

    @Override
    public void emitirSom() {
        System.out.println(nome + ": Miau!");
    }
}
```

### Vaca.java

```java
public class Vaca extends Animal {

    public Vaca(String nome) {
        super(nome);
    }

    @Override
    public void emitirSom() {
        System.out.println(nome + ": Muuu!");
    }
}
```

### Main.java

```java
public class Main {

    public static void main(String[] args) {

        Animal[] animais = {
            new Cachorro("Rex"),
            new Gato("Mimi"),
            new Vaca("Mimosa")
        };

        for (Animal animal : animais) {
            animal.dormir();
            animal.emitirSom();
        }

    }
}
```

Saída:

```text
Rex está dormindo.
Rex: Au au!
Mimi está dormindo.
Mimi: Miau!
Mimosa está dormindo.
Mimosa: Muuu!
```

**Explicação:**

O array é do tipo `Animal`, mas armazena objetos de diferentes subclasses.

O método `dormir()` é herdado e compartilhado.

O método `emitirSom()` é implementado individualmente em cada subclasse.

## Exercício 4 — Construtores em classes abstratas

**Objetivo:** compreender a execução dos construtores e a utilização de `super`.

### Veiculo.java

```java
public abstract class Veiculo {

    protected String modelo;

    public Veiculo(String modelo) {
        this.modelo = modelo;
        System.out.println("Construtor de Veiculo");
    }

    public void mostrarModelo() {
        System.out.println("Modelo: " + modelo);
    }

    public abstract void acelerar();
}
```

### Carro.java

```java
public class Carro extends Veiculo {

    public Carro(String modelo) {
        super(modelo);
        System.out.println("Construtor de Carro");
    }

    @Override
    public void acelerar() {
        System.out.println("O carro está acelerando.");
    }
}
```

### Moto.java

```java
public class Moto extends Veiculo {

    public Moto(String modelo) {
        super(modelo);
        System.out.println("Construtor de Moto");
    }

    @Override
    public void acelerar() {
        System.out.println("A moto está acelerando.");
    }
}
```

### Main.java

```java
public class Main {

    public static void main(String[] args) {

        Veiculo carro = new Carro("Sedan");
        Veiculo moto = new Moto("Esportiva");

        carro.mostrarModelo();
        carro.acelerar();

        moto.mostrarModelo();
        moto.acelerar();

    }
}
```

Saída:

```text
Construtor de Veiculo
Construtor de Carro
Construtor de Veiculo
Construtor de Moto
Modelo: Sedan
O carro está acelerando.
Modelo: Esportiva
A moto está acelerando.
```

**Explicação:**

Mesmo sendo abstrata, `Veiculo` possui um construtor.

Quando criamos um `Carro` ou uma `Moto`, o construtor da superclasse é executado primeiro.

Isso permite inicializar os atributos compartilhados.

## Exercício 5 — Hierarquia de classes abstratas

**Objetivo:** compreender herança entre classes abstratas.

### Animal.java

```java
public abstract class Animal {

    public abstract void emitirSom();

}
```

### Mamifero.java

```java
public abstract class Mamifero extends Animal {

    public abstract void amamentar();

}
```

### Cachorro.java

```java
public class Cachorro extends Mamifero {

    @Override
    public void emitirSom() {
        System.out.println("Au au!");
    }

    @Override
    public void amamentar() {
        System.out.println("O cachorro está amamentando.");
    }
}
```

### Main.java

```java
public class Main {

    public static void main(String[] args) {

        Cachorro cachorro = new Cachorro();

        cachorro.emitirSom();
        cachorro.amamentar();

    }
}
```

**Resposta:** `Mamifero` pode deixar os métodos abstratos sem implementação porque também é uma classe abstrata. Ela não pode ser instanciada diretamente e transfere a obrigação de implementação para uma futura classe concreta.

## Exercício 6 — Classe abstrata sem métodos abstratos

**Objetivo:** compreender que uma classe abstrata não precisa possuir métodos abstratos.

### Documento.java

```java
public abstract class Documento {

    protected String titulo;

    public Documento(String titulo) {
        this.titulo = titulo;
    }

    public void mostrarTitulo() {
        System.out.println("Título: " + titulo);
    }
}
```

### Contrato.java

```java
public class Contrato extends Documento {

    public Contrato(String titulo) {
        super(titulo);
    }
}
```

### Relatorio.java

```java
public class Relatorio extends Documento {

    public Relatorio(String titulo) {
        super(titulo);
    }
}
```

### Main.java

```java
public class Main {

    public static void main(String[] args) {

        Documento contrato =
            new Contrato("Contrato de prestação de serviços");

        Documento relatorio =
            new Relatorio("Relatório financeiro");

        contrato.mostrarTitulo();
        relatorio.mostrarTitulo();

    }
}
```

Saída:

```text
Título: Contrato de prestação de serviços
Título: Relatório financeiro
```

**Resposta:** `Documento` pode ser abstrata mesmo sem métodos abstratos porque a palavra-chave `abstract` também pode ser utilizada para impedir que a classe geral seja instanciada diretamente.

Nesse caso, a classe foi projetada para servir como base para documentos específicos.

---

# PARTE III — DESAFIO FINAL

## Sistema de pagamentos

**Objetivo:** reunir classes abstratas, construtores, `super`, sobrescrita, arrays e polimorfismo.

### Pagamento.java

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

### PagamentoPix.java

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

### PagamentoCartao.java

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

### PagamentoBoleto.java

```java
public class PagamentoBoleto extends Pagamento {

    public PagamentoBoleto(double valor) {
        super(valor);
    }

    @Override
    public void processarPagamento() {
        System.out.println("Pagamento realizado via boleto.");
    }
}
```

### Main.java

```java
public class Main {

    public static void main(String[] args) {

        Pagamento[] pagamentos = {
            new PagamentoPix(100),
            new PagamentoCartao(250),
            new PagamentoBoleto(500)
        };

        for (Pagamento pagamento : pagamentos) {

            pagamento.mostrarValor();
            pagamento.processarPagamento();

            System.out.println("-------------------");
        }

    }
}
```

Saída:

```text
Valor: R$ 100.0
Pagamento realizado via Pix.
-------------------
Valor: R$ 250.0
Pagamento realizado via cartão.
-------------------
Valor: R$ 500.0
Pagamento realizado via boleto.
-------------------
```

## Análise do desafio

**1. Onde ocorre a abstração?**

Na declaração:

```java
public abstract class Pagamento
```

A classe define uma estrutura geral para pagamentos, mas não pode ser instanciada diretamente.

**2. Onde ocorre o uso de construtor?**

No construtor de `Pagamento`:

```java
public Pagamento(double valor) {
    this.valor = valor;
}
```

Ele inicializa o atributo compartilhado.

**3. Onde ocorre o uso de `super`?**

Nas subclasses:

```java
super(valor);
```

A instrução chama o construtor da classe abstrata.

**4. Onde ocorre a sobrescrita?**

Nas implementações de `processarPagamento()` em cada subclasse.

**5. Onde ocorre o polimorfismo?**

No array:

```java
Pagamento[] pagamentos = {
    new PagamentoPix(100),
    new PagamentoCartao(250),
    new PagamentoBoleto(500)
};
```

O array utiliza o tipo abstrato `Pagamento`, mas armazena objetos de três classes concretas.

Quando o método `processarPagamento()` é executado, cada objeto utiliza sua própria implementação.

---

# PARTE IV — RESUMO PARA REVISÃO

| Conceito | Significado | Palavra-chave ou recurso |
|---|---|---|
| Abstração | Representar características relevantes | — |
| Classe abstrata | Classe que não pode ser instanciada diretamente | `abstract class` |
| Método abstrato | Método sem implementação | `abstract` |
| Método concreto | Método com implementação | — |
| Implementação | Definir o corpo de um método abstrato | `@Override` |
| Construtor abstrato | Inicializar a parte herdada do objeto | `super()` |
| Herança | Criar uma classe especializada | `extends` |
| Polimorfismo | Tratar diferentes objetos por um tipo comum | Referência da superclasse |
| Classe concreta | Classe que pode ser instanciada | — |
| Interface | Definir contratos e capacidades | `interface` |
| Impedir instanciação direta | Declarar uma classe abstrata | `abstract` |
| Impedir herança | Declarar uma classe final | `final` |

## Erros comuns em provas

1. Afirmar que uma classe abstrata não pode possuir construtores. **Falso.**
2. Afirmar que uma classe abstrata precisa obrigatoriamente possuir métodos abstratos. **Falso.**
3. Afirmar que uma classe abstrata pode ser instanciada diretamente. **Falso.**
4. Afirmar que uma classe abstrata pode possuir métodos concretos. **Verdadeiro.**
5. Afirmar que uma classe abstrata pode possuir atributos. **Verdadeiro.**
6. Afirmar que uma classe concreta pode deixar métodos abstratos sem implementação. **Falso.**
7. Afirmar que uma classe abstrata pode estender outra classe abstrata. **Verdadeiro.**
8. Afirmar que métodos abstratos podem possuir corpo. **Falso.**
9. Afirmar que métodos abstratos podem ser `private`, `final` ou `static`. **Falso.**
10. Afirmar que uma classe abstrata pode ser `final`. **Falso.**
11. Afirmar que uma classe abstrata pode ser utilizada como tipo de referência. **Verdadeiro.**
12. Afirmar que uma classe abstrata pode possuir métodos estáticos concretos. **Verdadeiro.**
13. Afirmar que uma interface pode possuir atributos de instância. **Falso.**
14. Afirmar que uma classe pode implementar várias interfaces. **Verdadeiro.**
15. Afirmar que o construtor de uma classe abstrata é executado quando uma subclasse é instanciada. **Verdadeiro.**

**Recomendação de estudo:** resolva novamente os exercícios sem consultar o gabarito. Depois, tente modificar os exemplos, criando novas subclasses e métodos abstratos. O objetivo é compreender quando uma classe abstrata deve definir um comportamento obrigatório e quando deve fornecer uma implementação compartilhada.