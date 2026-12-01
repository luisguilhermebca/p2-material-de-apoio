# Gabarito — GRASP em Java

Este documento apresenta as respostas das 40 questões teóricas, as soluções dos exercícios práticos e a análise do desafio final.

# PARTE I — QUESTÕES TEÓRICAS

## Bloco A — Fundamentos

**1. O que significa GRASP?**

*General Responsibility Assignment Software Patterns*, traduzido como Padrões Gerais de Atribuição de Responsabilidades de Software.

**2. Qual é a finalidade dos padrões GRASP?**

Ajudar a distribuir responsabilidades entre classes e objetos, orientando decisões sobre quem deve conhecer informações, executar operações, criar objetos e coordenar solicitações.

**3. O que significa atribuir uma responsabilidade?**

Significa definir qual objeto será responsável por determinada atividade ou informação dentro do sistema.

Por exemplo, atribuir à classe `Multa` a responsabilidade de calcular seu próprio valor.

**4. GRASP é obrigatório em todo sistema?**

Não. GRASP fornece princípios de projeto que auxiliam nas decisões de arquitetura e distribuição de responsabilidades. Sua aplicação depende do contexto.

**5. Uma classe pode aplicar vários padrões GRASP simultaneamente?**

Sim. Os padrões não são mutuamente exclusivos.

Por exemplo, `Usuario` pode criar um objeto `Emprestimo` e manter uma lista desses objetos.

Nesse caso:

- Creator: cria o empréstimo.
- Expert de Informação: conhece e mantém seu histórico de empréstimos.

## Bloco B — Expert de Informação

**6. O que determina Expert de Informação?**

Que uma responsabilidade deve ser atribuída à classe que possui as informações necessárias para executá-la.

**7. Por que atribuir responsabilidades à classe que possui os dados necessários?**

Porque essa classe já possui o conhecimento necessário para realizar a operação, evitando transferir informações desnecessariamente para outros objetos.

Isso tende a tornar a distribuição de responsabilidades mais natural.

**8. Quem deveria calcular o valor total do estoque de um produto?**

A classe `Produto`, pois possui as informações necessárias: preço e quantidade.

Exemplo:

```java
public double calcularValorEstoque() {
    return preco * quantidade;
}
```

**Padrão aplicado: Expert de Informação.**

**9. Se as informações estão distribuídas em vários objetos, ainda podemos utilizar Expert?**

Sim. A responsabilidade pode ser distribuída.

Por exemplo, cada `Livro` conhece seu preço de reposição, enquanto `Emprestimo` conhece a lista de livros e calcula o valor total de reposição.

Cada classe realiza a operação relacionada às informações que possui.

**10. Todos os métodos devem ficar nas classes que possuem os atributos utilizados?**

Não. A decisão depende do contexto e da responsabilidade.

Uma classe pode precisar coordenar informações de vários objetos. Também existem responsabilidades de criação e coordenação que são tratadas por outros padrões, como Creator e Controller.

O Expert é uma orientação, não uma regra mecânica.

## Bloco C — Creator

**11. Qual é a finalidade de Creator?**

Determinar qual classe é uma candidata adequada para assumir a responsabilidade de criar determinado objeto.

**12. Quais relações indicam que uma classe pode criar outra?**

Uma classe é uma boa candidata quando:

- Contém objetos da outra classe.
- Agrega objetos da outra classe.
- Registra objetos da outra classe.
- Utiliza intensamente objetos da outra classe.
- Possui os dados necessários para inicializá-los.

**13. Quem deve criar `ItemPedido` quando `Pedido` mantém uma lista desses itens?**

A classe `Pedido`.

Ela contém e mantém os objetos `ItemPedido`, portanto é uma candidata adequada para criá-los.

**Padrão aplicado: Creator.**

**14. Uma classe que cria um objeto precisa necessariamente armazená-lo?**

Não. O armazenamento é uma possível justificativa para atribuir a responsabilidade de criação, mas não é uma exigência universal.

Uma classe também pode ser uma boa criadora por utilizar intensamente o objeto ou possuir os dados necessários para inicializá-lo.

**15. Creator e Expert são o mesmo padrão?**

Não.

- Creator decide quem deve criar um objeto.
- Expert decide quem deve executar uma responsabilidade com base nas informações disponíveis.

Uma mesma classe pode aplicar os dois padrões.

## Bloco D — Controller

**16. Qual é a responsabilidade de um Controller?**

Receber uma solicitação que representa um evento do sistema e coordenar o início de sua execução, delegando as operações aos objetos responsáveis.

**17. O Controller deve executar toda a lógica de negócio sozinho?**

Não.

O Controller deve coordenar a operação, não concentrar todos os cálculos, validações e manipulações de dados.

Essas responsabilidades devem ser delegadas às classes apropriadas.

**18. Um Controller precisa estar ligado a uma interface gráfica?**

Não. Ele pode receber solicitações de interfaces web, APIs, aplicações desktop, terminais ou outros componentes.

**19. Qual classe poderia receber uma solicitação de realizar venda?**

Uma classe como `VendaController` ou `SistemaVendas`.

Ela receberia a solicitação e delegaria a execução aos objetos responsáveis pela venda.

**Padrão aplicado: Controller.**

**20. Uma classe chamada `SistemaController` que concentra todas as regras está bem projetada?**

Não necessariamente.

O nome da classe não determina se o padrão está sendo aplicado corretamente.

Se ela concentra cálculos, cadastros, relatórios e outras responsabilidades, pode apresentar baixa coesão e alto acoplamento.

O Controller deve coordenar as operações, delegando responsabilidades.

## Bloco E — Baixo Acoplamento

**21. O que é acoplamento?**

É o grau de dependência entre classes ou módulos de um sistema.

**22. O que significa baixo acoplamento?**

Significa manter as dependências entre classes reduzidas e evitar dependências desnecessárias ou excessivamente rígidas.

**23. Por que depender diretamente de muitas implementações concretas pode dificultar a manutenção?**

Porque alterações nas implementações podem exigir modificações nas classes dependentes.

Isso aumenta o impacto das mudanças e dificulta testes e reutilização.

**24. Como interfaces podem reduzir o acoplamento?**

Interfaces permitem que uma classe dependa de um contrato, em vez de depender diretamente de uma implementação específica.

Exemplo:

```java
public class PedidoService {

    private Notificador notificador;

    public PedidoService(Notificador notificador) {
        this.notificador = notificador;
    }
}
```

`PedidoService` depende de `Notificador`, e não diretamente de `EmailNotificador`.

**Padrão aplicado: Baixo Acoplamento.**

**25. Baixo acoplamento significa ausência de dependências?**

Não.

Classes precisam se relacionar para realizar suas responsabilidades.

O objetivo é evitar dependências desnecessárias e reduzir a rigidez das relações entre elas.

## Bloco F — Alta Coesão

**26. O que é coesão?**

É o grau de relação entre as responsabilidades de uma classe.

**27. O que significa alta coesão?**

Significa que as responsabilidades de uma classe estão relacionadas ao seu propósito principal.

**28. Por que uma classe que cadastra usuários, envia e-mails e calcula multas pode apresentar baixa coesão?**

Porque reúne atividades de naturezas diferentes e pouco relacionadas.

O cadastro pertence ao gerenciamento de usuários, o envio de e-mails pertence à comunicação e o cálculo de multas pertence às regras financeiras ou de empréstimo.

Essas responsabilidades poderiam ser distribuídas entre classes diferentes.

**Padrão aplicado: Alta Coesão**, quando reorganizamos essas responsabilidades para que cada classe tenha um propósito mais específico.

**29. Uma classe com muitos métodos necessariamente possui baixa coesão?**

Não.

Uma classe pode ter muitos métodos e continuar altamente coesa, desde que todos estejam relacionados ao seu propósito.

Por exemplo, uma classe `Usuario` pode ter métodos para atualizar nome, atualizar e-mail, consultar dados e alterar informações cadastrais.

**30. Diferença entre alta coesão e baixo acoplamento?**

- Alta coesão: analisa a relação entre as responsabilidades dentro de uma classe.
- Baixo acoplamento: analisa as dependências entre classes diferentes.

Uma classe pode ter alta coesão e ainda depender excessivamente de outras classes.

## Bloco G — Análise de código e aplicação

**31. Qual padrão está sendo aplicado no cálculo da multa?**

```java
public class Multa {

    private int diasAtraso;
    private double valorPorDia;

    public double calcularValor() {
        return diasAtraso * valorPorDia;
    }
}
```

**Resposta: Expert de Informação.**

A classe `Multa` possui os dados necessários para calcular seu próprio valor: dias de atraso e valor por dia.

Portanto, é a responsável adequada pelo cálculo.

**32. Qual padrão está sendo aplicado na criação de `ItemPedido`?**

```java
public class Pedido {

    private List<ItemPedido> itens = new ArrayList<>();

    public void adicionarItem(Produto produto, int quantidade) {
        ItemPedido item = new ItemPedido(produto, quantidade);
        itens.add(item);
    }
}
```

**Resposta: Creator.**

`Pedido` cria `ItemPedido` porque mantém uma coleção desses objetos.

Também existe uma responsabilidade coerente com Expert de Informação: `Pedido` conhece os itens que compõem o pedido e os registra em sua coleção.

Entretanto, a aplicação mais explícita no exemplo é Creator.

**33. Qual padrão está sendo aplicado?**

```java
public class VendaController {

    public void realizarVenda(Venda venda) {
        venda.finalizar();
    }
}
```

**Resposta: Controller.**

`VendaController` recebe a solicitação de realizar uma venda e delega a operação ao objeto `Venda`.

Ele não precisa conhecer os detalhes internos da finalização.

**34. Qual padrão está sendo aplicado?**

```java
public class Relatorio {

    public void gerarRelatorioFinanceiro() {}

    public void exportarPDF() {}

    public void exportarCSV() {}
}
```

**Resposta: Alta Coesão.**

Os métodos estão relacionados à geração e exportação de relatórios.

A classe possui um propósito bem delimitado.

**35. Qual padrão está sendo aplicado?**

```java
public class PagamentoService {

    private ProcessadorPagamento processador;

    public PagamentoService(ProcessadorPagamento processador) {
        this.processador = processador;
    }
}
```

**Resposta: Baixo Acoplamento.**

A classe depende de uma abstração chamada `ProcessadorPagamento`, em vez de depender diretamente de uma implementação concreta.

Isso permite substituir o processador sem alterar a estrutura principal do serviço.

**36. Quais padrões estão presentes?**

```java
public class Usuario {

    private List<Emprestimo> emprestimos = new ArrayList<>();

    public Emprestimo criarEmprestimo(Livro livro) {
        Emprestimo emprestimo = new Emprestimo(this, livro);
        emprestimos.add(emprestimo);
        return emprestimo;
    }
}
```

**Resposta: Creator e Expert de Informação.**

- Creator: `Usuario` cria `Emprestimo`, pois mantém uma coleção desses objetos.
- Expert de Informação: `Usuario` conhece seu histórico e é responsável por registrar os empréstimos associados a ele.

Também existe uma boa indicação de alta coesão, pois a operação está relacionada à gestão dos empréstimos do usuário.

**37. Quais problemas existem em um Controller que calcula multas, altera estoque, cria empréstimos e envia e-mails?**

Ele está acumulando responsabilidades que poderiam pertencer a outras classes.

Os problemas são:

- Baixa coesão: reúne atividades de naturezas diferentes.
- Possível alto acoplamento: precisa conhecer e manipular diversos componentes.
- Violação da distribuição adequada de responsabilidades: o Controller deixa de apenas coordenar e passa a executar grande parte da lógica.

Uma solução seria:

- `Multa`: calcular multas — Expert.
- `Livro`: controlar sua disponibilidade — Expert.
- `Usuario`: criar e registrar empréstimos, se mantiver essa coleção — Creator e Expert.
- `Notificador`: definir o contrato de notificação — apoio ao baixo acoplamento.
- `BibliotecaController`: receber a solicitação e coordenar — Controller.

**38. Qual princípio pode melhorar a distribuição dos cálculos de multas?**

Expert de Informação.

O cálculo pode ser atribuído à classe `Multa`, que possui os dados necessários, em vez de ficar na classe `Usuario`.

Também podemos considerar Alta Coesão, pois essa distribuição deixa `Usuario` mais concentrada nas responsabilidades relacionadas ao usuário.

**39. Qual padrão justifica `Pedido` criar e armazenar seus próprios itens?**

Creator.

`Pedido` mantém os objetos `ItemPedido` e, por isso, é uma candidata adequada para criá-los.

**40. Qual padrão deve ser observado quando uma classe depende de várias implementações concretas?**

Baixo Acoplamento.

Uma possível solução é utilizar abstrações, como interfaces, para reduzir a dependência direta de implementações específicas.

---

# PARTE II — EXERCÍCIOS PRÁTICOS

## Exercício 1 — Expert de Informação

**Objetivo:** atribuir um cálculo à classe que possui as informações necessárias.

### Produto.java

```java
public class Produto {

    private String nome;
    private double preco;
    private int quantidade;

    public Produto(String nome, double preco, int quantidade) {
        this.nome = nome;
        this.preco = preco;
        this.quantidade = quantidade;
    }

    public double calcularValorEstoque() {
        return preco * quantidade;
    }

    public String getNome() {
        return nome;
    }
}
```

### Main.java

```java
public class Main {

    public static void main(String[] args) {

        Produto produto = new Produto("Notebook", 3000, 5);

        System.out.println("Produto: " + produto.getNome());

        System.out.println(
            "Valor em estoque: R$ " +
            produto.calcularValorEstoque()
        );
    }
}
```

Saída:

```text
Produto: Notebook
Valor em estoque: R$ 15000.0
```

**Padrão aplicado: Expert de Informação.**

**Justificativa:** `Produto` possui o preço e a quantidade, portanto possui as informações necessárias para calcular o valor do próprio estoque.

## Exercício 2 — Creator

**Objetivo:** atribuir a criação de um objeto à classe que possui uma relação significativa com ele.

### Produto.java

```java
public class Produto {

    private String nome;
    private double preco;

    public Produto(String nome, double preco) {
        this.nome = nome;
        this.preco = preco;
    }

    public double getPreco() {
        return preco;
    }

    public String getNome() {
        return nome;
    }
}
```

### ItemPedido.java

```java
public class ItemPedido {

    private Produto produto;
    private int quantidade;

    public ItemPedido(Produto produto, int quantidade) {
        this.produto = produto;
        this.quantidade = quantidade;
    }

    public double calcularSubtotal() {
        return produto.getPreco() * quantidade;
    }
}
```

### Pedido.java

```java
import java.util.ArrayList;
import java.util.List;

public class Pedido {

    private List<ItemPedido> itens = new ArrayList<>();

    public void adicionarItem(Produto produto, int quantidade) {

        ItemPedido item = new ItemPedido(produto, quantidade);

        itens.add(item);
    }

    public double calcularTotal() {

        double total = 0;

        for (ItemPedido item : itens) {
            total += item.calcularSubtotal();
        }

        return total;
    }
}
```

### Main.java

```java
public class Main {

    public static void main(String[] args) {

        Produto notebook = new Produto("Notebook", 3000);
        Produto mouse = new Produto("Mouse", 100);

        Pedido pedido = new Pedido();

        pedido.adicionarItem(notebook, 2);
        pedido.adicionarItem(mouse, 3);

        System.out.println("Total: R$ " + pedido.calcularTotal());
    }
}
```

Saída:

```text
Total: R$ 6300.0
```

**Padrões aplicados:**

- **Creator:** `Pedido` cria `ItemPedido`, pois mantém uma coleção desses objetos.
- **Expert de Informação:** `ItemPedido` calcula seu próprio subtotal, pois conhece o produto e a quantidade.
- **Expert de Informação:** `Pedido` calcula o total porque conhece todos os itens que compõem o pedido.

Observe que os padrões aparecem em classes diferentes e cumprem responsabilidades diferentes.

## Exercício 3 — Controller

**Objetivo:** receber uma solicitação e delegar sua execução.

### Livro.java

```java
public class Livro {

    private String titulo;
    private boolean disponivel = true;

    public Livro(String titulo) {
        this.titulo = titulo;
    }

    public boolean isDisponivel() {
        return disponivel;
    }

    public void marcarComoEmprestado() {
        disponivel = false;
    }

    public String getTitulo() {
        return titulo;
    }
}
```

### Emprestimo.java

```java
public class Emprestimo {

    private Usuario usuario;
    private Livro livro;

    public Emprestimo(Usuario usuario, Livro livro) {
        this.usuario = usuario;
        this.livro = livro;
    }

    public Livro getLivro() {
        return livro;
    }
}
```

### Usuario.java

```java
import java.util.ArrayList;
import java.util.List;

public class Usuario {

    private String nome;
    private List<Emprestimo> emprestimos = new ArrayList<>();

    public Usuario(String nome) {
        this.nome = nome;
    }

    public Emprestimo realizarEmprestimo(Livro livro) {

        if (!livro.isDisponivel()) {
            throw new IllegalStateException(
                "Livro indisponível."
            );
        }

        Emprestimo emprestimo = new Emprestimo(this, livro);

        livro.marcarComoEmprestado();

        emprestimos.add(emprestimo);

        return emprestimo;
    }

    public String getNome() {
        return nome;
    }
}
```

### BibliotecaController.java

```java
public class BibliotecaController {

    public Emprestimo realizarEmprestimo(
        Usuario usuario,
        Livro livro
    ) {
        return usuario.realizarEmprestimo(livro);
    }
}
```

### Main.java

```java
public class Main {

    public static void main(String[] args) {

        Usuario usuario = new Usuario("Carlos");
        Livro livro = new Livro("Clean Code");

        BibliotecaController controller =
            new BibliotecaController();

        Emprestimo emprestimo =
            controller.realizarEmprestimo(usuario, livro);

        System.out.println(
            "Empréstimo realizado: " +
            emprestimo.getLivro().getTitulo()
        );
    }
}
```

Saída:

```text
Empréstimo realizado: Clean Code
```

**Padrões aplicados:**

- **Controller:** `BibliotecaController` recebe a solicitação e delega a operação.
- **Creator:** `Usuario` cria o objeto `Emprestimo`.
- **Expert de Informação:** `Usuario` conhece seu histórico e registra o novo empréstimo.
- **Expert de Informação:** `Livro` controla seu próprio estado de disponibilidade.
- **Alta Coesão:** as responsabilidades estão distribuídas entre classes com propósitos específicos.

**Respostas:**

1. `BibliotecaController` recebe a solicitação.
2. `Usuario` executa a operação de empréstimo, utilizando os objetos envolvidos.
3. O Controller coordena e delega, sem precisar implementar toda a lógica da operação.

## Exercício 4 — Baixo Acoplamento

**Objetivo:** depender de uma abstração, e não de uma implementação específica.

### Notificador.java

```java
public interface Notificador {

    void enviar(String mensagem);
}
```

### EmailNotificador.java

```java
public class EmailNotificador implements Notificador {

    @Override
    public void enviar(String mensagem) {
        System.out.println("E-mail: " + mensagem);
    }
}
```

### SMSNotificador.java

```java
public class SMSNotificador implements Notificador {

    @Override
    public void enviar(String mensagem) {
        System.out.println("SMS: " + mensagem);
    }
}
```

### PedidoService.java

```java
public class PedidoService {

    private Notificador notificador;

    public PedidoService(Notificador notificador) {
        this.notificador = notificador;
    }

    public void finalizarPedido() {

        System.out.println("Pedido finalizado.");

        notificador.enviar("Seu pedido foi finalizado.");
    }
}
```

### Main.java

```java
public class Main {

    public static void main(String[] args) {

        Notificador notificador = new EmailNotificador();

        PedidoService service = new PedidoService(notificador);

        service.finalizarPedido();

    }
}
```

Para utilizar SMS, basta alterar a implementação fornecida:

```java
Notificador notificador = new SMSNotificador();
```

A classe `PedidoService` não precisa ser modificada.

**Padrão aplicado: Baixo Acoplamento.**

**Justificativa:** `PedidoService` depende da interface `Notificador`, não de `EmailNotificador` ou `SMSNotificador`.

Também existe uma boa separação de responsabilidades, pois cada notificador cuida de seu próprio mecanismo de envio.

## Exercício 5 — Alta Coesão

**Objetivo:** distribuir responsabilidades conforme o propósito de cada classe.

Uma possível solução:

### Usuario.java

```java
public class Usuario {

    public void cadastrar() {
        System.out.println("Usuário cadastrado.");
    }
}
```

### Multa.java

```java
public class Multa {

    public double calcular(
        int diasAtraso,
        double valorPorDia
    ) {
        return diasAtraso * valorPorDia;
    }
}
```

### EmailService.java

```java
public class EmailService {

    public void enviarEmail(String mensagem) {
        System.out.println("E-mail enviado: " + mensagem);
    }
}
```

### RelatorioService.java

```java
public class RelatorioService {

    public void gerarRelatorio() {
        System.out.println("Relatório gerado.");
    }
}
```

### Emprestimo.java

```java
public class Emprestimo {

    public void registrar() {
        System.out.println("Empréstimo registrado.");
    }
}
```

**Padrão aplicado: Alta Coesão.**

**Respostas:**

1. A classe original possui baixa coesão porque reúne atividades diferentes.
2. A divisão deixa cada classe responsável por uma área mais específica.
3. O padrão aplicado é Alta Coesão, pois as responsabilidades foram agrupadas conforme seus propósitos.

Também podemos observar Expert de Informação no cálculo de multa, caso os dados necessários sejam mantidos pela própria classe `Multa`.

## Exercício 6 — Integração dos cinco padrões

**Objetivo:** aplicar os cinco padrões em um mesmo sistema.

Uma possível implementação:

### Livro.java

```java
public class Livro {

    private String titulo;
    private boolean disponivel = true;

    public Livro(String titulo) {
        this.titulo = titulo;
    }

    public boolean isDisponivel() {
        return disponivel;
    }

    public void marcarComoEmprestado() {
        disponivel = false;
    }

    public String getTitulo() {
        return titulo;
    }
}
```

### Emprestimo.java

```java
import java.time.LocalDate;

public class Emprestimo {

    private Usuario usuario;
    private Livro livro;
    private LocalDate data;

    public Emprestimo(Usuario usuario, Livro livro) {
        this.usuario = usuario;
        this.livro = livro;
        this.data = LocalDate.now();
    }

    public Livro getLivro() {
        return livro;
    }

    public LocalDate getData() {
        return data;
    }
}
```

### Usuario.java

```java
import java.util.ArrayList;
import java.util.List;

public class Usuario {

    private String nome;
    private List<Emprestimo> emprestimos = new ArrayList<>();

    public Usuario(String nome) {
        this.nome = nome;
    }

    public Emprestimo realizarEmprestimo(Livro livro) {

        if (!livro.isDisponivel()) {
            throw new IllegalStateException(
                "Livro indisponível."
            );
        }

        Emprestimo emprestimo = new Emprestimo(this, livro);

        livro.marcarComoEmprestado();

        emprestimos.add(emprestimo);

        return emprestimo;
    }

    public String getNome() {
        return nome;
    }
}
```

### Multa.java

```java
public class Multa {

    private int diasAtraso;
    private double valorPorDia;

    public Multa(int diasAtraso, double valorPorDia) {
        this.diasAtraso = diasAtraso;
        this.valorPorDia = valorPorDia;
    }

    public double calcularValor() {
        return diasAtraso * valorPorDia;
    }
}
```

### BibliotecaController.java

```java
public class BibliotecaController {

    public Emprestimo realizarEmprestimo(
        Usuario usuario,
        Livro livro
    ) {
        return usuario.realizarEmprestimo(livro);
    }
}
```

### Main.java

```java
public class Main {

    public static void main(String[] args) {

        Usuario usuario = new Usuario("Ana");
        Livro livro = new Livro("Clean Code");

        BibliotecaController controller =
            new BibliotecaController();

        Emprestimo emprestimo =
            controller.realizarEmprestimo(usuario, livro);

        System.out.println(
            "Usuário: " + usuario.getNome()
        );

        System.out.println(
            "Livro: " + emprestimo.getLivro().getTitulo()
        );

        Multa multa = new Multa(3, 2.50);

        System.out.println(
            "Multa: R$ " + multa.calcularValor()
        );
    }
}
```

### Identificação dos padrões

| Padrão | Classe | Justificativa |
|---|---|---|
| Expert de Informação | `Livro` | Conhece e controla sua disponibilidade |
| Expert de Informação | `Multa` | Possui os dados para calcular seu valor |
| Expert de Informação | `Usuario` | Conhece e mantém seu histórico de empréstimos |
| Creator | `Usuario` | Cria e registra objetos `Emprestimo` |
| Controller | `BibliotecaController` | Recebe e delega a solicitação |
| Baixo Acoplamento | `BibliotecaController` | Delega a operação sem conhecer seus detalhes internos |
| Alta Coesão | Todas as classes | Cada classe possui responsabilidades relacionadas ao seu propósito |

**Observação:** esse exercício demonstra uma distribuição possível, não a única. Em um sistema maior, poderíamos introduzir repositórios, serviços de aplicação e outras abstrações.

---

# PARTE III — DESAFIO FINAL: ANÁLISE DE PROJETO

## 1. Quais responsabilidades estão concentradas em `SistemaBiblioteca`?

A classe concentra:

- Coordenar empréstimos.
- Criar objetos `Emprestimo`.
- Registrar empréstimos nos usuários.
- Alterar a disponibilidade dos livros.
- Calcular multas.
- Enviar e-mails.
- Gerar relatórios.

São responsabilidades de diferentes áreas do sistema.

## 2. Quais responsabilidades poderiam ser transferidas?

Uma possível distribuição:

| Responsabilidade | Classe sugerida |
|---|---|
| Criar e registrar empréstimos | `Usuario` |
| Controlar disponibilidade | `Livro` |
| Calcular multas | `Multa` |
| Enviar e-mails | `EmailService` |
| Gerar relatórios | `RelatorioService` |
| Receber e coordenar solicitações | `BibliotecaController` |

## 3. Como aplicar Expert de Informação?

Atribuindo cada operação à classe que possui as informações necessárias.

Exemplos:

- `Livro` controla sua disponibilidade.
- `Multa` calcula seu valor.
- `Usuario` conhece e mantém seus empréstimos.

## 4. Como aplicar Creator?

Se `Usuario` mantém uma coleção de empréstimos, ele pode ser responsável por criar os objetos `Emprestimo` e adicioná-los à coleção.

## 5. Como aplicar Controller?

Criando `BibliotecaController` para receber a solicitação de realizar empréstimo e delegar a operação a `Usuario`.

## 6. Como melhorar a coesão?

Separando as responsabilidades por propósito:

- Usuários em `Usuario`.
- Multas em `Multa`.
- Notificações em `EmailService`.
- Relatórios em `RelatorioService`.
- Empréstimos em `Emprestimo` e nas operações relacionadas.

## 7. Como reduzir o acoplamento?

Uma possibilidade é utilizar interfaces para serviços que podem ter diferentes implementações.

Por exemplo:

```java
public interface Notificador {
    void enviarEmail(String mensagem);
}
```

A classe responsável pela operação dependeria de `Notificador`, e não diretamente de uma implementação concreta.

Também é importante evitar que o Controller conheça detalhes internos de todas as classes.

## 8. Proposta de distribuição final

Uma arquitetura simplificada poderia ser:

```text
BibliotecaController
        |
        v
     Usuario
        |
        +------> Emprestimo
        |
        +------> Livro

Multa
EmailService
RelatorioService
```

Essa representação é apenas ilustrativa. As classes `Multa`, `EmailService` e `RelatorioService` seriam utilizadas pelas operações que necessitassem delas.

**Padrões aplicados na proposta:**

- Controller: coordenação das solicitações.
- Creator: criação de empréstimos pelo usuário que os mantém.
- Expert: operações realizadas pelas classes que possuem os dados necessários.
- Alta Coesão: responsabilidades separadas por propósito.
- Baixo Acoplamento: dependências limitadas e uso de abstrações quando necessário.

---

# PARTE IV — RESUMO PARA REVISÃO

| Padrão GRASP | Pergunta que ele responde | Ideia central |
|---|---|---|
| Expert de Informação | Quem deve executar essa operação? | Quem possui as informações necessárias |
| Creator | Quem deve criar esse objeto? | Uma classe com relação significativa com o objeto criado |
| Controller | Quem recebe a solicitação do sistema? | Um objeto que coordena a operação |
| Baixo Acoplamento | Como reduzir dependências? | Evitar dependências desnecessárias e rígidas |
| Alta Coesão | Como organizar as responsabilidades? | Manter responsabilidades relacionadas na mesma classe |

## Como diferenciar os cinco padrões em uma prova?

Imagine que o enunciado apresenta a seguinte situação:

**1. Uma classe possui os dados necessários para realizar um cálculo.**

Resposta: Expert de Informação.

**2. Uma classe mantém uma lista de objetos e é responsável por criá-los.**

Resposta: Creator.

**3. Uma classe recebe uma solicitação de realizar uma operação e delega sua execução.**

Resposta: Controller.

**4. Uma classe depende diretamente de várias implementações concretas, dificultando substituições.**

Resposta: Baixo Acoplamento.

**5. Uma classe reúne cadastro, cálculo de multas, envio de mensagens e geração de relatórios.**

Resposta: Alta Coesão, pois é necessário reorganizar as responsabilidades.

## Erros comuns em provas

1. Afirmar que Expert significa colocar todos os métodos na classe que possui os atributos. **Falso.**
2. Afirmar que Creator é responsável por definir quem executa os cálculos. **Falso.**
3. Afirmar que o Controller deve concentrar toda a lógica de negócio. **Falso.**
4. Afirmar que baixo acoplamento significa ausência de dependências. **Falso.**
5. Afirmar que alta coesão significa ter poucos métodos. **Falso.**
6. Afirmar que uma classe pode aplicar Creator e Expert simultaneamente. **Verdadeiro.**
7. Afirmar que interfaces podem ajudar a reduzir o acoplamento. **Verdadeiro.**
8. Afirmar que uma classe pode possuir alta coesão e ainda apresentar alto acoplamento. **Verdadeiro.**
9. Afirmar que o nome `Controller` é suficiente para garantir a aplicação do padrão. **Falso.**
10. Afirmar que Creator depende de relações entre as classes, como contenção e agregação. **Verdadeiro.**

**Recomendação de estudo:** pratique principalmente a identificação dos padrões em trechos de código. Em questões de GRASP, não basta reconhecer o nome de uma classe: é necessário observar quem possui os dados, quem cria os objetos, quem recebe as solicitações e como as responsabilidades estão distribuídas.