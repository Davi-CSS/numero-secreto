# 🎮 Jogo do Número Secreto  

Um projeto desenvolvido em **JavaScript**, **HTML** e **CSS**, que desafia o jogador a descobrir o número secreto gerado aleatoriamente pelo sistema.  
A cada tentativa, o jogo fornece dicas se o número é **maior** ou **menor**, até o acerto final.  

---

## 🧠 Sobre o projeto  

O **Jogo do Número Secreto** é uma aplicação interativa com interface moderna e responsiva.  
Além de testar a sorte e a lógica do jogador, o jogo utiliza **voz sintetizada** (via `responsiveVoice`) para tornar a experiência mais imersiva e acessível.  

---

## ⚙️ Tecnologias utilizadas  

- **HTML5** → estrutura e marcação da página  
- **CSS3** → estilização e responsividade  
- **JavaScript (ES6+)** → lógica do jogo e interação com o usuário  
- **ResponsiveVoice.js** → narração dos textos exibidos  

---

## 🕹️ Funcionalidades  

✅ Geração automática de um número secreto entre 1 e 10  
✅ Verificação dinâmica do palpite do jogador  
✅ Mensagens e narração em tempo real  
✅ Contador de tentativas  
✅ Botão de reinício do jogo  
✅ Interface adaptável a diferentes tamanhos de tela  

---

## 💡 Lógica principal  

O código JavaScript gerencia o fluxo do jogo por meio de funções:  

- `gerarNumeroAleatorio()` → cria um número secreto sem repetir valores anteriores  
- `verificarChute()` → compara o palpite com o número secreto e exibe as dicas  
- `exibirTextoNaTela(tag, texto)` → mostra mensagens e ativa a narração  
- `reiniciarJogo()` → reinicia a rodada e redefine o número secreto  

---

## 🖼️ Interface  

A interface apresenta um visual moderno com tons escuros e azulados, inspirados em ambientes tecnológicos.  
Imagens e efeitos sutis de luz dão um toque futurista, mantendo o foco na jogabilidade.  

---

## 🚀 Como executar  

1. Clone este repositório:  
   ```bash
   git clone https://github.com/seuusuario/js-jogo-numero-secreto.git
