



Lume — Documentação da linguagem
Versão documentada: 0.1
Extensão dos arquivos: .lm
Comando do compilador: lm
Status: protótipo funcional do núcleo da linguagem

Esta documentação descreve a linguagem Lume e, principalmente, o subconjunto que o compilador 0.1 consegue transformar em executável. A Lume está em desenvolvimento: algumas construções já são reconhecidas pelo lexer/parser, mas ainda não possuem implementação no backend. Esses casos estão identificados como planejados ou ainda não compilados.

Sumário
O que é Lume
Instalação e primeiros comandos
Seu primeiro programa
Estrutura de um arquivo
Comentários e identificadores
Literais
Tipos de dados
Variáveis e constantes locais
Operadores
Conversão e verificação de tipos
Condições
Laços de repetição
Funções
Structs
Enums
Arrays de tamanho fixo
Strings, print e interpolação
Modelo de memória: sem heap
Erros e diagnóstico
Comandos da ferramenta lm
Exemplos completos
Recursos reconhecidos, mas ainda não compilados
Limitações conhecidas da versão 0.1
Próximos passos
1. O que é Lume
Lume é uma linguagem de programação independente, com sintaxe inspirada na família C. Seu objetivo é oferecer código legível, compilação nativa e controle explícito sobre os recursos utilizados pelo programa.

Um programa Lume usa a extensão .lm e possui uma função de entrada chamada main:

func main() -> int {
    print("Olá, mundo!");
    return 0;
}
1.1. Características do projeto
Sintaxe com funções declaradas por func.
Tipo de retorno indicado por ->.
Blocos delimitados por { e }.
Instruções terminadas por ;.
Tipos escalares explícitos e inferência local com let e var.
Compilação para executável nativo.
Structs com semântica de valor.
Arrays proprietários com tamanho fixo.
Modelo de linguagem sem heap.
1.2. Como o compilador 0.1 funciona
O compilador atual é um protótipo e utiliza este fluxo:

Arquivo .lm
    │
    ▼
Lexer (tokens)
    │
    ▼
Parser (AST)
    │
    ▼
Validação e geração de C11
    │
    ▼
Driver C (Zig cc, Clang, cc ou GCC)
    │
    ▼
Executável nativo
O compilador gera um arquivo C intermediário dentro da pasta build e usa um driver C para criar o executável. Isso é um detalhe da implementação 0.1; o objetivo futuro é poder substituir esse backend por uma representação intermediária própria e LLVM.

2. Instalação e primeiros comandos
No Windows, a distribuição da Lume inclui um instalador gráfico. Na instalação padrão, os componentes internos necessários são baixados e mantidos dentro da pasta da própria Lume. O usuário não precisa configurar Python ou Clang manualmente.

Depois de instalar, abra um novo CMD ou PowerShell e verifique:

lm --version
Para ver a ajuda:

lm
Crie uma pasta para o projeto e dentro dela crie main.lm.

MeuProjeto/
└── main.lm
A partir da pasta do projeto, use:

lm check main.lm
lm build main.lm
lm run main.lm
A instalação gráfica para Windows precisa de internet durante a instalação para baixar os componentes portáteis quando eles ainda não estão presentes.

3. Seu primeiro programa
Crie main.lm com o seguinte conteúdo:

func main() -> int {
    print("Olá, Lume!");
    return 0;
}
No terminal, execute:

lm run main.lm
Saída esperada:

Olá, Lume!
Para apenas verificar o código, sem gerar o executável:

lm check main.lm
Para gerar o executável sem executá-lo:

lm build main.lm
O executável será colocado em build/main.exe no Windows (ou build/main em sistemas Unix-like). O C intermediário também será salvo como build/main.c.

4. Estrutura de um arquivo
A versão atual aceita declarações globais de funções, structs, enums e algumas outras construções sintáticas. Para um programa executável, deve existir exatamente uma função de entrada adequada:

func main() -> int {
    // Instruções do programa ficam aqui.
    return 0;
}
A compilação de executável 0.1 exige func main() -> int.

As funções podem ser declaradas antes ou depois de main no mesmo arquivo:

func main() -> int {
    int resultado = somar(12, 8);
    print("Resultado: {resultado}");
    return 0;
}

func somar(int a, int b) -> int {
    return a + b;
}
Limite atual: o backend 0.1 compila um arquivo .lm por vez. O sistema de módulos com import ainda não está ligado ao backend.

5. Comentários e identificadores
5.1. Comentário de uma linha
Use //:

// Este é um comentário.
int vida = 100;
5.2. Comentário de bloco
Use /* e */:

/*
   Este comentário pode ocupar
   várias linhas.
*/
Comentários de bloco aninhados são reconhecidos pelo lexer.

5.3. Identificadores
Exemplos de identificadores:

vida
vidaAtual
_jogador
inimigo2
Jogador
Identificadores começam com uma letra ou _ e podem conter letras, números e _. A linguagem diferencia maiúsculas de minúsculas: vida, Vida e VIDA são nomes distintos.

Convenção recomendada:

camelCase para funções e variáveis.
PascalCase para structs, enums e tipos personalizados.
UPPER_SNAKE_CASE para constantes, quando aplicável.
6. Literais
6.1. Inteiros
int a = 10;
int b = 500;
int c = 1_000_000;
O lexer também reconhece literais hexadecimais e binários:

int cor = 0xFF;
int flags = 0b1010;
6.2. Decimais
float velocidade = 5.5;
double precisao = 3.14159;
double cientifico = 1.2e3;
6.3. Booleanos
bool ligado = true;
bool removido = false;
6.4. Caracteres
char inicial = 'L';
char quebra = '\n';
O backend 0.1 representa char por um inteiro de 32 bits e imprime o valor como caractere. O lexer aceita um único caractere Unicode por literal.

6.5. Strings
string mensagem = "Olá, mundo!";
string caminho = "C:\\Lume\\projeto";
Escapes reconhecidos incluem:

Escape	Significado
\n	Nova linha
\r	Retorno de carro
\t	Tabulação
\0	Caractere nulo
\\	Barra invertida
\"	Aspas duplas
\'	Aspas simples
\u{41}	Caractere Unicode pelo código hexadecimal
7. Tipos de dados
Os tipos escalares reconhecidos pelo compilador incluem:

Tipo	Descrição	Representação no backend 0.1
bool	Booleano	bool de C
char	Caractere	inteiro sem sinal de 32 bits
string	Texto	ponteiro para texto constante (const char *)
int	Inteiro de 32 bits	int32_t
uint	Inteiro sem sinal de 32 bits	uint32_t
i8	Inteiro com sinal de 8 bits	int8_t
i16	Inteiro com sinal de 16 bits	int16_t
i32	Inteiro com sinal de 32 bits	int32_t
i64	Inteiro com sinal de 64 bits	int64_t
u8	Inteiro sem sinal de 8 bits	uint8_t
u16	Inteiro sem sinal de 16 bits	uint16_t
u32	Inteiro sem sinal de 32 bits	uint32_t
u64	Inteiro sem sinal de 64 bits	uint64_t
isize	Inteiro do tamanho de ponteiro	intptr_t
usize	Inteiro sem sinal do tamanho de ponteiro	uintptr_t
float	Decimal de 32 bits	float
double	Decimal de 64 bits	double
void	Ausência de valor de retorno	void
struct e enum permitem criar tipos personalizados. Classes, interfaces e tipos genéricos fazem parte do design da linguagem, mas ainda não são compilados pelo backend 0.1.

any, null, referências e ponteiros fazem parte da sintaxe em desenvolvimento, mas não são tipos utilizáveis de ponta a ponta nesta versão. Em particular, null ainda não possui semântica de inicialização implementada.

8. Variáveis e constantes locais
A Lume 0.1 aceita declarações com tipo explícito e inferência local.

8.1. Tipo explícito
int idade = 25;
float velocidade = 4.5;
bool ativo = true;
string nome = "Lume";
8.2. var: variável mutável
var permite alterar o valor depois da declaração:

var vida = 100;
vida = 75;
vida -= 10;
O tipo é inferido a partir do inicializador e não muda durante a execução.

8.3. let: variável imutável
let declara um nome que não pode receber uma nova atribuição:

let nome = "Aventureiro";
let tentativas = 3;
A tentativa de reatribuir uma variável let é rejeitada pelo compilador:

let vida = 100;
vida = 50; // Erro: let é imutável.
8.4. Anotação de tipo com let e var
A sintaxe também permite indicar o tipo:

let idade: int = 25;
var titulo: string = "Explorador";
8.5. const
const também declara um valor local imutável:

const LIMITE = 10;
Na implementação 0.1, const é tratado como imutável no escopo local. Constantes globais ainda não fazem parte do conjunto de declarações globais suportado.

8.6. Inicialização obrigatória
Nesta versão, uma variável escalar precisa ser inicializada na declaração:

int pontos = 0;
A exceção prática são arrays de tamanho fixo, que são inicializados com zeros pelo backend:

int[4] valores;
9. Operadores
9.1. Aritméticos
Operador	Operação	Exemplo
+	Adição	a + b
-	Subtração	a - b
*	Multiplicação	a * b
/	Divisão	a / b
%	Resto da divisão	a % b
**	Potência	a ** b
Exemplo:

func main() -> int {
    int a = 10;
    int b = 3;

    print("Soma: {a + b}");
    print("Resto: {a % b}");
    print("Potência: {a ** b}");

    return 0;
}
** e **= são convertidos pelo backend usando a função matemática pow. O resultado pode seguir as regras de conversão numérica do backend C.

9.2. Comparação
==   !=   >   <   >=   <=
Exemplo:

if (vida <= 0) {
    print("Derrotado");
}
9.3. Lógicos
&&   ||   !
Exemplo:

if (vida > 0 && escudo == 0) {
    print("Sem escudo, mas ainda vivo");
}
9.4. Atribuição composta
=   +=   -=   *=   /=   %=   **=
Exemplo:

var pontos = 10;
pontos += 5;
pontos *= 2;
pontos -= 3;
9.5. Incremento e decremento
var contador = 0;
contador++;
contador--;
9.6. Bit a bit
O lexer e parser reconhecem operadores como &, | e ^ em expressões. Sua utilização deve ser feita com tipos inteiros. O suporte e as verificações de tipos ainda são básicos no protótipo.

9.7. Precedência resumida
Da menor para a maior precedência, a implementação usa aproximadamente esta ordem:

Atribuição: =, +=, -=, *=, /=, %=, **=.
OU lógico: ||.
E lógico: &&.
OU bit a bit: |.
XOR bit a bit: ^.
E bit a bit: &.
Igualdade: ==, !=.
Comparação e operadores de tipo: <, <=, >, >=, is, as.
Soma e subtração: +, -.
Multiplicação, divisão e resto: *, /, %.
Potência: **.
Use parênteses quando quiser deixar a intenção explícita:

int resultado = (2 + 3) * 4;
10. Conversão e verificação de tipos
A sintaxe as para conversão e is para verificação de tipo é reconhecida pelo parser:

// Sintaxe prevista para a linguagem:
// float medida = numero as float;
// if (valor is int) { ... }
Atenção: os operadores as e is ainda não são gerados pelo backend 0.1. Não os use em programas que precisam compilar nesta versão.

Conversões implícitas e regras completas de compatibilidade de tipos ainda serão especificadas. Prefira declarar explicitamente o tipo das variáveis e manter operações entre tipos compatíveis.

11. Condições
11.1. if e else
func main() -> int {
    int vida = 75;

    if (vida > 0) {
        print("O personagem está vivo");
    } else {
        print("O personagem foi derrotado");
    }

    return 0;
}
11.2. else if
func classificarVida(int vida) -> void {
    if (vida > 75) {
        print("Saudável");
    } else if (vida > 30) {
        print("Ferido");
    } else if (vida > 0) {
        print("Crítico");
    } else {
        print("Derrotado");
    }
}
Blocos de condição usam {}. O parser também permite instruções únicas sem chaves, mas o uso de chaves é recomendado para facilitar a leitura.

12. Laços de repetição
12.1. while
O while repete o bloco enquanto sua condição for verdadeira:

func main() -> int {
    int contador = 0;

    while (contador < 5) {
        print("Contador: {contador}");
        contador++;
    }

    return 0;
}
12.2. for tradicional
O for possui inicialização, condição e incremento:

func main() -> int {
    for (int i = 0; i < 5; i++) {
        print("Iteração: {i}");
    }

    return 0;
}
A forma geral é:

for (inicialização; condição; incremento) {
    // instruções
}
12.3. break
break encerra o laço mais interno:

for (int i = 0; i < 10; i++) {
    if (i == 5) {
        break;
    }
    print(i);
}
12.4. continue
continue pula para a próxima iteração:

for (int i = 0; i < 5; i++) {
    if (i == 2) {
        continue;
    }
    print(i);
}
Ainda não disponível no backend: for (T item in colecao) e loop {} são ideias/sintaxes em desenvolvimento, não formas de repetição compiláveis na versão 0.1.

13. Funções
13.1. Declaração
A forma geral é:

func nomeDaFuncao(Tipo parametro) -> TipoRetorno {
    // instruções
    return valor;
}
Exemplo:

func somar(int a, int b) -> int {
    return a + b;
}

func main() -> int {
    int total = somar(12, 8);
    print("Total: {total}");
    return 0;
}
13.2. Funções sem retorno
Use void:

func mostrarMensagem(string texto) -> void {
    print(texto);
}
13.3. Parâmetros tipados
func calcularDano(int ataque, float multiplicador) -> float {
    return ataque * multiplicador;
}
Os parâmetros são declarados com o tipo antes do nome.

13.4. Retorno antecipado
func positivo(int valor) -> bool {
    if (valor <= 0) {
        return false;
    }

    return true;
}
13.5. Recursividade
func fatorial(int n) -> int {
    if (n <= 1) {
        return 1;
    }

    return n * fatorial(n - 1);
}
13.6. Escopo
Variáveis declaradas dentro de uma função ou bloco pertencem àquele escopo. Evite depender de variáveis fora do bloco onde foram declaradas.

Limites atuais: funções globais com parâmetros tipados são compiladas. Sobrecarga de funções, funções como valores e closures ainda não estão disponíveis no backend 0.1.

14. Structs
Structs agrupam campos relacionados em um tipo. Na Lume, structs seguem semântica de valor.

14.1. Declaração
struct Vector2 {
    float x;
    float y;
}
14.2. Construção por valor
Use new Tipo { ... } para construir uma struct. Nesta versão, new não aloca no heap: ele produz um valor da struct.

func main() -> int {
    Vector2 pos = new Vector2 {
        x: 3.0,
        y: 4.0
    };

    print("X: {pos.x}");
    print("Y: {pos.y}");

    return 0;
}
14.3. Acesso a campos
Use .:

pos.x = 10.0;
pos.y = 20.0;
14.4. Passar structs para funções
O backend 0.1 suporta parâmetros de struct por valor:

struct Player {
    int health;
    int score;
}

func showStatus(Player player) -> void {
    print("Vida: {player.health}");
    print("Pontos: {player.score}");
}

func main() -> int {
    Player hero = new Player {
        health: 100,
        score: 0
    };

    showStatus(hero);
    return 0;
}
14.5. Limites de structs na versão 0.1
Campos simples são suportados.
Construção por valor é suportada.
Acesso e alteração de campos são suportados.
Métodos dentro de structs ainda não são gerados pelo backend.
Inicialização de structs com métodos, herança ou recursos genéricos ainda não está disponível.
A impressão automática de uma struct inteira não existe; imprima seus campos individualmente.
15. Enums
Enums representam um conjunto fixo de variantes nomeadas.

15.1. Declaração
enum GameState {
    Menu,
    Playing,
    Paused,
    GameOver
}
15.2. Uso
func main() -> int {
    GameState state = GameState.Playing;

    if (state == GameState.Playing) {
        print("O jogo está em andamento");
    }

    return 0;
}
Na implementação 0.1, enums simples são representados por constantes inteiras no backend. Enums com dados/payload ainda não são suportados.

16. Arrays de tamanho fixo
O modelo sem heap da Lume favorece arrays cujo tamanho é conhecido na declaração.

16.1. Declarar um array
int[5] pontuacoes;
O array possui cinco posições, indexadas de 0 até 4. O backend 0.1 inicializa esse armazenamento com zeros.

16.2. Acessar e alterar posições
func main() -> int {
    int[3] valores;

    valores[0] = 10;
    valores[1] = 20;
    valores[2] = 30;

    print("Primeiro: {valores[0]}");
    print("Último: {valores[2]}");

    return 0;
}
16.3. Percorrer um array
Como for-in ainda não está disponível, use um for tradicional:

func main() -> int {
    int[4] valores;
    valores[0] = 5;
    valores[1] = 10;
    valores[2] = 15;
    valores[3] = 20;

    for (int i = 0; i < 4; i++) {
        print("Posição {i}: {valores[i]}");
    }

    return 0;
}
16.4. Índices e limites
Os índices começam em zero. O backend atual gera acesso de array semelhante ao C e ainda não insere verificação automática de limites. O programador deve garantir que o índice esteja dentro do intervalo válido.

16.5. Arrays dinâmicos e literais
O parser reconhece algumas formas de array dinâmico e literais de array, mas o backend 0.1 não implementa armazenamento proprietário dinâmico nem geração de literal [ ... ]. Para código que precisa compilar, use T[N] e inicialize os elementos individualmente.

17. Strings, print e interpolação
17.1. print
print recebe exatamente um argumento e termina a linha:

print("Olá!");
print(123);
17.2. write
write escreve sem adicionar uma nova linha:

write("Carregando...");
write("feito");
17.3. println
println é um alias de saída com quebra de linha:

println("Fim do programa");
17.4. Interpolação de variáveis
Inclua uma expressão simples entre {}:

func main() -> int {
    string nome = "Lume";
    int versao = 1;

    print("Linguagem: {nome}");
    print("Versão: 0.{versao}");

    return 0;
}
17.5. Interpolação de expressões
int vida = 100;
int dano = 25;

print("Vida restante: {vida - dano}");
17.6. Chaves literais
Use {{ e }} para imprimir chaves:

print("JSON: {{\"vida\": 100}}");
Saída:

JSON: {"vida": 100}
17.7. Tipos imprimíveis
O backend sabe formatar valores escalares como strings, booleanos, números e caracteres. Structs não possuem formatação automática.

Limites atuais: print, println e write aceitam exatamente um argumento por chamada. Interpolação é implementada para strings literais, com expressões simples entre chaves; não é um mecanismo geral de construção de strings.

18. Modelo de memória: sem heap
A regra fundamental do design atual da Lume é: a linguagem não possui heap.

Os dados devem possuir armazenamento conhecido em pilha ou memória estática. A linguagem não deve realizar alocação dinâmica implícita de memória.

18.1. Structs por valor
Uma struct é armazenada como valor. A construção abaixo não chama malloc nem cria um objeto de heap:

Vector2 pos = new Vector2 {
    x: 10.0,
    y: 20.0
};
Nesse contexto, new indica construção de valor, não alocação dinâmica.

18.2. Arrays com tamanho definido
int[32] buffer;
O tamanho é conhecido e o armazenamento é reservado como parte do escopo/local de armazenamento correspondente.

18.3. Alocação dinâmica proibida
O compilador 0.1 rejeita operações como alloc, free, malloc, calloc e realloc.

// Não permitido na Lume:
// ptr<int> memoria = alloc<int>();
// free(memoria);
18.4. Sem ARC e sem garbage collector
Como o modelo não possui heap, a Lume 0.1 não utiliza ARC nem garbage collector para objetos da linguagem.

A ausência de heap é uma regra do modelo de memória da linguagem. Ela não significa que o sistema operacional, a biblioteca C ou as ferramentas internas nunca usem memória dinâmica internamente. O compromisso é que o código Lume e o backend gerado não introduzam alocação dinâmica de heap como parte da semântica dos programas Lume.

19. Erros e diagnóstico
O compilador reporta erros de lexer, parser e backend. As mensagens incluem a descrição do problema e, quando disponível, linha e coluna.

Exemplo de erro de sintaxe:

Erro: 4:17: Esperado ';' após declaração
Exemplo de uso inválido de let:

func main() -> int {
    let vida = 100;
    vida = 50;
    return 0;
}
O compilador deve rejeitar a reatribuição porque let é imutável.

Exemplo de tentativa de alocação dinâmica:

func main() -> int {
    unsafe {
        ptr<int> p = alloc<int>();
    }
    return 0;
}
Essa operação é rejeitada porque a Lume não possui heap. O bloco unsafe não libera acesso à alocação dinâmica.

20. Comandos da ferramenta lm
Comando	Descrição
lm --version	Mostra a versão instalada
lm	Mostra a ajuda
lm tokens arquivo.lm	Exibe os tokens produzidos pelo lexer
lm ast arquivo.lm	Exibe a árvore sintática (AST)
lm check arquivo.lm	Faz a análise disponível sem gerar executável
lm build arquivo.lm	Compila o arquivo
lm run arquivo.lm	Compila e executa o programa
lm build arquivo.lm --release	Compila com otimização de release
lm build arquivo.lm --debug	Compila para depuração
lm clean	Remove a pasta build do diretório atual
20.1. tokens
Use para entender como o lexer separa o código:

lm tokens main.lm
20.2. ast
Use para visualizar a estrutura sintática reconhecida pelo parser:

lm ast main.lm
20.3. check
lm check main.lm
O comando executa a validação implementada. Como a análise semântica ainda é parcial, um check bem-sucedido não garante que todos os recursos da linguagem estejam implementados ou que todo programa vá compilar.

20.4. build
lm build main.lm
O resultado é salvo na pasta build ao lado do arquivo-fonte.

20.5. run
lm run main.lm
O comando compila e inicia o executável produzido.

21. Exemplos completos
Os exemplos abaixo utilizam recursos suportados pelo compilador 0.1.

21.1. Calculadora simples
func somar(int a, int b) -> int {
    return a + b;
}

func subtrair(int a, int b) -> int {
    return a - b;
}

func multiplicar(int a, int b) -> int {
    return a * b;
}

func main() -> int {
    int x = 20;
    int y = 5;

    print("Soma: {somar(x, y)}");
    print("Subtração: {subtrair(x, y)}");
    print("Multiplicação: {multiplicar(x, y)}");

    return 0;
}
21.2. Sistema simples de vida
struct Player {
    string name;
    int health;
    int maxHealth;
}

func damage(Player player, int amount) -> Player {
    player.health -= amount;

    if (player.health < 0) {
        player.health = 0;
    }

    return player;
}

func main() -> int {
    Player hero = new Player {
        name: "Explorador",
        health: 100,
        maxHealth: 100
    };

    hero = damage(hero, 25);

    print("Personagem: {hero.name}");
    print("Vida: {hero.health}/{hero.maxHealth}");

    return 0;
}
21.3. Tabuada
func main() -> int {
    int numero = 7;

    for (int i = 1; i <= 10; i++) {
        print("{numero} x {i} = {numero * i}");
    }

    return 0;
}
21.4. Array de pontuações
func main() -> int {
    int[5] scores;

    scores[0] = 120;
    scores[1] = 90;
    scores[2] = 250;
    scores[3] = 175;
    scores[4] = 80;

    int total = 0;

    for (int i = 0; i < 5; i++) {
        total += scores[i];
    }

    print("Pontuação total: {total}");
    print("Média: {total / 5}");

    return 0;
}
21.5. Enum para estado do jogo
enum GameState {
    Menu,
    Playing,
    Paused,
    GameOver
}

func main() -> int {
    GameState state = GameState.Playing;

    if (state == GameState.Menu) {
        print("Menu principal");
    } else if (state == GameState.Playing) {
        print("Partida em andamento");
    } else if (state == GameState.Paused) {
        print("Partida pausada");
    } else {
        print("Fim de jogo");
    }

    return 0;
}
21.6. Jogo de combate automático
struct Hero {
    string name;
    int hp;
    int attack;
}

struct Enemy {
    string name;
    int hp;
    int damage;
}

func battle(Hero hero, Enemy enemy) -> Hero {
    int turn = 1;

    while (hero.hp > 0 && enemy.hp > 0) {
        enemy.hp -= hero.attack;

        if (enemy.hp < 0) {
            enemy.hp = 0;
        }

        print("Turno {turn}: {hero.name} atacou {enemy.name}");
        print("Vida do inimigo: {enemy.hp}");

        if (enemy.hp > 0) {
            hero.hp -= enemy.damage;
            if (hero.hp < 0) {
                hero.hp = 0;
            }
            print("Vida do herói: {hero.hp}");
        }

        turn++;
    }

    if (hero.hp > 0) {
        print("Vitória!");
    } else {
        print("Derrota!");
    }

    return hero;
}

func main() -> int {
    Hero hero = new Hero {
        name: "Lume Knight",
        hp: 100,
        attack: 20
    };

    Enemy slime = new Enemy {
        name: "Slime",
        hp: 55,
        damage: 8
    };

    hero = battle(hero, slime);
    print("Vida final: {hero.hp}");

    return 0;
}
22. Recursos reconhecidos, mas ainda não compilados
A linguagem está sendo construída em etapas. O fato de o lexer ou parser reconhecer uma palavra-chave ou forma sintática não significa que o backend já consiga gerar código executável para ela.

Recurso	Estado na versão 0.1
Funções globais tipadas	Implementado
Tipos escalares listados	Implementado no backend inicial
let, var e const locais	Implementado com inferência simples
Operações aritméticas e lógicas	Implementado no subconjunto do backend
if e else	Implementado
while e for tradicional	Implementado
break e continue	Implementado
print, write, println	Implementado com um argumento
Interpolação simples	Implementado
Structs sem métodos	Implementado
Enums simples	Implementado como constantes inteiras
Arrays de tamanho fixo	Implementado
Classes	Sintaxe reconhecida; backend pendente
Interfaces e load	Sintaxe reconhecida; backend pendente
Métodos de structs/classes	Backend pendente
Sobrecarga de operadores	Sintaxe reconhecida; backend pendente
match	Sintaxe reconhecida; backend pendente
any	Sintaxe reconhecida; backend pendente
Inicialização com null	Semântica pendente
as e is	Sintaxe reconhecida; geração pendente
Generics	Sintaxe reconhecida; backend pendente
Arrays dinâmicos, slices e coleções	Backend pendente
for-in e loop	Backend pendente
Closures e lambdas	Backend pendente
async / await	Backend pendente
Threads e sincronização	Backend pendente
Módulos com import	Parser reconhece; ligação pendente
extern e FFI	Backend pendente
Ponteiros e referências utilizáveis	Backend pendente
Macros e reflection	Planejado
Biblioteca gráfica	Planejado
23. Limitações conhecidas da versão 0.1
O compilador processa um arquivo .lm por vez.
Um executável precisa de func main() -> int.
A análise semântica e a verificação de tipos ainda são parciais.
Arrays proprietários precisam de tamanho fixo.
Acesso a índices ainda não recebe verificação automática de limites no backend.
Literais de array [ ... ] ainda não são gerados pelo backend.
Structs com métodos ainda não são compiladas.
Classes e interfaces ainda não são compiladas.
match ainda não gera código.
null, any, as, is e await ainda não possuem geração completa.
Módulos e importações ainda não são ligados.
O backend utiliza C11 intermediário e um driver C para gerar executáveis.
O modelo da linguagem não possui heap; alocação dinâmica é rejeitada.
Essas limitações são intencionais no protótipo inicial e serão reduzidas conforme o compilador evoluir.

24. Próximos passos
O desenvolvimento da Lume poderá seguir esta sequência:

Formalizar a gramática e as regras de tipos.
Completar a análise semântica e as mensagens de erro.
Implementar inicialização, inferência e conversões com regras precisas.
Expandir structs, enums e arrays sem introduzir heap.
Implementar classes e interfaces conforme o modelo de memória sem heap.
Definir e implementar generics.
Criar biblioteca padrão.
Adicionar runtime gráfico e ferramentas visuais.
Evoluir o backend para IR própria e LLVM.
Adicionar debugger, formatter, documentação gerada e gerenciador de pacotes.
Licença e contribuições
A licença oficial da Lume ainda precisa ser definida pelo responsável pelo projeto. Até essa decisão, não presuma que o código possa ser redistribuído ou utilizado sob uma licença open source específica.

Sugestões, exemplos, relatos de bugs e propostas de sintaxe podem ser registrados no repositório do projeto.

Lume 0.1 — documentação do protótipo inicial.
A linguagem está em desenvolvimento. Consulte sempre a tabela de recursos implementados antes de usar uma construção nova em um projeto.


