# Sistema CRUD de Produtos (Python)

Programa de terminal em Python para cadastrar, listar, atualizar e remover produtos, com relatório de estoque. Trabalho final da disciplina de **Programação I** (UNIFSA), feito em dupla.

## Funcionalidades

- **Cadastrar produto:** pede nome, preço e quantidade em estoque, com validação das entradas (nome não vazio, preço e quantidade não negativos e numéricos)
- **Listar produtos:** mostra todos os produtos cadastrados
- **Atualizar produto:** altera nome, preço e/ou estoque (campo vazio mantém o valor atual)
- **Remover produto:** exclui um produto da lista
- **Gerar relatório:** mostra a quantidade de produtos, o total de itens em estoque e o valor total do estoque
- **Sair:** encerra o programa

## Como os dados são guardados

Os produtos ficam em memória, em uma lista de dicionários. Os dados **não são salvos em arquivo**: ao fechar o programa, a lista é perdida.

```python
{"nome": "Caneta", "preco": 1.50, "estoque": 100}
```

## Como executar

Pré-requisito: Python 3 instalado.

```bash
python sistema.py
```

Digite o número da opção desejada no menu e pressione Enter.

## Exemplo de uso

```
=== Sistema de Produtos ===
1. Cadastrar produto
2. Listar produtos
3. Atualizar produto
4. Remover produto
5. Gerar relatório
6. Sair
Escolha uma opção: 1

==== Cadastrar Produto ====
Nome do produto: Caneta
Preço do produto: R$ 1.50
Quantidade em estoque: 100
Produto 'Caneta' cadastrado com sucesso!
```

## Tecnologias

- Python 3 (sem bibliotecas externas)

## Integrantes

| Nome |
|---|
| João Victor da Cunha Oliveira |
| Luiz Eduardo Rios |
