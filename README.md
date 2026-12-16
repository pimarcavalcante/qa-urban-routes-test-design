# Urban Routes: Design de Testes

Projeto de design de testes do formulário **"Adicionar carteira de motorista"** do Urban Routes (funcionalidade de compartilhamento de carro), desenvolvido durante o bootcamp de QA da TripleTen.

## Objetivo

Aplicar técnicas de design de teste (classes de equivalência e análise de valores-limite) a partir dos requisitos e escrever casos de teste com valores específicos.

## Escopo

Campos analisados: **Nome**, **Sobrenome** e **Data de nascimento**.

| Entregável | Conteúdo |
|---|---|
| Classes de equivalência e valores-limite | 38 classes: 13 para Nome, 13 para Sobrenome e 12 para Data de nascimento |
| Casos de teste | 17 casos para o campo "Nome", com pré-condição, etapas e resultado esperado |

> Este projeto cobre apenas o design e a documentação dos testes. Os casos não foram executados, e por isso não há resultados nem bugs registrados.

## Exemplos de classes e valores-limite

**Nome e Sobrenome (2 a 14 caracteres)**
- Classe válida: de 2 a 14 caracteres. Valores de teste nos limites: 1, 2, 3, 13, 14, 15 e 16 caracteres
- Classes inválidas: menos de 2 caracteres, mais de 14 caracteres, campo vazio, letras não latinas, números, alfanumérico, caractere especial e hífen
- Casos de comportamento: espaço no início, no meio e no fim do texto

**Data de nascimento**
- Dia (01 a 31, conforme o mês): limites testados em ano bissexto e não bissexto e em meses de 30 e 31 dias (por exemplo 00, 01, 02, 28, 29, 30, 31 e 32)
- Mês (01 a 12): 00, 01, 02, 11, 12 e 13
- Ano (1880 a 2006): 1879, 1880, 1881, 2005, 2006 e 2007
- Formato: letras, caracteres especiais, hífen, espaços e campo vazio

## Exemplo de caso de teste

| Campo | Conteúdo |
|---|---|
| Nome | O campo "Nome" não deve aceitar nomes com 15 caracteres |
| Pré-condição | O formulário para solicitar um serviço de compartilhamento de carro está aberto |
| Etapas | 1. Clicar em "Adicionar carteira de motorista". 2. Preencher o campo "Nome" com "Tarsilaaaaaaaaa" (15 caracteres). 3. Remover o foco do campo |
| Resultado esperado | Mensagem de erro "Insira o nome correto" |

## Técnicas e Ferramentas

- **Técnicas de design de teste:** classes de equivalência, análise de valores-limite, testes positivos e negativos
- **Documentação:** Google Sheets
- **Referência:** requisitos do compartilhamento de carro do Urban Routes

## Conteúdo do Repositório

- `Urban_Routes_Design_de_Teste.xlsx`: classes de equivalência e casos de teste (2 abas)

## O que aprendi

- Decompor requisitos de campos de formulário em classes de equivalência
- Definir valores-limite e escolher valores de teste para cada classe
- Planejar testes negativos (formatos e caracteres inválidos)
- Escrever casos de teste claros, com pré-condição, etapas e resultado esperado

## Melhorias Possíveis

- Escrever os casos de teste dos campos "Sobrenome" e "Data de nascimento"
- Executar os casos de teste e registrar os resultados
- Automatizar as validações de campo
