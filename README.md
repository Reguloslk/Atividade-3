# Atividade-3
# Sistema de Controle de Notas

## Objetivo

Este projeto foi desenvolvido em Python para registrar notas de alunos, validar os dados informados e gerar um relatório simples com média e situação do aluno.

## Estrutura do Projeto

```text
controle-notas/
│
├── main.py
├── validacoes.py
├── relatorio.py
├── README.md
└── requirements.txt
```

## Arquivo: validacoes.py

```python
def validar_nota(nota):
    return 0 <= nota <= 10

def validar_nome(nome):
    return len(nome.strip()) > 0
```

## Arquivo: relatorio.py

```python
def calcular_media(n1, n2):
    return (n1 + n2) / 2

def situacao(media):
    if media >= 6:
        return "Aprovado"
    return "Reprovado"
```

## Arquivo: main.py

```python
from validacoes import validar_nota, validar_nome
from relatorio import calcular_media, situacao

try:
    nome = input("Nome do aluno: ")

    if not validar_nome(nome):
        print("Nome inválido.")
        exit()

    nota1 = float(input("Nota 1: "))
    nota2 = float(input("Nota 2: "))

    if not validar_nota(nota1) or not validar_nota(nota2):
        print("As notas devem estar entre 0 e 10.")
        exit()

    media = calcular_media(nota1, nota2)

    print("\nRelatório")
    print("Aluno:", nome)
    print("Média:", media)
    print("Situação:", situacao(media))

except ValueError:
    print("Digite apenas números válidos para as notas.")
```

## Requisitos

* Python 3.10 ou superior

## Como Executar

```bash
python main.py
```

## Exemplo de Uso

```text
Nome do aluno: João
Nota 1: 8
Nota 2: 7

Relatório
Aluno: João
Média: 7.5
Situação: Aprovado
```

## Autor

Artur Gabriel
