# Super Borós — Aventura Pixel

![Arte conceitual do Super Borós — menu e três fases](assets/concept.png)

Protótipo independente de plataforma 2D inspirado em clássicos de 8/16 bits. Não é um produto oficial da Nintendo. A arte conceitual foi gerada para o projeto; os sprites de gameplay são desenhados em Canvas e os sons são sintetizados com Web Audio. Não inclui ROM, sprites extraídos nem gravações originais do Super Mario Bros.

## Executar
Abra index.html no navegador (Firefox, Chrome ou Edge). Não precisa instalar dependências nem acessar a internet. Opcionalmente: `python3 -m http.server 8000` nesta pasta e abra http://localhost:8000.

## Controles
- A/D ou setas: movimento com aceleração e desaceleração.
- Espaço, W ou seta para cima: salto; manter pressionado aumenta a altura até o limite de 220 ms de sustentação.
- E: ativar pedestal próximo.
- P: pausa; R: voltar ao início da fase, mantendo o progresso dos desafios.
- Controles de toque também disponíveis.

## Fases
1. Campos do Sol: coletar três moedas vermelhas.
2. Gruta dos Símbolos: reproduzir uma sequência procedural de quatro símbolos usando os pedestais.
3. Fortaleza das Brasas: sequência de cinco símbolos e combate contra guardião de três pontos de vida; desviar de projéteis e saltar sobre ele.

A saída fica bloqueada enquanto o objetivo não for satisfeito. As alturas de plataformas e sequências variam a cada partida. A dificuldade cresce entre as fases: mais inimigos, velocidade maior, vãos mais largos e sequência mais longa. Não há adaptação dinâmica à habilidade do jogador.

## Implementação
- index.html: interface e canvas.
- style.css: layout responsivo e controles.
- game.js: loop requestAnimationFrame, física de passo fixo 120 Hz, colisões AABB, câmera, estados, partículas e áudio sintetizado.
- assets/: arte conceitual e imagem do menu.

Validação: sintaxe JavaScript verificada com Node.js. Não houve teste integral interativo em navegador neste ambiente.

## Versão 2 — sprites extraídos da arte conceitual

Os PNGs em `assets/sprites/` são recortes individuais da arte gerada por IA, com transparência obtida por máscaras e segmentação. Texturas retangulares são recortadas e repetidas dentro dos limites das plataformas. O arquivo `assets/sprite-preview.png` permite conferir os recortes sobre fundo contrastante. Os sprites de salto e repouso são poses diferentes; a caminhada usa oscilação da pose de repouso, não uma sequência de frames desenhados individualmente. Os sons continuam sintetizados pelo navegador. Não são arquivos originais da Nintendo.
