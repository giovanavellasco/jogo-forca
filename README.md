# 🎮 Jogo da Forca

Um jogo da forca implementado em C, desenvolvido como projeto de aprendizado no curso da Alura.

## 📋 Sobre o Projeto

Esse é um jogo interativo de forca onde o computador escolhe uma palavra aleatória de um banco de dados e você tenta adivinhar qual é, letra por letra. Acerte todas as letras antes de ser enforcado!

### Regras do Jogo
- 5 erros e você é enforcado 😅
- Você ganha quando descobre todas as letras da palavra
- As palavras são frutas e você pode adicionar novas palavras durante o jogo
- Tudo em português!

## 🎯 Funcionalidades

✅ Escolha aleatória de palavras do banco de dados  
✅ Visualização animada da forca  
✅ Contador de chutes dados  
✅ Sistema de palavras ocultas (com _ )  
✅ Possibilidade de adicionar novas palavras ao jogo  
✅ Mensagens de vitória e derrota (com ASCII art!)  

## 🛠️ Tecnologia

- **Linguagem**: C

## 📁 Estrutura do Projeto

```
forca/
├── forca.c              # Implementação principal do jogo
├── forca.h              # Definições e declarações
├── palavras.txt         # Banco de dados com as palavras
└── README.md            # Este arquivo
```

## 🎮 Como Jogar

1. Execute o programa
2. Uma palavra será selecionada aleatoriamente
3. Digite uma letra (maiúscula) a cada rodada
4. O jogo mostrará a forca e as letras já descobertas
5. Continue até ganhar ou ser enforcado!

### Exemplo de Sessão:
```
/****************/
/ Jogo de Forca */
/****************/

  _______       
 |/      |      
 |              
 |              
 |              
 |              
 |              
_|___           

Você já deu 0 chutes
_ _ _ _ _ _ 

Qual letra? A
```

## 📝 Funcionalidades do Código

| Função | Descrição |
|--------|-----------|
| `chuteserrados()` | Calcula quantos chutes errados foram dados |
| `enforcou()` | Verifica se o jogador foi enforcado (5+ erros) |
| `ganhou()` | Verifica se o jogador descobriu a palavra |
| `chuta()` | Captura o chute do jogador |
| `jachutou()` | Verifica se uma letra já foi chutada |
| `desenhaforca()` | Desenha o estado atual da forca em ASCII |
| `escolhepalavra()` | Seleciona uma palavra aleatória do banco |
| `adicionapalavra()` | Permite adicionar novas palavras ao jogo |
| `abertura()` | Exibe a tela inicial |

## 💾 Banco de Dados de Palavras

O arquivo `palavras.txt` começa com a quantidade total de palavras, seguido pelas palavras (uma por linha, em MAIÚSCULAS):

```
7
MELANCIA
MELAO
MORANGO
MANGA
KIWI
BANANA
ABACATE
```

**Quer adicionar mais palavras?** O jogo permite fazer isso durante a execução! Basta responder "S" quando perguntado.

## 🎓 O que Aprendi

- Manipulação de **strings em C**
- Trabalho com **arquivos** (leitura e escrita)
- Uso de **ponteiros e arrays**
- Estrutura de **loops e condicionais**
- Geração de **números aleatórios**
- Boas práticas de **modularização** (separação em .c e .h)

## 📚 Créditos

Desenvolvido durante o curso da **Alura** como projeto de aprendizado em C.

---
