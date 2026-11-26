# Projeto Final - Sistema de Biblioteca
# Linguagem: Python 3

# Lista com os livros cadastrados inicialmente
livros = [
    {
        "codigo": 101,
        "titulo": "Dom Casmurro",
        "autor": "Machado de Assis",
        "ano": 1899,
        "disponivel": "Sim"
    },
    {
        "codigo": 102,
        "titulo": "O Pequeno Principe",
        "autor": "Antoine de Saint-Exupery",
        "ano": 1943,
        "disponivel": "Sim"
    },
    {
        "codigo": 103,
        "titulo": "Harry Potter",
        "autor": "J.K. Rowling",
        "ano": 1997,
        "disponivel": "Nao"
    }
]


# Funcao para exibir o menu
def exibir_menu():
    print("\n===== SISTEMA DE BIBLIOTECA =====")
    print("1 - Cadastrar livro")
    print("2 - Listar livros")
    print("3 - Buscar livro")
    print("4 - Remover livro")
    print("5 - Sair")


# Funcao para cadastrar um livro
def cadastrar(lista):
    print("\n--- CADASTRAR LIVRO ---")

    try:
        codigo = int(input("Digite o codigo do livro: "))

        # Verifica se o codigo ja existe
        for livro in lista:
            if livro["codigo"] == codigo:
                print("Esse codigo ja esta cadastrado!")
                return

        titulo = input("Digite o titulo: ").strip()
        autor = input("Digite o autor: ").strip()
        ano = int(input("Digite o ano de publicacao: "))

        if not titulo or not autor:
            print("Titulo e autor nao podem ficar vazios!")
            return

        if ano <= 0:
            print("Digite um ano valido!")
            return

        disponivel = input("O livro esta disponivel? (Sim/Nao): ").strip().capitalize()

        if disponivel not in ["Sim", "Nao"]:
            print("Digite apenas Sim ou Nao!")
            return

        novo_livro = {
            "codigo": codigo,
            "titulo": titulo,
            "autor": autor,
            "ano": ano,
            "disponivel": disponivel
        }

        lista.append(novo_livro)

        print("Livro cadastrado com sucesso!")

    except ValueError:
        print("Erro! Digite numeros validos nos campos numericos.")


# Funcao para listar todos os livros
def listar(lista):
    print("\n--- LISTA DE LIVROS ---")

    if len(lista) == 0:
        print("Nenhum livro cadastrado.")
        return

    for livro in lista:
        print("----------------------------")
        print("Codigo:", livro["codigo"])
        print("Titulo:", livro["titulo"])
        print("Autor:", livro["autor"])
        print("Ano:", livro["ano"])
        print("Disponivel:", livro["disponivel"])

    print("----------------------------")


# Funcao para buscar um livro usando busca sequencial
def buscar(lista):
    print("\n--- BUSCAR LIVRO ---")

    if len(lista) == 0:
        print("A biblioteca esta vazia.")
        return

    try:
        codigo = int(input("Digite o codigo do livro que deseja buscar: "))

        encontrado = False
        comparacoes = 0

        # Percorre a lista procurando o codigo
        for livro in lista:
            comparacoes += 1

            if livro["codigo"] == codigo:
                encontrado = True

                print("\nLivro encontrado!")
                print("Codigo:", livro["codigo"])
                print("Titulo:", livro["titulo"])
                print("Autor:", livro["autor"])
                print("Ano:", livro["ano"])
                print("Disponivel:", livro["disponivel"])

                break

        if encontrado == False:
            print("Livro nao encontrado!")

        print("Quantidade de comparacoes:", comparacoes)

    except ValueError:
        print("Digite um codigo numerico valido!")


# Funcao para remover um livro
def remover(lista):
    print("\n--- REMOVER LIVRO ---")

    if len(lista) == 0:
        print("Nao existem livros para remover.")
        return

    try:
        codigo = int(input("Digite o codigo do livro que deseja remover: "))

        for i in range(len(lista)):
            if lista[i]["codigo"] == codigo:
                livro_removido = lista.pop(i)

                print("Livro removido com sucesso!")
                print("Titulo removido:", livro_removido["titulo"])
                return

        print("Livro nao encontrado!")

    except ValueError:
        print("Digite um codigo numerico valido!")


# Programa principal
while True:
    exibir_menu()

    opcao = input("Escolha uma opcao: ")

    if opcao == "1":
        cadastrar(livros)

    elif opcao == "2":
        listar(livros)

    elif opcao == "3":
        buscar(livros)

    elif opcao == "4":
        remover(livros)

    elif opcao == "5":
        print("Obrigado por utilizar o sistema!")
        print("Programa encerrado.")
        break

    else:
        print("Opcao invalida! Escolha uma opcao de 1 a 5.")






        2. Explicação detalhada do código
Lista de dicionários
No começo do programa, criei uma lista chamada livros. Dentro dela ficam os dicionários, que representam cada livro cadastrado na biblioteca.

Cada livro possui cinco informações: código, título, autor, ano de publicação e disponibilidade.

Escolhi utilizar uma lista de dicionários porque fica mais fácil organizar as informações. Assim, cada livro tem sua própria ficha e podemos adicionar ou remover livros sem precisar criar várias listas diferentes.

Função exibir_menu()
Essa função serve para mostrar as opções disponíveis para o usuário.

O menu possui cinco opções: cadastrar, listar, buscar, remover e sair.

Utilizei uma função para deixar o código mais organizado e evitar ter que escrever o menu várias vezes.

Função cadastrar()
Essa função permite adicionar novos livros à biblioteca.

Primeiro, o programa pede as informações do livro, como código, título, autor e ano.

Depois, verifica se o código já está cadastrado, porque cada livro precisa ter um identificador único.

Também coloquei algumas validações para evitar que o usuário deixe campos importantes vazios ou digite letras em campos numéricos.

A parte mais importante é o comando append(), que adiciona o novo livro ao final da lista.

Função listar()
Essa função mostra todos os livros cadastrados.

Primeiro, o programa verifica se a lista está vazia. Se não houver nenhum livro, aparece uma mensagem avisando.

Caso existam livros, o comando for percorre a lista e mostra as informações de cada um.

Utilizei as chaves dos dicionários para acessar os dados, como o título, o autor e o ano.

Função buscar()
Essa é uma das partes mais importantes do projeto, porque utiliza o algoritmo de busca sequencial.

Primeiro, o programa pergunta qual é o código do livro que o usuário deseja encontrar.

Depois, utiliza um for para percorrer os livros um por um, comparando o código de cada livro com o código digitado.

A variável encontrado começa como False, porque o programa ainda não encontrou o livro.

Quando encontra o código correto, ela passa a ser True e o programa mostra todas as informações do livro.

Também utilizei o comando break para interromper a busca assim que o livro é encontrado.

Se o código não existir na lista, aparece a mensagem "Livro não encontrado".

Função remover()
Essa função permite excluir um livro da biblioteca.

O usuário informa o código do livro que deseja remover. Depois, o programa percorre a lista procurando esse código.

Quando encontra, utiliza o comando pop() para remover o livro da lista.

Escolhi o pop() porque ele permite remover um elemento pelo índice e também guardar as informações do livro removido.

Se o código não existir, o programa informa que o livro não foi encontrado.

Programa principal e while
No final do código, utilizei o while True para fazer o menu continuar aparecendo depois de cada operação.

As condições if e elif verificam qual opção o usuário escolheu e chamam a função correspondente.

Quando o usuário escolhe a opção 5, o comando break encerra a repetição e finaliza o programa.

3. Explicação para apresentar ao professor
Meu projeto é um sistema de biblioteca feito em Python. O objetivo dele é permitir que o usuário consiga cadastrar, listar, buscar e remover livros de uma maneira organizada.

Para armazenar os livros, utilizei uma lista de dicionários. Escolhi essa estrutura porque cada livro possui várias informações, como código, título, autor, ano de publicação e disponibilidade.

O programa começa com três livros já cadastrados para facilitar os testes e a demonstração.

Também dividi o código em funções para deixar tudo mais organizado. Tenho uma função para mostrar o menu, outra para cadastrar, uma para listar, uma para buscar e outra para remover os livros.

Na parte da busca, utilizei a busca sequencial. Ela funciona percorrendo a lista de livros e comparando o código de cada um com o código que o usuário digitou. Se encontrar, mostra as informações. Se não encontrar, aparece uma mensagem avisando.

Para remover os livros, utilizei o comando pop(), que remove um elemento da lista através do seu índice.

Também utilizei o while True para fazer o menu aparecer novamente depois de cada operação. Ele só termina quando o usuário escolhe a opção de sair.

Por fim, coloquei algumas validações para evitar erros, como digitar letras em campos que precisam de números.

Com esse projeto, consegui aplicar na prática os conteúdos que aprendemos durante o bimestre, principalmente listas, dicionários, funções, laços de repetição e algoritmos de busca.

4. Perguntas que o professor pode fazer
1. Por que você utilizou uma lista de dicionários?

Porque cada livro possui várias informações. O dicionário organiza essas informações em chaves, enquanto a lista permite armazenar vários livros juntos.

2. O que é o append()?

É um comando do Python utilizado para adicionar um novo elemento ao final de uma lista.

3. Como funciona a busca sequencial?

Ela percorre a lista do começo ao fim, verificando cada elemento até encontrar o que está procurando ou terminar a lista.

4. O que acontece quando o livro não é encontrado?

A variável encontrado continua como False, e o programa mostra uma mensagem avisando que o livro não foi encontrado.

5. Para que serve o break?

Serve para interromper um laço de repetição. Na busca, é utilizado quando o livro já foi encontrado.

6. Qual a diferença entre pop() e remove()?

O pop() remove um elemento pelo índice, enquanto o remove() remove um elemento pelo seu valor.

7. Para que serve o while True?

Para manter o menu funcionando continuamente até o usuário escolher sair.

8. Por que você utilizou funções?

Para dividir o programa em partes menores, deixando o código mais organizado e fácil de entender.

9. O que significa len(lista)?

É um comando que informa quantos elementos existem dentro da lista.

10. O que aconteceria se você tentasse acessar um índice que não existe?

O Python apresentaria um erro chamado IndexError, porque aquela posição não existe na lista.

11. Por que você utilizou o código como identificador?

Porque cada livro precisa ter um código diferente para que o sistema consiga encontrar e remover o livro correto.

12. Quantas comparações a busca pode fazer?

No pior caso, pode comparar todos os livros da lista, principalmente quando o livro está no final ou não existe.

5. Roteiro para a demonstração prática
Digite 2 para mostrar os três livros cadastrados.

Digite 1 para cadastrar um livro novo.

Utilize o código 104, título A Culpa é das Estrelas, autor John Green, ano 2012 e disponibilidade Sim.

Digite 3 e procure o código 104 para mostrar que a busca funciona.

Digite 3 novamente e procure o código 999 para mostrar o caso em que o livro não existe.

Digite 4 e remova o livro de código 104.

Digite 5 para encerrar o programa
