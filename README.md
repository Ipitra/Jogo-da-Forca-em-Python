# 🎯 Jogo da Forca em Python (`forca-main`)

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python&logoColor=white)
![Terminal](https://img.shields.io/badge/Interface-CLI%20%2F%20Terminal-4D4D4D?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen?style=for-the-badge)

Um clássico Jogo da Forca desenvolvido em **Python** para execução no terminal, permitindo adivinhar palavras aleatórias carregadas de um arquivo externo com controle de tentativas e erros.

---

## 🎯 Qual problema resolve?
Ideal para iniciantes em programação que desejam praticar lógica, manipulação de arquivos de texto, estruturas de repetição e controle de fluxo em Python, além de proporcionar uma aplicação interativa e divertida diretamente via linha de comando.

---

## 🚀 Funcionalidades

* **Leitura de Palavras Externas:** Carrega dinamicamente a lista de palavras de um arquivo de configuração (`palavras.txt`).
* **Interação via Terminal:** Permite que o usuário insira letras palpite por palpite, acompanhando o progresso da adivinhação.
* **Controle de Tentativas:** Gerencia o número de erros permitidos e exibe o status atual do jogo.
* **Simplicidade e Leveza:** Código limpo e estruturado em Python puro, fácil de entender e expandir.

---

## 📂 Estrutura de Arquivos

* `forca-main/`
  * `main.py` — Código-fonte principal com a lógica do jogo e interatividade.
  * `palavras.txt` — Arquivo de texto contendo as palavras disponíveis para o sorteio.
  * `LICENSE` — Licença de uso e distribuição do projeto.
  * `README.md` — Documentação oficial do repositório[cite: 10].

---

## 🛠️ Como Usar

### Pré-requisitos
* Ter o **Python** instalado na sua máquina (versão 3.x recomendada).

### Passo a passo

1. Baixe e descompacte o arquivo do projeto.
2. Abra o terminal na pasta `forca-main/`.
3. Execute o script principal utilizando o Python:
   ```bash
   python main.py
