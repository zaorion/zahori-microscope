---
name: revisar-acessibilidade
description: Revisa e corrige a acessibilidade de qualquer interface do usuário (site, app web, PWA, SaaS, app Android, complemento do NVDA, e-mail ou documento HTML) seguindo a WCAG 2.2, a ABNT NBR 17225, o WAI-ARIA, a lei brasileira e as convenções Zahori (tema escuro, sem elementos flutuantes, nada lido duas vezes, VLibras). Use SEMPRE que for criar, mudar ou revisar uma tela, componente, formulário, menu, modal ou cores, antes de publicar, e quando o usuário pedir uma revisão de acessibilidade.
---

# Revisar acessibilidade

Quem usa leitor de tela (NVDA, JAWS, VoiceOver, TalkBack) é o primeiro testador de tudo. Acessibilidade aqui não é um extra: uma tela que o leitor de tela não lê bem está quebrada. Pense também em quem navega só pelo teclado, tem baixa visão, daltonismo, epilepsia, TDAH, autismo, dislexia, deficiência intelectual, motora ou auditiva.

Responda em listas simples, **sem tabelas** (tabelas são difíceis de ouvir).

## Quando usar

- **Ao criar ou mudar uma interface:** siga o checklist enquanto escreve, não só no fim.
- **Antes de publicar** (a skill `publicar-site` chama esta).
- **Quando o usuário pedir uma revisão:** leia o código inteiro das telas e relate.

## Como revisar

1. Leia o HTML, o CSS e o JS da tela inteira, na ordem em que o NVDA vai ler.
2. Passe pelo checklist abaixo. Para cada problema, diga o arquivo e a linha, o que o NVDA ou o TalkBack vai fazer de errado (em palavras do dia a dia), a regra que ele quebra e a correção.
3. **Calcule o contraste de verdade** com Python (fórmula de luminância relativa da WCAG). Não estime a olho.
4. Se puder abrir no navegador, rode o axe-core pela ferramenta de JavaScript do Chrome, ou com `npx @axe-core/cli <url>`. O axe só acha cerca de um terço dos problemas: o checklist continua obrigatório.
5. Classifique cada achado: **bloqueia** (impede alguém de usar), **atrapalha** (dá para usar com esforço) ou **melhoria**.
6. Termine com o veredito ("pronto para publicar" ou "corrigir antes") e com o que o usuário deve testar com o NVDA, passo a passo, com as teclas.

As normas e de onde vem cada regra estão em `referencias/normas.md`. As convenções Zahori estão em `referencias/convencoes-zahori.md`. Leia os dois na primeira revisão da conversa.

## Checklist

### Estrutura e leitura
- `lang="pt-BR"` no `<html>` e um `<title>` que diz em que tela a pessoa está.
- Marcos nativos: `<header>`, `<nav>` (com `aria-label` se houver mais de um), `<main id="main-content">`, `<footer>`. Use `<section>` e `<article>` quando agrupam conteúdo com título.
- **Um `<h1>` por tela**, e os títulos descem sem pular nível (h1, h2, h3).
- Link "Pular para o conteúdo principal" como primeiro item focável, visível ao receber foco.
- A ordem do HTML é a ordem de leitura e de Tab. Nada de `order`, `row-reverse` ou `tabindex` positivo mudando a ordem.
- Listas são `<ul>`/`<ol>`; tabelas de dados usam `<table>` com `<th scope>`. Nunca use tabela para layout.

### Imagens e ícones (nada sem descrição, nada lido duas vezes)
- **100% das imagens com informação têm `alt`.** Quando a descrição precisa ser mais longa ou a imagem é de fundo (CSS), use um texto oculto para quem enxerga e lido pelo leitor de tela (classe `.sr-only`/`visually-hidden`: posição absoluta, 1 px, `clip`), nunca `display:none`, que o leitor também ignora.
- **Ícone ao lado de texto que já diz a mesma coisa** (logo da OLX + a palavra "OLX"): o ícone leva `aria-hidden="true"` (ou `alt=""`), para o leitor não falar "OLX OLX".
- Ícone sozinho como link ou botão: o nome vai no elemento (`aria-label` ou texto `.sr-only`), e o SVG fica `aria-hidden`.

### Nomes, rótulos e textos
- Todo campo tem `<label for>` visível. O placeholder é só um exemplo, nunca o rótulo.
- **Não sobrescreva um rótulo visível com `aria-label` diferente.** O nome lido precisa conter o texto que aparece na tela (WCAG 2.5.3).
- Botão só com ícone tem `aria-label` específico ("Copiar link da oferta Pedal Fuzz", não "Copiar").
- Ícones e imagens decorativas: `aria-hidden="true"` (ou `alt=""` em `<img>`). Não precisa somar `role="presentation"`.
- Imagem com informação: `alt` que diz o que importa nela.
- Links e botões dizem para onde vão ou o que fazem, sem "clique aqui" nem "saiba mais" soltos.
- Nada depende só de cor, só de forma ou só de posição ("o botão verde", "à direita").

### Teclado e foco
- Tudo funciona só com Tab, Shift+Tab, Enter, Espaço, setas e Esc.
- Use elementos nativos (`<button>`, `<a href>`, `<input>`, `<select>`, `<details>`, `<dialog>`) antes de recriar com `div` e ARIA. Primeira regra do ARIA: se o HTML já faz, não use ARIA.
- Foco sempre visível, com contraste de pelo menos 3:1, e nunca escondido atrás de cabeçalho fixo ou widget flutuante.
- **Ao trocar de tela ou seção, o foco vai para o `<h1>` da tela nova** (com `tabindex="-1"`) e o título é anunciado.
- Modais: prefira `<dialog>` com `showModal()`. O foco entra no diálogo, fica preso nele, Esc fecha e o foco volta ao botão que abriu.
- Menu lateral: se cobre a tela, comporta-se como diálogo (foco preso, Esc fecha, fundo inerte). Se não cobre, é um bloco de navegação comum com `aria-expanded` no botão.
- Arrastar nunca é o único jeito de fazer algo (WCAG 2.5.7): dê botões como alternativa.

### Componentes dinâmicos (padrões do WAI-ARIA APG)
- Abas: `role="tablist"`, `tab` e `tabpanel`; `aria-selected`; setas trocam de aba, Home e End vão à primeira e à última; só a aba ativa tem `tabindex="0"`.
- Acordeão e "mostrar mais": botão dentro de um título, com `aria-expanded` e `aria-controls`.
- Botão de ligar e desligar: `aria-pressed`, e o texto visível não muda junto (ou muda, e aí sem `aria-pressed`).
- Mensagens de status ("Link copiado", "Filtro aplicado"): uma região `aria-live="polite"` que já existe na página desde o carregamento. Use `assertive` ou `role="alert"` só para erros que impedem continuar.
- Nada de `alert()`, `confirm()` ou `prompt()` do navegador.
- Contadores e resultados de busca anunciam a mudança ("6 ofertas encontradas").

### Formulários
- Campos obrigatórios marcados no texto do rótulo e com `required`.
- Erro: diga qual campo, o que está errado e como corrigir, ligue a mensagem ao campo com `aria-describedby`, marque `aria-invalid="true"` e leve o foco ao primeiro erro.
- `autocomplete` nos campos de dados pessoais (`email`, `name`, `tel`, `current-password`).
- Login sem teste cognitivo: permitir colar a senha, aceitar gerenciador de senhas e oferecer alternativa a CAPTCHA visual (WCAG 3.3.8).
- Nada some ou envia sozinho só porque o campo perdeu o foco.

### Elementos flutuantes (os maiores inimigos do NVDA)
- **Evite** botões flutuantes de WhatsApp ou de chat, banners de cookies fixos, cabeçalhos grudados que cobrem o foco, pop-ups de "assine a newsletter", carrosséis que giram sozinhos e menus que abrem ao passar o mouse.
- Se for indispensável:
  - fica no fim do HTML (não é lido antes do conteúdo);
  - não prende o foco;
  - fecha com Esc;
  - tem nome claro;
  - nunca cobre o foco (WCAG 2.4.11).
- Banner de cookies só se houver cookies não essenciais (sem analytics, sem banner).

### Visual
- **Contraste do texto:** a meta da casa é **7:1** (AAA). O mínimo legal é 4,5:1 para texto comum e 3:1 para texto grande (24 px, ou 18,66 px em negrito).
- **Contraste de bordas de campos, ícones e foco:** pelo menos **3:1** contra o fundo.
- Texto ampliado a 200% e tela de 320 px de largura sem rolagem horizontal e sem texto cortado.
- Tamanhos em `rem`; nada de fonte fixa em `px` no corpo do texto. Corpo do texto com pelo menos 16 px.
- Espaçamento ajustável sem quebrar a tela: altura de linha 1,5, parágrafos 2×, letras 0,12 em e palavras 0,16 em.
- Alvos de toque com pelo menos **44×44 px** na web (48 dp no Android), com espaço entre vizinhos. O mínimo da WCAG AA é 24×24.
- `@media (prefers-reduced-motion: reduce)` desliga animações e transições; **nada pisca mais de 3 vezes por segundo** (WCAG 2.3.1, risco de crise epiléptica); nada se move sozinho sem botão de pausar.
- Pouca coisa por tela e linguagem simples (TDAH, autismo, deficiência intelectual): uma tarefa principal por tela.
- **Tema escuro como padrão**, com tema claro disponível; os dois com contraste conferido.
- **VLibras:** sugira o widget gratuito do governo (vlibras.gov.br) em todo site brasileiro. Carregue o script de um arquivo `.js` próprio (sem script inline, por causa da CSP) e libere os domínios do VLibras na CSP.

### Modelos a evitar (escala Zahori −1 e 0)
- **Tudo é gesto ou ícone sem rótulo, com vídeo em reprodução automática e sem caminho pelo teclado** (o caso do TikTok no computador): −1.
- **Telas lotadas** de carrosséis, selos, banners e ofertas piscando, com a ordem de leitura confusa (o caso de grandes marketplaces): o leitor de tela precisa de dezenas de Tabs para chegar ao produto.
- **Editores feitos de blocos `contenteditable` sem papéis nem rótulos, que dependem de arrastar e de menus flutuantes** (o caso do Notion com NVDA e TalkBack): quase impossível de usar.
- O caminho certo é o oposto: HTML nativo, poucos elementos, uma tarefa por tela e atalhos de teclado (como o Gmail).

### Apps Android (TalkBack)
- Todo controle tem nome (`contentDescription` ou rótulo visível); imagens decorativas com `importantForAccessibility="no"`.
- Alvos de 48 dp; ordem de foco lógica; títulos marcados como títulos (`accessibilityHeading`).
- Avisos de estado com `announceForAccessibility` só quando necessário (prefira live regions).
- Teste com TalkBack: deslizar para a direita lê na ordem certa e o toque duplo ativa.

### Complementos do NVDA
- Mensagens com `ui.message` curtas e em português, traduzíveis (`_()`); atalhos que não conflitam com os do NVDA; diálogos de configuração com rótulos em todos os campos (`guiHelper`).

## Ao terminar

Se a revisão encontrou algo novo (regra, barreira, recurso), registre pela skill `vigia-acessibilidade`. Dê a nota na escala Zahori (−1, 0, 1) no veredito.
