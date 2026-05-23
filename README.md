# README — Sudoku Moderno

## 🎮 Sobre o Projeto

O **Sudoku Moderno** é um jogo completo de Sudoku desenvolvido inteiramente com tecnologias nativas da web: **HTML5, CSS3 e JavaScript Vanilla**.

O projeto foi criado com foco em:

- simplicidade;
- performance;
- responsividade;
- experiência moderna de usuário;
- independência de frameworks e bibliotecas externas.

Todo o jogo está contido em **um único arquivo HTML**, tornando o projeto extremamente portátil e fácil de executar.

---

# 📚 Contexto Educacional

Este projeto foi desenvolvido durante o curso:

**Inteligências Artificiais Generativas Aplicada à Programação – ChatGPT**  
realizado pelo **SENAI**.

O objetivo foi aplicar técnicas de desenvolvimento assistido por Inteligência Artificial para criação de aplicações web completas utilizando prompts avançados e refinamento de código com apoio do ChatGPT.

---

# ✨ Funcionalidades

## ✅ Recursos implementados

- Tabuleiro Sudoku 9x9
- Geração automática de puzzles
- Níveis de dificuldade:
  - Fácil
  - Médio
  - Difícil
- Sistema de validação de jogadas
- Destaque visual de:
  - célula ativa
  - números iguais
  - erros
  - linha e coluna selecionadas
- Cronômetro da partida
- Sistema de notas (Notes Mode)
- Tema claro/escuro
- Salvamento automático com `localStorage`
- Navegação por teclado
- Interface responsiva
- Compatível com dispositivos móveis
- Animações suaves
- Botão para resolver Sudoku
- Reinício rápido de partida

---

# 🛠️ Tecnologias Utilizadas

O projeto utiliza exclusivamente:

- HTML5
- CSS3
- JavaScript Vanilla

Sem uso de:

- React
- Vue
- Angular
- jQuery
- Bootstrap
- Canvas
- bibliotecas externas

---

# 📂 Estrutura do Projeto

```bash
sudoku-moderno/
│
├── index.html
└── README.md
```

Como todo o código está dentro do `index.html`, o projeto é extremamente simples de manter e distribuir.

---

# 🚀 Como Executar o Projeto

## Método 1 — Abrir diretamente no navegador

1. Baixe o arquivo `index.html`
2. Clique duas vezes no arquivo
3. O jogo abrirá automaticamente no navegador

---

## Método 2 — Clonar via GitHub

### Clone o repositório

```bash
git clone https://github.com/annaagabi/sudoku-moderno.git
```

### Acesse a pasta

```bash
cd sudoku-moderno
```

### Execute

Abra o arquivo:

```bash
index.html
```

em qualquer navegador moderno.

---

# 🌐 Publicando no GitHub Pages

Você pode hospedar gratuitamente usando GitHub Pages.

## Passos:

1. Faça push do projeto para o GitHub
2. Vá em:

```text
Settings → Pages
```

3. Em:

```text
Branch
```

Selecione:

```text
main
```

e a pasta:

```text
/root
```

4. Clique em:

```text
Save
```

O GitHub irá gerar um link como:

```text
https://annaagabi.github.io/sudoku-moderno
```

---

# 🎯 Como Jogar

## Objetivo

Preencher o tabuleiro 9x9 sem repetir números:

- na mesma linha;
- na mesma coluna;
- no mesmo bloco 3x3.

---

## Controles

### Mouse

- Clique em uma célula
- Digite um número de 1 a 9

### Teclado

- Setas direcionais → navegação
- Números 1–9 → inserir valores
- Backspace/Delete → apagar valor

---

## Modo Notes

Ative o botão:

```text
✏️ Notes
```

para adicionar anotações pequenas nas células.

---

# 💾 Salvamento Automático

O jogo salva automaticamente:

- progresso;
- dificuldade;
- tempo;
- estado do tabuleiro.

Os dados são armazenados no navegador usando:

```javascript
localStorage
```

---

# 🎨 Interface

O projeto utiliza:

- design minimalista;
- layout moderno;
- sombras suaves;
- cores dinâmicas;
- modo escuro;
- transições animadas.

---

# 📱 Responsividade

O Sudoku foi desenvolvido para funcionar em:

- desktops;
- notebooks;
- tablets;
- smartphones.

---

# ⚡ Performance

Por utilizar apenas tecnologias nativas, o jogo possui:

- carregamento instantâneo;
- baixo consumo de memória;
- excelente compatibilidade;
- funcionamento offline.

---

# 🔒 Compatibilidade

Compatível com navegadores modernos:

- Google Chrome
- Microsoft Edge
- Firefox
- Safari
- Opera

---

# 🧠 Conceitos Aplicados

Durante o desenvolvimento foram praticados conceitos como:

- manipulação do DOM;
- geração procedural;
- algoritmos de backtracking;
- responsividade;
- persistência local;
- UX/UI;
- arquitetura front-end;
- engenharia de prompts;
- desenvolvimento assistido por IA.

---

# 🤖 Uso de Inteligência Artificial

Este projeto utilizou apoio de IA generativa para:

- refinamento de prompts;
- geração de código;
- otimização visual;
- arquitetura do jogo;
- documentação;
- melhorias de UX.

Ferramenta utilizada:

- ChatGPT

---

# 🧩 Melhorias Futuras

## Possíveis evoluções

- Sistema de ranking
- Multiplayer
- Estatísticas avançadas
- Sons e efeitos
- Conquistas
- Sistema de dicas
- Geração com dificuldade inteligente
- PWA (Progressive Web App)
- Instalação como app
- Suporte offline avançado
- Internacionalização
- Testes automatizados
- Algoritmo de solução única mais robusto

---

# 🤝 Como Contribuir

Contribuições são muito bem-vindas.

## Passos

### 1. Faça um fork

Clique em:

```text
Fork
```

---

### 2. Clone seu fork

```bash
git clone https://github.com/annaagabi/sudoku-moderno.git
```

---

### 3. Crie uma branch

```bash
git checkout -b minha-feature
```

---

### 4. Faça alterações

Implemente sua melhoria.

---

### 5. Commit

```bash
git commit -m "feat: adiciona nova funcionalidade"
```

---

### 6. Push

```bash
git push origin minha-feature
```

---

### 7. Abra um Pull Request

Envie para revisão.

---

# 📄 Licença

Este projeto pode ser utilizado para fins:

- educacionais;
- acadêmicos;
- pessoais.

Sinta-se livre para modificar e estudar o código.

---

# 👨‍💻 Autor

**Anna Gabriela**


Projeto desenvolvido durante o curso:

**Inteligências Artificiais Generativas Aplicada à Programação – ChatGPT**  
SENAI

---

# 📌 Observação

Este projeto possui caráter educacional e demonstra como Inteligência Artificial Generativa pode acelerar o desenvolvimento de aplicações web modernas.