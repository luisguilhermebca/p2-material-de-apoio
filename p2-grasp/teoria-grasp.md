# GRASP — Distribuição de Responsabilidades em Java

## 1. Objetivos

Ao terminar este material, você deverá ser capaz de:

- Entender o que são os padrões GRASP.
- Compreender como distribuir responsabilidades entre classes e objetos.
- Aplicar o padrão Expert de Informação.
- Aplicar o padrão Creator.
- Aplicar o padrão Controller.
- Compreender e aplicar Baixo Acoplamento.
- Compreender e aplicar Alta Coesão.
- Identificar quando dois ou mais padrões GRASP são utilizados simultaneamente.
- Avaliar implementações e identificar distribuições inadequadas de responsabilidades.

Neste material, serão estudados somente cinco padrões:

1. Expert de Informação (*Information Expert*).
2. Creator.
3. Controller.
4. Baixo Acoplamento (*Low Coupling*).
5. Alta Coesão (*High Cohesion*).

---

# PARTE I — FUNDAMENTOS DO GRASP

## 2. O que é GRASP?

GRASP é a sigla para *General Responsibility Assignment Software Patterns*, que pode ser traduzida como **Padrões Gerais de Atribuição de Responsabilidades de Software**.

GRASP reúne princípios que ajudam a decidir quais classes devem assumir determinadas responsabilidades em um sistema orientado a objetos.

Em outras palavras, GRASP ajuda a responder perguntas como:

- Qual classe deve realizar determinado cálculo?
- Qual objeto deve criar outro objeto?
- Quem deve receber uma solicitação do sistema?
- Como evitar que uma classe dependa excessivamente de outras?
- Como impedir que uma classe acumule responsabilidades demais?

Imagine que estamos desenvolvendo um sistema de biblioteca universitária.

O sistema precisa permitir:

- Cadastrar livros.
- Cadastrar usuários.
- Realizar empréstimos.
- Calcular multas.
- Registrar devoluções.
- Consultar o histórico de empréstimos.

Uma implementação ruim poderia colocar praticamente toda a lógica dentro de uma única classe:

```java
public class SistemaBiblioteca {

    public void cadastrarUsuario() {
        // Lógica de cadastro
    }

    public void cadastrarLivro() {
        // Lógica de cadastro
    }

    public void realizarEmprestimo() {
        // Lógica de empréstimo
    }

    public void calcularMulta() {
        // Lógica de multa
    }

    public void registrarDevolucao() {
        // Lógica de devolução
    }
}
```

O problema não é simplesmente a quantidade de métodos. O problema é que a classe está assumindo responsabilidades que poderiam pertencer a objetos diferentes.

Os padrões GRASP ajudam a distribuir essas responsabilidades de maneira mais adequada.

## 3. O que significa atribuir uma responsabilidade?

Uma responsabilidade representa uma obrigação de um objeto dentro do sistema.

Ela pode envolver:

- Conhecer determinada informação.
- Realizar um cálculo.
- Criar outro objeto.
- Coordenar uma operação.
- Manter ou modificar determinado estado.

Por exemplo, em um sistema de biblioteca:

| Responsabilidade | Possível responsável |
|---|---|
| Conhecer o nome de um usuário | `Usuario` |
| Calcular o valor de uma multa | `Multa` |
| Criar um empréstimo | `Usuario` ou uma classe responsável pela operação, conforme o contexto |
| Receber uma solicitação de empréstimo | `BibliotecaController` |
| Registrar os dados de um empréstimo | `Emprestimo` |

Não existe uma distribuição universal que funcione para qualquer sistema. A decisão depende das informações disponíveis, das relações entre os objetos e do objetivo de cada classe.

---

# PARTE II — EXPERT DE INFORMAÇÃO

## 4. O que é Expert de Informação?

O padrão **Expert de Informação (Information Expert)** determina que uma responsabilidade deve ser atribuída à classe que possui as informações necessárias para executá-la.

A ideia é simples:

**Se uma classe possui os dados necessários para realizar uma operação, ela geralmente é uma boa candidata para assumir essa responsabilidade.**

Imagine um sistema que precisa calcular o valor de uma multa por atraso na devolução de um livro.

Para calcular a multa, precisamos saber:

- A quantidade de dias de atraso.
- O valor cobrado por dia.

Quem possui essas informações?

Podemos representar a multa por uma classe:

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

Observe:

```java
public double calcularValor() {
    return diasAtraso * valorPorDia;
}
```

A classe `Multa` possui os dois dados necessários para realizar o cálculo.

Portanto, ela é a responsável natural por calcular o valor.

<badge color="success">GRASP aplicado: Expert de Informação</badge>

**Por que esse padrão está sendo utilizado?**

Porque a responsabilidade de calcular o valor foi atribuída à classe que possui as informações necessárias: `Multa`.

### 4.1. Uma implementação inadequada

Imagine que o cálculo fosse realizado em uma classe genérica:

```java
public class SistemaBiblioteca {

    public double calcularMulta(
        int diasAtraso,
        double valorPorDia
    ) {
        return diasAtraso * valorPorDia;
    }
}
```

Essa implementação pode funcionar, mas a classe `SistemaBiblioteca` está realizando um cálculo sobre informações que pertencem conceitualmente à multa.

Uma distribuição mais adequada seria deixar o cálculo em `Multa`.

### 4.2. Expert não significa que toda responsabilidade deve ficar em uma única classe

Considere o cálculo do valor total de um empréstimo com vários livros.

Cada livro conhece seu próprio preço de reposição:

```java
public class Livro {

    private double precoReposicao;

    public double getPrecoReposicao() {
        return precoReposicao;
    }
}
```

O empréstimo conhece quais livros estão associados a ele:

```java
import java.util.List;

public class Emprestimo {

    private List<Livro> livros;

    public double calcularValorReposicaoTotal() {
        double total = 0;

        for (Livro livro : livros) {
            total += livro.getPrecoReposicao();
        }

        return total;
    }
}
```

Nesse exemplo, temos duas responsabilidades distribuídas:

- `Livro` conhece seu próprio preço de reposição.
- `Emprestimo` conhece a coleção de livros e calcula o total.

<badge color="success">GRASP aplicado: Expert de Informação</badge>

**Por que existem duas classes envolvidas?**

Porque cada uma possui informações diferentes e necessárias para sua respectiva responsabilidade.

O `Livro` conhece seu preço. O `Emprestimo` conhece os livros que fazem parte da operação.

### 4.3. Quando utilizar Expert?

Utilize esse padrão quando precisar decidir onde colocar uma operação ou um cálculo.

Pergunte:

1. Quais informações são necessárias?
2. Qual objeto possui essas informações?
3. A responsabilidade faz sentido para o conceito representado por essa classe?

Atenção: nem sempre uma única classe possui todos os dados. Nesse caso, a responsabilidade pode ser distribuída entre diferentes objetos.

---

# PARTE III — CREATOR

## 5. O que é Creator?

O padrão **Creator** ajuda a decidir qual classe deve ser responsável por criar uma instância de outra classe.

A recomendação geral é atribuir a responsabilidade de criação a uma classe que possua uma relação significativa com o objeto criado.

Uma classe é uma boa candidata para criar outra quando, por exemplo:

- Contém objetos da classe criada.
- Agrega objetos da classe criada.
- Registra objetos da classe criada.
- Utiliza intensamente objetos da classe criada.
- Possui os dados necessários para inicializá-los.

Imagine um sistema de biblioteca no qual um usuário pode possuir vários empréstimos.

A classe `Usuario` mantém o histórico dos empréstimos:

```java
import java.util.ArrayList;
import java.util.List;

public class Usuario {

    private String nome;
    private List<Emprestimo> emprestimos = new ArrayList<>();

    public Emprestimo realizarEmprestimo(Livro livro) {

        Emprestimo emprestimo = new Emprestimo(this, livro);

        emprestimos.add(emprestimo);

        return emprestimo;
    }
}
```

A classe `Emprestimo` representa a operação:

```java
public class Emprestimo {

    private Usuario usuario;
    private Livro livro;

    public Emprestimo(Usuario usuario, Livro livro) {
        this.usuario = usuario;
        this.livro = livro;
    }
}
```

Observe que `Usuario`:

- Mantém uma coleção de empréstimos.
- Cria um novo `Emprestimo`.
- Registra o empréstimo criado em sua própria coleção.

<badge color="success">GRASP aplicado: Creator</badge>

**Por que esse padrão está sendo utilizado?**

Porque `Usuario` mantém e registra os empréstimos associados a ele. Essa relação torna a classe uma candidata adequada para criar objetos `Emprestimo`.

### 5.1. Outro exemplo de Creator

Considere um pedido que contém vários itens.

```java
import java.util.ArrayList;
import java.util.List;

public class Pedido {

    private List<ItemPedido> itens = new ArrayList<>();

    public void adicionarItem(Produto produto, int quantidade) {

        ItemPedido item = new ItemPedido(produto, quantidade);

        itens.add(item);
    }
}
```

```java
public class ItemPedido {

    private Produto produto;
    private int quantidade;

    public ItemPedido(Produto produto, int quantidade) {
        this.produto = produto;
        this.quantidade = quantidade;
    }
}
```

<badge color="success">GRASP aplicado: Creator</badge>

**Justificativa:** `Pedido` contém e mantém uma coleção de `ItemPedido`. Portanto, é uma classe adequada para criar e registrar esses itens.

### 5.2. Creator não significa que qualquer objeto pode criar qualquer outro

Imagine:

```java
public class Usuario {

    public Livro criarLivro(String titulo) {
        return new Livro(titulo);
    }
}
```

Isso pode até ser implementado, mas não existe uma relação natural que justifique `Usuario` criar livros.

O usuário não contém livros como parte de uma estrutura de criação nem é responsável pelo cadastro do catálogo.

Uma classe responsável pelo gerenciamento do catálogo seria uma candidata mais adequada.

### 5.3. Creator e Expert são a mesma coisa?

Não.

Eles podem aparecer juntos, mas resolvem problemas diferentes.

- **Expert:** decide quem deve realizar uma responsabilidade com base nas informações disponíveis.
- **Creator:** decide quem deve criar determinado objeto com base nas relações entre as classes.

Exemplo:

```java
public class Usuario {

    private List<Emprestimo> emprestimos = new ArrayList<>();

    public Emprestimo realizarEmprestimo(Livro livro) {

        Emprestimo emprestimo = new Emprestimo(this, livro);

        emprestimos.add(emprestimo);

        return emprestimo;
    }
}
```

Nesse exemplo:

- `Usuario` cria `Emprestimo`: Creator.
- `Usuario` registra o empréstimo em sua própria coleção: uma responsabilidade coerente com as informações que possui, seguindo Expert.

<badge color="success">Dois padrões aplicados: Creator + Expert de Informação</badge>

---

# PARTE IV — CONTROLLER

## 6. O que é Controller?

O padrão **Controller** define qual objeto deve receber e coordenar uma solicitação que representa um evento do sistema.

Imagine que um usuário deseja realizar um empréstimo.

O sistema precisa:

1. Receber a solicitação.
2. Identificar o usuário.
3. Verificar as condições necessárias.
4. Criar o empréstimo.
5. Registrar a operação.
6. Retornar o resultado.

Uma possibilidade inadequada seria colocar toda essa lógica na interface gráfica.

Por exemplo, um botão da tela poderia tentar consultar usuários, validar livros, criar empréstimos e modificar o histórico diretamente.

Isso faria a interface assumir responsabilidades que deveriam pertencer à lógica do sistema.

O Controller resolve esse problema.

### 6.1. Exemplo de Controller

Considere a classe:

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

A interface ou outro componente do sistema pode chamar:

```java
BibliotecaController controller = new BibliotecaController();

Emprestimo emprestimo =
    controller.realizarEmprestimo(usuario, livro);
```

<badge color="success">GRASP aplicado: Controller</badge>

**Por que esse padrão está sendo utilizado?**

Porque `BibliotecaController` recebe a solicitação do sistema e coordena o início da operação, delegando o trabalho para o objeto responsável.

O Controller não precisa realizar diretamente todas as operações.

### 6.2. Controller não deve concentrar toda a lógica do sistema

Considere esta implementação:

```java
public class BibliotecaController {

    public double calcularMulta(
        int diasAtraso,
        double valorPorDia
    ) {
        return diasAtraso * valorPorDia;
    }

    public Emprestimo criarEmprestimo(
        Usuario usuario,
        Livro livro
    ) {
        Emprestimo emprestimo =
            new Emprestimo(usuario, livro);

        usuario.adicionarEmprestimo(emprestimo);

        return emprestimo;
    }
}
```

O problema é que o Controller está acumulando responsabilidades.

Ele está:

- Recebendo solicitações.
- Calculando multas.
- Criando empréstimos.
- Modificando o histórico de usuários.

Uma solução melhor é delegar essas responsabilidades.

O cálculo da multa pode ficar em `Multa`, enquanto a criação do empréstimo pode ficar em `Usuario`, se essa classe mantém os empréstimos associados a ela.

O Controller coordena a operação.

### 6.3. Um Controller não precisa ter esse nome

O nome da classe não determina sozinho a aplicação do padrão.

Exemplos de nomes possíveis:

- `BibliotecaController`.
- `EmprestimoController`.
- `SistemaBiblioteca`.
- `ProcessadorDePedidos`.

O que importa é a responsabilidade que a classe assume.

Uma classe chamada `Controller` que calcula multas, manipula todos os dados e executa todas as regras não está necessariamente bem projetada.

### 6.4. Controller e interface gráfica

O Controller pode receber eventos de uma interface, mas não precisa estar diretamente ligado a ela.

Também pode receber solicitações de:

- Uma API REST.
- Uma aplicação web.
- Uma aplicação desktop.
- Um terminal.
- Outro componente do sistema.

O importante é que ele represente um ponto de entrada para uma operação do sistema e coordene sua execução.

---

# PARTE V — BAIXO ACOPLAMENTO

## 7. O que é acoplamento?

Acoplamento representa o grau de dependência entre classes ou módulos.

Quando uma classe depende diretamente de muitas outras, mudanças nessas classes podem afetá-la.

Por exemplo:

```java
public class BibliotecaController {

    private UsuarioRepository usuarioRepository;
    private LivroRepository livroRepository;
    private EmprestimoRepository emprestimoRepository;
    private MultaRepository multaRepository;
    private EmailService emailService;
    private RelatorioService relatorioService;

}
```

Essa classe possui dependências com diversos componentes.

Isso não significa automaticamente que o código está errado, mas é necessário avaliar se todas essas dependências são realmente necessárias.

O padrão **Baixo Acoplamento (Low Coupling)** recomenda reduzir dependências desnecessárias entre classes.

O objetivo é facilitar:

- Manutenção.
- Testes.
- Reutilização.
- Alterações.
- Evolução do sistema.

## 8. Exemplo de alto acoplamento

Imagine que a classe `Usuario` envie e-mails diretamente:

```java
public class Usuario {

    public void realizarEmprestimo() {

        // Lógica do empréstimo

        EmailService email = new EmailService();

        email.enviar(
            "usuario@email.com",
            "Empréstimo realizado"
        );
    }
}
```

O problema é que `Usuario` agora depende diretamente de `EmailService`.

Se a implementação de envio de e-mails mudar, a classe `Usuario` poderá precisar de alterações.

Além disso, a classe passa a misturar responsabilidades relacionadas ao usuário e à comunicação por e-mail.

## 9. Exemplo de baixo acoplamento com interface

Podemos criar uma abstração:

```java
public interface Notificador {

    void enviar(String destinatario, String mensagem);

}
```

Uma implementação concreta:

```java
public class EmailService implements Notificador {

    @Override
    public void enviar(String destinatario, String mensagem) {
        System.out.println("E-mail enviado para " + destinatario);
    }
}
```

Agora podemos criar uma classe responsável pelo empréstimo:

```java
public class EmprestimoService {

    private Notificador notificador;

    public EmprestimoService(Notificador notificador) {
        this.notificador = notificador;
    }

    public void registrarEmprestimo() {

        // Lógica do empréstimo

        notificador.enviar(
            "usuario@email.com",
            "Empréstimo realizado"
        );
    }
}
```

<badge color="success">GRASP aplicado: Baixo Acoplamento</badge>

**Por que esse padrão está sendo utilizado?**

Porque `EmprestimoService` depende da abstração `Notificador`, e não diretamente de uma implementação específica, como `EmailService`.

Assim, podemos substituir o mecanismo de notificação sem alterar a lógica principal do serviço.

Por exemplo, poderíamos criar:

```java
public class SmsService implements Notificador {

    @Override
    public void enviar(String destinatario, String mensagem) {
        System.out.println("SMS enviado para " + destinatario);
    }
}
```

E utilizar:

```java
Notificador notificador = new SmsService();

EmprestimoService service =
    new EmprestimoService(notificador);
```

A lógica de `EmprestimoService` continua a mesma.

**Atenção:** o uso de interfaces pode ajudar a reduzir o acoplamento, mas não significa que toda classe deva possuir uma interface. Criar abstrações sem necessidade também aumenta a complexidade.

## 10. Baixo acoplamento não significa ausência de dependências

Uma classe precisa se relacionar com outras para executar suas responsabilidades.

O objetivo não é eliminar todas as dependências.

O objetivo é evitar dependências excessivas, rígidas ou desnecessárias.

Por exemplo:

```java
public class Emprestimo {

    private Usuario usuario;
    private Livro livro;

}
```

Essa relação é natural: um empréstimo está associado a um usuário e a um livro.

A existência dessas dependências não é, por si só, um problema.

O importante é avaliar se elas fazem sentido e se estão limitadas ao necessário.

---

# PARTE VI — ALTA COESÃO

## 11. O que é coesão?

Coesão representa o grau de relação entre as responsabilidades de uma classe.

Uma classe possui alta coesão quando suas responsabilidades estão fortemente relacionadas ao seu propósito principal.

Uma classe possui baixa coesão quando reúne atividades muito diferentes e pouco relacionadas.

Imagine:

```java
public class Usuario {

    public void cadastrar() {
        // Cadastrar usuário
    }

    public void atualizarDados() {
        // Atualizar usuário
    }

    public void calcularMulta() {
        // Calcular multa
    }

    public void gerarRelatorioFinanceiro() {
        // Gerar relatório
    }

    public void enviarEmail() {
        // Enviar e-mail
    }

}
```

Essa classe acumula responsabilidades diferentes:

- Cadastro de usuário.
- Atualização de dados.
- Cálculo de multas.
- Geração de relatórios.
- Envio de e-mails.

Essas atividades não possuem uma relação suficientemente forte para justificar sua concentração em `Usuario`.

Isso caracteriza baixa coesão.

## 12. Exemplo de alta coesão

Podemos distribuir as responsabilidades:

```java
public class Usuario {

    public void atualizarDados() {
        // Atualizar dados do usuário
    }
}
```

```java
public class Multa {

    public double calcularValor() {
        // Calcular valor da multa
        return 0;
    }
}
```

```java
public class RelatorioFinanceiro {

    public void gerar() {
        // Gerar relatório financeiro
    }
}
```

```java
public class EmailService {

    public void enviar() {
        // Enviar e-mail
    }
}
```

Agora cada classe possui um propósito mais específico.

<badge color="success">GRASP aplicado: Alta Coesão</badge>

**Por que esse padrão está sendo utilizado?**

Porque as responsabilidades foram distribuídas entre classes de acordo com seus propósitos, evitando que uma classe concentre atividades sem relação direta.

## 13. Alta coesão não significa uma classe com apenas um método

Uma classe pode possuir vários métodos e continuar altamente coesa.

Exemplo:

```java
public class Usuario {

    private String nome;
    private String email;

    public void atualizarNome(String nome) {
        this.nome = nome;
    }

    public void atualizarEmail(String email) {
        this.email = email;
    }

    public String getNome() {
        return nome;
    }

    public String getEmail() {
        return email;
    }
}
```

Todos os métodos estão relacionados ao gerenciamento dos dados do usuário.

Portanto, a classe possui alta coesão.

O problema não é ter muitos métodos. O problema é reunir responsabilidades que não pertencem ao mesmo propósito.

## 14. Diferença entre baixo acoplamento e alta coesão

Esses dois padrões são relacionados, mas não são a mesma coisa.

**Baixo acoplamento:** preocupa-se com as dependências entre classes.

**Alta coesão:** preocupa-se com a organização das responsabilidades dentro de uma classe.

Exemplo:

```java
public class Usuario {

    private EmailService emailService;

    public void atualizarDados() {
        // Atualizar dados
    }

    public void enviarEmail() {
        emailService.enviar();
    }
}
```

Essa classe pode apresentar alta coesão se o envio de e-mail fizer parte do propósito definido para o objeto, mas possui uma dependência direta de `EmailService`.

Portanto, podemos avaliar os dois aspectos separadamente.

Uma boa implementação procura alcançar ambos:

- Classes com responsabilidades relacionadas.
- Poucas dependências desnecessárias entre elas.

---

# PARTE VII — APLICAÇÃO CONJUNTA DOS CINCO PADRÕES

## 15. Exemplo completo: sistema de empréstimos

Agora vamos reunir os cinco padrões em uma situação realista.

O sistema precisa permitir que um usuário realize um empréstimo de livro.

### 15.1. Classe Livro

```java
public class Livro {

    private String titulo;
    private boolean disponivel;

    public Livro(String titulo) {
        this.titulo = titulo;
        this.disponivel = true;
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

**Padrões presentes:**

- **Expert de Informação:** `Livro` conhece o próprio estado de disponibilidade e fornece operações relacionadas a ele.
- **Alta Coesão:** os métodos estão relacionados ao gerenciamento do estado do livro.

### 15.2. Classe Emprestimo

```java
import java.time.LocalDate;

public class Emprestimo {

    private Usuario usuario;
    private Livro livro;
    private LocalDate dataEmprestimo;

    public Emprestimo(Usuario usuario, Livro livro) {
        this.usuario = usuario;
        this.livro = livro;
        this.dataEmprestimo = LocalDate.now();
    }

    public Usuario getUsuario() {
        return usuario;
    }

    public Livro getLivro() {
        return livro;
    }

    public LocalDate getDataEmprestimo() {
        return dataEmprestimo;
    }
}
```

**Padrões presentes:**

- **Expert de Informação:** `Emprestimo` conhece os dados da operação, como usuário, livro e data.
- **Alta Coesão:** a classe representa e mantém informações diretamente relacionadas ao empréstimo.

### 15.3. Classe Usuario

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

**Padrões presentes:**

- **Creator:** `Usuario` cria `Emprestimo`, pois mantém uma coleção desses objetos.
- **Expert de Informação:** `Usuario` conhece seu próprio histórico de empréstimos e registra os novos empréstimos nessa coleção.
- **Alta Coesão:** a operação está relacionada à gestão dos empréstimos associados ao usuário.

### 15.4. Classe BibliotecaController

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

**Padrões presentes:**

- **Controller:** recebe a solicitação de realizar um empréstimo e delega a operação ao objeto `Usuario`.
- **Baixo Acoplamento:** não precisa conhecer os detalhes internos de criação e registro do empréstimo. Sua dependência está limitada aos objetos envolvidos na operação.

### 15.5. Classe Main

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
            "Empréstimo realizado para: "
            + emprestimo.getUsuario().getNome()
        );

        System.out.println(
            "Livro: "
            + emprestimo.getLivro().getTitulo()
        );
    }
}
```

### 15.6. Mapeamento dos padrões utilizados

| Padrão GRASP | Onde aparece | Justificativa |
|---|---|---|
| Expert de Informação | `Livro`, `Usuario` e `Emprestimo` | Cada classe trabalha com informações que conhece |
| Creator | `Usuario` | Cria e mantém os empréstimos associados a ele |
| Controller | `BibliotecaController` | Recebe a solicitação e coordena a operação |
| Baixo Acoplamento | `BibliotecaController` | Delega a operação sem conhecer seus detalhes internos |
| Alta Coesão | Todas as classes | Cada classe possui responsabilidades relacionadas ao seu propósito |

**Atenção à interpretação:** os padrões não são mutuamente exclusivos. Uma mesma classe pode aplicar mais de um padrão. Além disso, uma classe não recebe automaticamente todos os padrões apenas por existir.

O padrão precisa ser justificado pela responsabilidade efetivamente assumida.

O exemplo é didático: em um sistema real, regras adicionais poderiam ser necessárias, como prazo de empréstimo, limite de livros por usuário, persistência, transações e validações de disponibilidade.

---

# PARTE VIII — QUESTÕES TEÓRICAS

Responda às questões antes de consultar o gabarito.

## Bloco A — Fundamentos

**1.** O que significa GRASP?

**2.** Qual é a finalidade dos padrões GRASP na programação orientada a objetos?

**3.** O que significa atribuir uma responsabilidade a uma classe?

**4.** Os padrões GRASP são regras obrigatórias que precisam aparecer em todo sistema?

**5.** Uma classe pode aplicar mais de um padrão GRASP simultaneamente? Explique.

## Bloco B — Expert de Informação

**6.** O que determina o padrão Expert de Informação?

**7.** Por que o Expert de Informação recomenda atribuir uma responsabilidade à classe que possui os dados necessários para executá-la?

**8.** Considere uma classe `Produto` que possui preço e quantidade em estoque. Qual classe deveria calcular o valor total do estoque de um único produto? Justifique.

**9.** Se uma classe precisa de informações que estão distribuídas em vários objetos, ela ainda pode aplicar Expert? Explique.

**10.** O padrão Expert significa que todos os métodos de um sistema devem ficar nas classes que possuem os atributos utilizados?

## Bloco C — Creator

**11.** Qual é a finalidade do padrão Creator?

**12.** Quais relações entre classes indicam que uma classe pode ser uma boa candidata para criar outra?

**13.** Considere `Pedido` e `ItemPedido`. `Pedido` mantém uma lista de `ItemPedido`. Qual classe é uma candidata adequada para criar `ItemPedido`? Por quê?

**14.** Uma classe que cria um objeto necessariamente precisa armazená-lo? Explique.

**15.** Creator e Expert são o mesmo padrão? Diferencie os dois.

## Bloco D — Controller

**16.** Qual é a responsabilidade de um Controller?

**17.** O Controller deve executar sozinho toda a lógica de negócio de uma operação?

**18.** Um Controller precisa estar diretamente ligado a uma interface gráfica?

**19.** Considere um sistema de vendas. Uma solicitação de realizar venda chega ao sistema. Qual classe poderia receber essa solicitação e coordenar a operação?

**20.** Uma classe chamada `SistemaController` que concentra todos os cálculos, cadastros e regras de negócio está necessariamente bem projetada? Justifique.

## Bloco E — Baixo Acoplamento

**21.** O que é acoplamento?

**22.** O que significa baixo acoplamento?

**23.** Por que uma classe que depende diretamente de muitas implementações concretas pode ser difícil de manter?

**24.** Como interfaces podem ajudar a reduzir o acoplamento?

**25.** Baixo acoplamento significa que uma classe não pode depender de nenhuma outra? Explique.

## Bloco F — Alta Coesão

**26.** O que é coesão?

**27.** O que significa alta coesão?

**28.** Por que uma classe que cadastra usuários, envia e-mails e calcula multas pode apresentar baixa coesão?

**29.** Uma classe com muitos métodos necessariamente possui baixa coesão? Justifique.

**30.** Qual é a diferença entre alta coesão e baixo acoplamento?

## Bloco G — Análise de código e aplicação

**31.** Considere:

```java
public class Multa {

    private int diasAtraso;
    private double valorPorDia;

    public double calcularValor() {
        return diasAtraso * valorPorDia;
    }
}
```

Qual padrão GRASP está sendo aplicado? Justifique.

**32.** Considere:

```java
public class Pedido {

    private List<ItemPedido> itens = new ArrayList<>();

    public void adicionarItem(Produto produto, int quantidade) {
        ItemPedido item = new ItemPedido(produto, quantidade);
        itens.add(item);
    }
}
```

Qual padrão GRASP está sendo aplicado? Justifique.

**33.** Considere:

```java
public class VendaController {

    public void realizarVenda(Venda venda) {
        venda.finalizar();
    }
}
```

Qual padrão GRASP está sendo aplicado? Justifique.

**34.** Considere:

```java
public class Relatorio {

    public void gerarRelatorioFinanceiro() {}

    public void exportarPDF() {}

    public void exportarCSV() {}
}
```

Qual padrão GRASP está sendo aplicado? Justifique.

**35.** Considere:

```java
public class PagamentoService {

    private ProcessadorPagamento processador;

    public PagamentoService(ProcessadorPagamento processador) {
        this.processador = processador;
    }
}
```

Qual padrão GRASP está sendo aplicado? Justifique.

**36.** Considere:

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

Quais padrões GRASP estão presentes? Justifique cada um.

**37.** Considere um Controller que recebe uma solicitação, calcula a multa, altera o estoque, cria o empréstimo e envia um e-mail. Quais problemas podem existir nessa distribuição de responsabilidades? Relacione sua resposta aos padrões estudados.

**38.** Um sistema possui uma classe `Usuario` que contém informações do usuário e também realiza cálculos de multas. Qual princípio poderia indicar uma distribuição mais adequada dessa responsabilidade? Explique.

**39.** Um sistema possui uma classe `Pedido` que cria e armazena seus próprios itens. Qual padrão GRASP justifica essa decisão?

**40.** Um sistema possui classes com responsabilidades bem delimitadas, mas uma delas depende diretamente de várias implementações concretas. Qual padrão precisa ser observado para melhorar essa situação?

---

# PARTE IX — EXERCÍCIOS PRÁTICOS

Implemente os exercícios em Java. Identifique, em cada solução, quais padrões GRASP foram utilizados.

## Exercício 1 — Expert de Informação

Crie uma classe `Produto` com:

- Atributo `nome`.
- Atributo `preco`.
- Atributo `quantidade`.

Implemente um método `calcularValorEstoque()` que retorne:

\[
preco \times quantidade
\]

Requisitos:

1. O cálculo deve ficar na classe que possui as informações necessárias.
2. Crie um objeto `Produto`.
3. Execute o método e apresente o resultado.

**Pergunta:** qual padrão GRASP está sendo aplicado e por quê?

## Exercício 2 — Creator

Crie uma classe `Pedido` que possui uma lista de `ItemPedido`.

A classe `ItemPedido` deve possuir:

- Um produto.
- Uma quantidade.

Implemente em `Pedido` o método:

```java
public void adicionarItem(Produto produto, int quantidade)
```

Esse método deve criar um `ItemPedido` e adicioná-lo à lista.

**Perguntas:**

1. Qual classe cria `ItemPedido`?
2. Por que essa classe é uma candidata adequada?
3. Qual padrão GRASP está sendo aplicado?

## Exercício 3 — Controller

Crie um sistema simples de biblioteca.

Implemente:

- `Usuario`.
- `Livro`.
- `Emprestimo`.
- `BibliotecaController`.

O Controller deve possuir o método:

```java
public Emprestimo realizarEmprestimo(
    Usuario usuario,
    Livro livro
)
```

Ele deve receber a solicitação e delegar a operação ao objeto responsável.

Não coloque toda a lógica do empréstimo diretamente no Controller.

**Perguntas:**

1. Qual classe recebe a solicitação?
2. Qual classe executa a operação de empréstimo?
3. Por que essa distribuição representa o padrão Controller?

## Exercício 4 — Baixo Acoplamento

Crie uma interface:

```java
public interface Notificador {
    void enviar(String mensagem);
}
```

Implemente duas classes:

- `EmailNotificador`.
- `SMSNotificador`.

Crie uma classe `PedidoService` que receba um `Notificador` pelo construtor.

Ao finalizar um pedido, o serviço deve chamar `enviar()`.

Requisitos:

1. `PedidoService` não deve depender diretamente de `EmailNotificador`.
2. Deve ser possível substituir o notificador sem alterar a classe `PedidoService`.

**Pergunta:** qual padrão GRASP está sendo aplicado?

## Exercício 5 — Alta Coesão

Considere uma classe `Sistema` que possui os métodos:

- `cadastrarUsuario()`.
- `calcularMulta()`.
- `enviarEmail()`.
- `gerarRelatorio()`.
- `registrarEmprestimo()`.

Reorganize as responsabilidades em classes mais específicas.

Sugestão de classes:

- `Usuario`.
- `Multa`.
- `EmailService`.
- `RelatorioService`.
- `Emprestimo`.

**Perguntas:**

1. Por que a classe original apresenta baixa coesão?
2. Como a divisão melhora o projeto?
3. Qual padrão GRASP está sendo aplicado?

## Exercício 6 — Integração dos cinco padrões

Crie um sistema de biblioteca com as classes:

- `Usuario`.
- `Livro`.
- `Emprestimo`.
- `Multa`.
- `BibliotecaController`.

Requisitos:

1. `Usuario` deve manter uma lista de empréstimos.
2. `Usuario` deve criar e registrar novos empréstimos.
3. `Livro` deve controlar sua própria disponibilidade.
4. `Multa` deve calcular seu próprio valor.
5. `BibliotecaController` deve receber a solicitação de empréstimo e delegar a operação.
6. As responsabilidades devem ser distribuídas para evitar classes excessivamente dependentes ou com atividades sem relação.

**Tarefa:** depois de implementar, identifique em quais classes aparecem os cinco padrões GRASP e explique por que cada um está presente.

---

# DESAFIO FINAL — ANÁLISE DE PROJETO

Considere o seguinte código:

```java
public class SistemaBiblioteca {

    public void realizarEmprestimo(
        Usuario usuario,
        Livro livro
    ) {
        if (livro.isDisponivel()) {

            Emprestimo emprestimo =
                new Emprestimo(usuario, livro);

            usuario.adicionarEmprestimo(emprestimo);

            livro.setDisponivel(false);

            System.out.println("Empréstimo realizado.");
        }
    }

    public double calcularMulta(
        int diasAtraso,
        double valorPorDia
    ) {
        return diasAtraso * valorPorDia;
    }

    public void enviarEmail(String mensagem) {
        // Envio de e-mail
    }

    public void gerarRelatorio() {
        // Geração de relatório
    }
}
```

Responda:

1. Quais responsabilidades estão concentradas em `SistemaBiblioteca`?
2. Quais responsabilidades poderiam ser transferidas para outras classes?
3. Como aplicar Expert de Informação?
4. Como aplicar Creator?
5. Como aplicar Controller?
6. Como melhorar a coesão?
7. Como reduzir o acoplamento?
8. Proponha uma distribuição de responsabilidades mais adequada.

**Objetivo:** demonstrar que você consegue identificar problemas de projeto e reorganizar as responsabilidades, em vez de apenas memorizar definições.