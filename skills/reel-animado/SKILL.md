---
name: reel-animado
description: Receita testada para criar reels, shorts e vídeos curtos animados e acessíveis (fundo escuro, elementos que entram em sincronia com a narração, legenda sempre na tela, efeitos sonoros curtos, nada piscando), gravados localmente de graça com HTML, Playwright e ffmpeg. Use SEMPRE que for fazer um reel, short, vídeo curto, vídeo animado ou a versão em vídeo de um post.
---

# Reel animado (receita que já deu certo)

As regras gerais (créditos, sincronia, publicação) estão na skill `gestao-acessivel`, e o checklist de acessibilidade na `acessibilidade-redes`. Aqui fica a receita técnica. As cores, as fontes e a assinatura de vídeo vêm do arquivo da marca.

## O estilo que funciona
- Fundo escuro, elementos finos com leve brilho, tipografia sem serifa geométrica, caixas arredondadas.
- Gancho nos 2 primeiros segundos: uma pergunta ou afirmação direta, com o título na tela.
- Cada elemento entra no instante exato em que a voz o nomeia (pop com leve "mola"), com um efeito sonoro curto (pop, clique, whoosh).
- Narração didática, calma e segura, com frases curtas e pausas para absorver.
- Trilha suave por baixo da voz e um som de destaque no fecho.
- Fecho: resumo e chamada para ação (comentar, salvar, seguir) com o @ da marca.
- Acessível por padrão: legenda do que é falado sempre na tela, nada piscando, movimento só com propósito, poucos elementos por vez.

## Passo a passo
1. **Roteiro de 30 a 55 s:** gancho, um bloco por item (nome + 2 ou 3 características curtas) e fecho. Confira cada fato antes de gerar a voz. Se um termo for ambíguo, seja específico ("captador do tipo X", não só "X").
2. **Narração:** locução sintética com uma frase por cena (ex.: vidIQ, com vozes ElevenLabs pt-BR). Diga o custo antes; cerca de 14 créditos para 640 caracteres em 12/2026.
3. **Medir as pausas:** ffmpeg `silencedetect` (n=-35dB, d=0.2). Cada `silence_end` dentro de uma frase é o início do próximo trecho falado: use como tempo de entrada de cada elemento e de cada legenda.
4. **Envelope da voz** (amplitude por quadro, 30 fps), para o brilho e a onda reagirem ao áudio.
5. **Animação:** um `reel.html` com uma função `render(t)` determinística, em 1080 x 1920.
   - Nada importante acima de 250 px nem abaixo de cerca de 1560 px.
   - Legenda sempre na tela.
   - Nada piscando.
6. **Gravar:** Playwright (Python) com o Chrome. Tire uma captura JPEG por quadro e mande direto para o ffmpeg (libx264, crf 17). Cerca de 1.600 quadros levam alguns minutos; rode em segundo plano.
7. **Efeitos sonoros:** busca grátis (ex.: vidiq_sound_effect_search). Os links costumam valer só algumas horas: baixe e guarde numa pasta `audio/` para reaproveitar.
8. **Trilha:** gere uma instrumental (custa créditos) ou reaproveite uma já gerada. Mixe com sidechain (a música abaixa sob a voz), trilha em cerca de 0,26, loudnorm −14 LUFS e pico de −1,5 dB, sem estouros (por causa das pessoas sensíveis a som).
9. **Conferir antes de mostrar:**
   - uma folha com 15 quadros espalhados;
   - duração, resolução de 1080 x 1920 e áudio presente (volumedetect);
   - TODAS as legendas comparadas com os `silence_end` da voz, com tolerância de 0,01 s (com 0,001, legendas somem);
   - nenhum quadro com mudança brusca de brilho (risco de fotossensibilidade).
   - A IA não ouve: avise o dono que só ele confirma a pronúncia.
10. **Publicar:** siga o checklist de reel da `acessibilidade-redes`.
    - Reel narrado sai pelo app, com a dublagem automática ligada.
    - Entregue o MP4 original (nunca comprimido para caber num envio), a legenda inteira num bloco e em .txt, com a descrição do vídeo no fim, e o primeiro comentário.
    - Vídeo sem voz pode sair por um conector, a partir de um endereço público do MP4.

## Aprendizados
- **Abertura que funciona:** 0,8 s antes da voz, música subindo em 1 s, um estrondo baixo e o título entrando em 0,15 s; o pop acontece junto com o início da fala.
- **Demonstração de som** (ex.: efeito de áudio):
  - mesmo trecho limpo e depois com o efeito, com o aparelho desenhado DESLIGADO → clique → LIGADO, e a onda mudando junto com o som;
  - se o som for sintetizado, meça a distorção (THD) com uma senoide e desenhe a onda real para conferir o desenho;
  - som fino ou ardido pede mais corpo (90 a 250 Hz) e agudos domados.
- **Trocar uma fala sem gastar crédito:** recortar o trecho da voz nas pausas e deslocar os tempos.
- **Texto da tela com concordância** ("Pedal ligado: Distorção", nunca "Distorção ligado") e sem termos que virem piada.
- **Guardar cada reel numa pasta própria** (roteiro, `reel.html`, scripts, áudio, MP4) e copiar a pasta do último aprovado para começar o próximo.
- **Custo de referência:** vídeo de cerca de 52 s = narração (cerca de 14) + trilha (cerca de 25) = 39 créditos.
