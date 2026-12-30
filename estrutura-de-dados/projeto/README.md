# Sistema de Gerenciamento de Produtos e Estoque

## Sobre o Projeto

Projeto desenvolvido durante a disciplina de **Estrutura de Dados I**, utilizando a linguagem C, com o objetivo de implementar um sistema de gerenciamento de produtos, filiais e estoques.

O sistema simula um processo de compras, permitindo consultar produtos, adicionar e remover itens de um carrinho, verificar a disponibilidade de estoque em diferentes filiais e finalizar compras de acordo com as quantidades disponíveis.

O desenvolvimento foi realizado em equipe, com foco na aplicação prática de estruturas de dados dinâmicas e manipulação de listas encadeadas.

## Funcionalidades

- **Consulta de produtos:** pesquisa de produtos por código ou nome, incluindo busca parcial.
- **Gerenciamento do carrinho:** adição e remoção de produtos, atualização das quantidades e cálculo do valor total da compra.
- **Consulta de estoque:** verificação da disponibilidade dos produtos em cada filial.
- **Identificação de faltas:** apresentação dos produtos e das quantidades indisponíveis em cada filial.
- **Ajuste automático do carrinho:** adequação das quantidades solicitadas conforme a disponibilidade de estoque da filial selecionada.
- **Finalização de compras:** atualização do estoque da filial após a conclusão da compra.
- **Geração de relatórios:** exibição das informações de estoque e exportação dos dados atualizados para um arquivo `.txt`.

## Estruturas de Dados Utilizadas

O projeto utiliza principalmente **listas simplesmente encadeadas**, implementadas por meio de estruturas (`struct`) e ponteiros.

As principais estruturas são:

- `Produto`: armazena código, descrição e preço dos produtos.
- `Filial`: armazena o identificador, nome e lista de estoque de cada filial.
- `ItemEstoque`: registra o código do produto e sua quantidade disponível em determinada filial.
- `Carrinho`: mantém os itens selecionados pelo cliente e o valor total da compra.
- `ItemCarrinho`: armazena o código, a quantidade e o preço unitário de cada produto no carrinho.

Também são aplicados conceitos de alocação dinâmica de memória (`malloc` e `free`), manipulação de arquivos e organização do código por funções.

## Arquivos de Dados

Na implementação original, o sistema utilizava arquivos de texto para carregar as informações iniciais:

| Arquivo | Descrição |
|---|---|
| `produtos_v2.txt` | Cadastro de produtos e seus respectivos preços. |
| `filiais_v2.txt` | Cadastro das filiais. |
| `estoques_v2.txt` | Quantidades disponíveis de cada produto por filial. |

O sistema também possui uma funcionalidade de geração do arquivo `estoques_atualizado.txt`, contendo as informações atualizadas dos estoques.

## Tecnologias e Conceitos

- Linguagem C
- Estruturas (`struct`)
- Listas simplesmente encadeadas
- Ponteiros
- Alocação dinâmica de memória
- Manipulação de arquivos (File I/O)
- Busca, inserção e remoção de elementos
- Gerenciamento de memória

## Observações

Este repositório contém o arquivo principal (`projeto_ed.c`) desenvolvido durante o projeto acadêmico.

Os arquivos auxiliares utilizados na organização original do projeto, assim como os arquivos de dados, não estão mais disponíveis. Dessa forma, o código-fonte principal foi preservado, mas a execução completa do sistema depende da recuperação ou recriação desses arquivos e dados.

## Autores

- Bárbara Amaral
- Brenno Marques
- Otávio Ribeiro

---

*Projeto acadêmico desenvolvido para a disciplina de Estrutura de Dados I.*
