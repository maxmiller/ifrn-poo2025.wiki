
# Lista de Atividades 01 - Programação Orientada a Objetos em Python

## Parte 1: Questões (50)

1. **(Discursiva)** Explique a diferença entre uma classe e um objeto em Python.
2. **(Objetiva)** Qual das alternativas representa corretamente a definição de uma classe em Python?
   - a) def Classe:
   - b) class Classe():
   - c) Classe class():
   - d) new class Classe
3. **(Código)** Crie uma classe chamada "Carro" com os atributos marca, modelo e ano.
4. **(Discursiva)** O que é um método de instância? Dê um exemplo.
5. **(Código)** Implemente um método chamado "ligar" para a classe Carro que imprime "Carro ligado".
6. **(Objetiva)** Qual é a função do método `__init__` em uma classe?
   - a) Finalizar o objeto
   - b) Ligar o método
   - c) Inicializar os atributos
   - d) Nenhuma das anteriores
7. **(Discursiva)** Explique o que significa o conceito de "estado" de um objeto.
8. **(Discursiva)** Explique o que representa o "comportamento" de um objeto.
9. **(Código)** Crie uma classe chamada "Pessoa" com os atributos nome e idade e um método que diz "Olá, eu sou {nome}".
10. **(Corrigir código)** Corrija o código abaixo:
    ```python
    class Animal:
        def _init_(self, nome):
            nome = self.nome
    ```
11. **(Discursiva)** Defina os conceitos de abstração e encapsulamento.
12. **(Código)** Implemente uma classe com um atributo privado e um método que retorna esse atributo.
13. **(Objetiva)** Em Python, como definimos um atributo privado?
   - a) Com uma barra (/) antes do nome
   - b) Com dois underscores (__)
   - c) Com um cifrão ($)
   - d) Com aspas
14. **(Código)** Crie uma classe que representa uma ContaBancaria com um saldo privado e métodos `depositar` e `sacar`.
15. **(Saída do código)** Qual a saída do seguinte código?
    ```python
    class Teste:
        def __init__(self):
            self.valor = 10

        def mostrar(self):
            print(self.valor * 2)

    t = Teste()
    t.mostrar()
    ```
16. **(Discursiva)** O que são propriedades (properties) em Python? Para que servem?
17. **(Código)** Implemente uma propriedade chamada "idade" que retorna o valor de um atributo privado na classe Pessoa.
18. **(Objetiva)** Como declaramos uma property em Python?
   - a) def idade(self):
   - b) @property
   - c) def idade():
   - d) property(self)
19. **(Código)** Implemente a herança entre as classes `Animal` (superclasse) e `Cachorro` (subclasse).
20. **(Discursiva)** Explique o que é herança e como ela é aplicada em Python.
21. **(Código)** Reescreva um método da superclasse na subclasse (polimorfismo).
22. **(Saída do código)** Qual o resultado abaixo?
    ```python
    class A:
        def falar(self):
            print("Classe A")

    class B(A):
        def falar(self):
            print("Classe B")

    b = B()
    b.falar()
    ```
23. **(Objetiva)** O que é polimorfismo?
   - a) Um tipo de classe
   - b) Uma forma de esconder atributos
   - c) A capacidade de um objeto se comportar de diferentes formas
   - d) Um método especial do Python
24. **(Código)** Crie um exemplo onde dois objetos de classes diferentes implementam o mesmo método com comportamentos diferentes.
25. **(Discursiva)** Explique o que significa dizer que Python tem tipagem dinâmica.
26. **(Objetiva)** Qual dessas sentenças é verdadeira sobre a tipagem em Python?
   - a) Python é fracamente tipado
   - b) Python não exige declaração de tipos
   - c) Python tem tipagem estática
   - d) Python não possui tipos
27. **(Código)** Crie uma classe que aceite qualquer tipo de dado como atributo e mostre o tipo dele.
28. **(Saída do código)** Qual a saída abaixo?
    ```python
    class Coisa:
        def __init__(self, dado):
            self.dado = dado

        def mostrar_tipo(self):
            print(type(self.dado))

    x = Coisa(123.45)
    x.mostrar_tipo()
    ```
29. **(Discursiva)** O que são métodos de classe e métodos estáticos?
30. **(Código)** Crie um método de classe que retorna uma descrição genérica da classe.
31. **(Objetiva)** Como se declara um método de classe?
   - a) @classmethod
   - b) @static
   - c) def classmethod()
   - d) class static
32. **(Código)** Implemente um método estático que retorna sempre a mesma string "Utilidade geral".
33. **(Corrigir código)** Corrija o erro abaixo:
    ```python
    class Teste:
        @staticmethod
        def mostra():
            print(self.valor)
    ```
34. **(Discursiva)** Quando usar métodos estáticos em vez de métodos de instância?
35. **(Objetiva)** A função do decorador `@classmethod` é:
   - a) Criar instâncias
   - b) Acessar o self
   - c) Acessar a classe
   - d) Tornar público o atributo
36. **(Código)** Mostre um exemplo de identidade de objetos usando a função `id()`.
37. **(Discursiva)** Explique o conceito de identidade de um objeto.
38. **(Saída do código)** Qual o resultado?
    ```python
    x = [1, 2]
    y = x
    print(id(x) == id(y))
    ```
39. **(Código)** Crie uma classe com um contador de instâncias usando atributo de classe.
40. **(Objetiva)** Atributos de classe são:
   - a) Compartilhados entre instâncias
   - b) Exclusivos de objetos
   - c) Sempre privados
   - d) Não podem ser acessados
41. **(Corrigir código)** Corrija o seguinte:
    ```python
    class Exemplo:
        contador = 0

        def __init__(self):
            self.contador += 1
    ```
42. **(Discursiva)** O que acontece quando você modifica um atributo de classe por uma instância?
43. **(Código)** Implemente uma classe com um atributo de classe que armazena o número total de objetos criados.
44. **(Saída do código)** Qual o resultado?
    ```python
    class Contador:
        total = 0

        def __init__(self):
            Contador.total += 1

    c1 = Contador()
    c2 = Contador()
    print(Contador.total)
    ```
45. **(Objetiva)** O que acontece se você acessar um atributo de classe diretamente pela instância?
   - a) Retorna erro
   - b) Cria um atributo novo
   - c) Acessa o atributo normalmente
   - d) Não é permitido
46. **(Discursiva)** Como você diferencia um atributo de instância e um atributo de classe em Python?
47. **(Código)** Crie uma hierarquia de classes que represente `Veículo -> Carro -> Esportivo`.
48. **(Objetiva)** Herança múltipla é:
   - a) Impossível em Python
   - b) Permitida, mas não recomendada
   - c) Sempre usada
   - d) Exigida pelo interpretador
49. **(Código)** Dê um exemplo de herança múltipla em Python.
50. **(Discursiva)** Quais os cuidados ao usar herança múltipla em Python?