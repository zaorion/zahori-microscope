---
name: gerar-imagens
description: Receita testada para gerar artes acessíveis a partir de HTML/CSS (posts, carrosséis, stories, capas, cards) com o kit da marca, fotografadas pelo Chrome sem janela, e os erros já resolvidos. Use SEMPRE antes de criar ou ajustar uma arte, story, post ou imagem, para partir do que já funcionou.
---

# Gerar imagens (posts, stories e artes)

As regras (template da marca, foto de produto intocada, chamadas verdadeiras, prévia ao dono) estão na `gestao-acessivel`, seção 7, e o checklist de acessibilidade na `acessibilidade-redes`. Cores, fontes e kit vêm do arquivo da marca; se não houver, use a `configurar-marca`.

## Como gerar
- **Monte um HTML do tamanho exato** e fotografe com o Chrome sem janela:
  `chrome --headless=new --disable-gpu --hide-scrollbars --force-device-scale-factor=1 --window-size=L,A --user-data-dir=<pasta> --screenshot=<png> <file:///...html>`
- **Tamanhos:**
  - Feed: 1080 x 1350 (4:5).
  - Story: 1080 x 1920, sem nada importante nos 200 px de cima (nome do perfil) nem nos 250 px de baixo (caixa de resposta).
- **Foto de produto:** `object-fit: contain`, com as sobras preenchidas na cor neutra da marca. Nunca recorte nem retoque.
- **Texto:**
  - fonte grande, sem serifa;
  - contraste medido (meta de 7:1);
  - uma ideia por slide;
  - um espaço mínimo entre o título e a etiqueta do topo quando houver muito texto.
- **Para a API do Instagram:** só JPEG com endereço público. Converta com `ffmpeg -i in.png -q:v 2 out.jpg` e publique depois que o endereço responder 200.
- **Escreva o texto alternativo de cada imagem junto com a arte**, nunca depois.

## Erros já resolvidos
- **Rodapé que invade o conteúdo:** um rodapé com `position:absolute` embaixo cobriu o texto. Meça a altura total e reserve espaço, ou ponha a marca no alto.
- **Imagem que não sai, chamando o Chrome pelo Python:** com `capture_output=True`, a imagem não é gravada. Use stdin/stdout/stderr = DEVNULL.
- **Chrome falhando em silêncio:** acontece quando `--user-data-dir` aponta para `tempfile.mkdtemp()`, uma pasta com acesso restrito. Use uma pasta comum na pasta temporária, com nome novo a cada vez.
- **Imagem gravada com atraso:** o Chrome pode gravar a imagem um instante depois de sair. Espere o arquivo aparecer (até cerca de 10 s) e tente de novo até 3 vezes.
- **ffmpeg fora do PATH do Python:** use `shutil.which("ffmpeg")`, com um caminho conhecido como alternativa.
- **JPEG vazio** (0 bytes) no primeiro envio: confira o tamanho do arquivo antes de publicar.
- **Sempre abra a imagem gerada e confira** antes de mostrar ao dono.

## O que costuma ser aprovado
- Marca no alto e uma etiqueta curta na cor da marca.
- Chamada pela dor do cliente ("Chega de ruído no seu pedalboard.").
- Foto inteira, com moldura discreta.
- Nome do produto, uma linha de apoio e o preço grande (riscado só se baixou de verdade).
- Caixa de chamada para ação com borda colorida à esquerda.
- Registre as aprovações e as recusas do dono no arquivo da marca, para repetir o que funciona.
- **Destaques do Instagram:** a API não mexe neles; adicionar ou tirar um story é sempre manual, no app.
