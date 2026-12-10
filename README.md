# Zahori Microscope

Plugin do Claude Code que examina tudo como um microscópio: não importa se você coloca embaixo da lente um post, um site, uma paleta de cores ou um formulário de login, ele enxerga os detalhes. Serve para gerenciar uma marca inteira (redes sociais, tráfego pago, loja, site e segurança) **com a acessibilidade em primeiro lugar**. São quatro pilares num só pacote:

1. **Acessibilidade:** leis e normas (WCAG 2.2, Brasil, EUA e União Europeia), boas práticas e, sobretudo, a experiência real de uma pessoa cega que usa o NVDA. É a mesma lupa do [Zahori Sunglasses](https://github.com/zaorion/zahori-sunglasses), mais o checklist de acessibilidade para redes sociais e uma vigia que aprende sozinha.
2. **Redes sociais e tráfego pago:** posts, carrosséis, reels, stories, anúncios, atendimento, preços e lojas.
3. **Sites e design:** desenvolvimento, publicação, identidade visual, teoria e semiótica das cores, artes e vídeos feitos de graça com HTML, Chrome, Playwright e ffmpeg.
4. **Segurança:** varredura de segredos e dados pessoais antes de publicar e auditoria das 14 falhas que um hacker testa num app.

Já existem muitos gerenciadores de redes, de tráfego e de criação de sites. Quase nenhum fala de acessibilidade. Este cobra acessibilidade em toda peça, mesmo quando você não pede: pessoas cegas e com baixa visão, surdas, com deficiência motora ou intelectual, neurodivergentes (TDAH, autismo, dislexia) e pessoas com epilepsia fotossensível. "Nada sobre nós sem nós."

## Skills e agentes
- **Pilar 1, acessibilidade:**
  - `accessibility-scan`: a lupa. Varre sites e apps e cita as leis do Brasil, dos EUA e da UE. Combina as três regiões para uma cobrir a lacuna da outra.
  - `acessibilidade-redes`: o checklist de toda publicação (texto alternativo, legendas, dublagem automática, Libras, nada piscando, poucos elementos, hashtags em CamelCase).
  - `vigia-acessibilidade`: audita pela escala Zahori (−1 excludente, 0 neutro, 1 acessível), pesquisa novidades e registra o que aprende.
- **Pilar 2, redes e tráfego:**
  - `gestao-acessivel`: o manual de operação. Comece por ela. Traz o Comitê de Cultura, a equipe pelo método Bartleby, a revisão em pares, a economia de créditos e as regras de anúncios e preços.
  - `atendimento-direct`: mensagens e comentários.
  - `ronda-da-equipe`: supervisão semanal.
  - Agente `marqueteiro`: estratégia de conteúdo.
- **Pilar 3, sites e design:**
  - `configurar-marca`: paleta, fontes e o arquivo da marca.
  - `gerar-imagens` e `reel-animado`: artes e vídeos acessíveis.
  - `publicar-site`: publicação com checagem.
  - `conferir-links`: links e valores longos.
- **Pilar 4, segurança:**
  - Agente `revisor-seguranca`, com três modos: rápido (antes de publicar), auditoria completa e revisor par.

## Instalar
No Claude Code:

```
/plugin marketplace add zaorion/zahori-microscope
/plugin install zahori-microscope@zahori
```

Depois, peça: "configure a minha marca". Para atualizar: `/plugin marketplace update zahori`. O mesmo marketplace oferece o Zahori Sunglasses, se você quiser só a acessibilidade.

No claude.ai (computador ou celular), envie cada pasta de `skills/` compactada em .zip em Configurações > Capacidades > Skills.

## Créditos e origem do conteúdo
Todo o texto deste pacote foi escrito para ele, a partir de:
- a experiência de uso do autor;
- testes reais numa loja e em sites;
- a leitura de fontes públicas.

Nada foi copiado de outros plugins ou repositórios. As fontes citadas, e como são usadas:
- **W3C (WCAG 2.2, WAI-ARIA e APG):** citamos números e nomes dos critérios para referência. Os documentos do W3C permitem esse uso; o texto das normas não é reproduzido.
- **ABNT NBR 17225 e NBR 17060:** apenas citadas, para que você as consulte no site da ABNT. O texto não é reproduzido, porque as normas ABNT têm direitos autorais.
- **Leis do Brasil, dos EUA e da UE:** citadas por número e assunto. No Brasil, textos de lei não têm proteção de direito autoral (Lei 9.610/1998, art. 8º).
- **A lista das "14 falhas que um hacker testa"** circula nas redes como prompt. Usamos só as categorias, que são ideias, com texto próprio.
- **O texto da licença** é da Creative Commons, que permite a cópia.

Ao contribuir, não cole trechos de outros projetos sem conferir a licença:
- MIT e Apache 2.0 pedem o crédito ao autor original;
- código GPL não pode virar CC BY;
- sem licença, todos os direitos são do autor.

## Contribuir
Achou uma barreira que o pacote não cobre, um recurso novo de plataforma ou uma mudança de lei? Abra uma issue ou um pull request.

## Licença e crédito
[Creative Commons Atribuição 4.0 (CC BY 4.0)](LICENSE). Você pode usar, adaptar e até usar comercialmente, desde que dê o crédito:

> Baseado no Zahori Microscope, de Zahori (github.com/zaorion/zahori-microscope), CC BY 4.0.

Consultoria de acessibilidade, sites e apps acessíveis: Zahori, em [zahori.com.br](https://zahori.com.br). Contato: contato@zahori.com.br. Este pacote traz orientação técnica, não aconselhamento jurídico.

---

## English summary
Zahori Microscope is a Claude Code plugin that examines everything like a microscope and runs a whole brand with accessibility first. Its four pillars:
- **Accessibility:** WCAG 2.2, Brazilian, US and EU law, and the lived experience of a blind NVDA user.
- **Social media and paid ads.**
- **Websites and design.**
- **Security.**

Its accessibility pillar is the same scan as [Zahori Sunglasses](https://github.com/zaorion/zahori-sunglasses), which is also offered alone. Most skills are written in Brazilian Portuguese; `accessibility-scan` is in English. Install with `/plugin marketplace add zaorion/zahori-microscope`, then `/plugin install zahori-microscope@zahori`. License: CC BY 4.0.
