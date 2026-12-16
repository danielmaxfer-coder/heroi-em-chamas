# 🚒 Herói das Chamas — Casa Virtual (HTML)

Mini jogo interativo em **HTML puro** , criado a partir do desafio de navegação numa casa virtual.

## 🎯 Objetivo do Jogo
Assumes o papel de um bombeiro numa missão de resgate numa casa em chamas. O teu objetivo é navegar pelos espaços da casa a partir da rua até encontrares a pessoa no cômodo marcado como destino final (**quarto central**), concluindo a missão com sucesso.

## 🗺️ Estrutura e Navegação da Casa
O jogo começa na **Rua** e permite avançar ou recuar de acordo com as ligações do mapa:
- **Rua:** entrada pela porta (para a **Sala**) ou pela janela (para o **Quarto da Frente**).
- **Sala:** ligação com a **Rua**, o **Quarto da Frente** e o **Corredor**.
- **Quarto da Frente:** ligação com a **Sala** e saída pela janela para a **Rua**.
- **Corredor:** liga a **Sala** à **Cozinha**.
- **Cozinha:** dá acesso ao **Corredor**, ao **Banheiro** e ao **Quarto Central** (destino final).
- **Banheiro:** retorna pela porta para a **Cozinha**.
- **Quarto Central (`X`):** conclusão da missão com mensagem de sucesso e opção de recomeçar.

## 🛠️ Tecnologias Utilizadas
- **HTML5:** toda a estrutura, textos e navegação são feitos exclusivamente com tags HTML semânticas e links internos (`<a href="#...">` com âncoras `id`).

## ▶️ Como Jogar
1. Descarrega ou clonar o ficheiro `index.html`.
2. Abre o `index.html` diretamente em qualquer navegador web (Chrome, Firefox, Edge, Safari, etc.).
3. Clica nas opções disponíveis em cada rodada para explorar a casa até concluíres a missão.

-
