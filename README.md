# Tinta sobre Água

Um experimento interativo inspirado na marmorização. Pingue tinta na água e arraste uma lente de vidro que distorce as cores e até o título da página.

**[Abrir a página](https://marlonred.github.io/tinta-sobre-agua/)**

[![Tinta marmorizada colorida com uma lente e cards de vidro](preview.jpg)](https://marlonred.github.io/tinta-sobre-agua/)

## O que dá para fazer

- **Pingar tinta:** cada pingo empurra os anteriores e cria ondas na superfície.
- **Arrastar a lente:** ela acompanha o ponteiro e continua o movimento quando você a solta. Também funciona com as setas do teclado. Com Shift, anda mais rápido.
- **Trocar o vidro:** jateado, canelado ou líquido.
- **Ajustar a cena:** mude a cor da tinta e a curvatura da lente, limpe a tinta ou pause o fundo.

## Como funciona

A tinta, os cards e a lente são desenhados juntos em um fragment shader WebGL2. Assim, a distorção do vidro não depende de `backdrop-filter: url()`.

- **Marmorização:** cada pingo desloca a tinta ao redor e preserva a área, com base em uma fórmula de marmorização matemática.
- **Título:** o texto vira uma textura para que a lente possa distorcê-lo. O `h1` continua no HTML para leitores de tela.
- **Lente:** uma mola simulada continua o movimento a partir da velocidade do ponteiro.
- **Desempenho:** a resolução diminui quando o aparelho não acompanha, e a animação para quando a aba fica oculta.
- **Acessibilidade:** a página funciona com o teclado e respeita as preferências de reduzir movimento e transparência.
- **Sem WebGL2:** uma versão mais simples usa apenas CSS no visual.

O projeto usa HTML, CSS, JavaScript e GLSL, sem bibliotecas nem etapa de build.

## Como abrir no computador

Baixe o projeto e abra o arquivo `index.html` no navegador. As fontes vêm do Google Fonts. Sem internet, a página usa fontes do sistema.

## Testes

A página foi testada em um navegador baseado em Chromium, em 1440 × 900, 375 × 812 e 320 × 640. Ainda não foi testada no Safari, no Firefox nem em um celular de verdade.

## Direitos e créditos

© 2026 marlonred. Todos os direitos reservados, exceto o material de terceiros. Veja o [aviso de direitos](LICENSE) e os [créditos](CREDITOS.md).
