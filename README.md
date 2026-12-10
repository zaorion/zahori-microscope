# Olhar Zahori

Plugin do Claude Code para gerenciar redes sociais, lojas, sites e aplicativos **com a acessibilidade em primeiro lugar**. É um pacote com três pilares:

1. **Acessibilidade:** leis, normas técnicas, boas práticas e, sobretudo, a experiência real de uma pessoa cega que usa o NVDA.
2. **Gestão de redes e tráfego pago:** posts, reels, stories, anúncios, atendimento, preços e lojas.
3. **Sites e aplicativos:** desenvolvimento, estética e análise de segurança.

Quer só o pilar da acessibilidade, uma lupa que varre o site e cita leis do Brasil, dos EUA e da Europa? Use o [Zahori Sunglasses](https://github.com/zaorion/zahori-sunglasses).

Já existem muitos gerenciadores de redes, de tráfego pago e de criação de sites. Quase nenhum fala de acessibilidade. O Olhar Zahori faz a gestão completa e, em toda peça, cobra o que deixa o conteúdo usável por todo mundo: pessoas cegas e com baixa visão, surdas, com deficiência motora ou intelectual, neurodivergentes (TDAH, autismo, dislexia) e pessoas com epilepsia fotossensível.

O nome vem da lenda de Zahori: quem nasce com uma visão que enxerga o que os outros não veem. Este plugin enxerga as barreiras que passam despercebidas. Foi criado por quem usa leitor de tela todos os dias: "nada sobre nós sem nós".

## O que ele faz
- **Cobra acessibilidade em cada publicação**, mesmo quando você não pede:
  - texto alternativo em cada imagem e descrição do vídeo no fim da legenda;
  - legendas fiéis e dublagem automática (Instagram e YouTube);
  - nada piscando mais de 3 vezes por segundo;
  - poucos elementos por tela e linguagem simples;
  - hashtags em CamelCase, poucos emojis e nada de "fontes estilizadas";
  - Libras e VLibras.
- **Revisa sites e apps** pela WCAG 2.2 e pela ABNT NBR 17225:
  - marcos e títulos, rótulos em todos os botões;
  - contraste medido (meta de 7:1) e tema escuro;
  - nada de elementos flutuantes atrapalhando o leitor de tela;
  - nada lido duas vezes (ícone + texto);
  - VLibras.
- **Tem uma vigia** que audita tudo pela escala Zahori (−1 excludente, 0 neutro, 1 acessível), pesquisa leis e boas práticas novas e registra cada aprendizado num diário.
- **Gerencia a marca** como uma equipe, pelo método Bartleby: cada ferramenta faz o que faz de melhor. Inclui:
  - Comitê de Cultura com poder de veto (acessibilidade, honestidade, privacidade);
  - revisão em pares;
  - economia de tokens e de créditos ("acertar na primeira");
  - regras de anúncios, preços e atendimento.
- **Cria artes e reels acessíveis** de graça, com HTML, Chrome, Playwright e ffmpeg, partindo do kit da sua marca, com teoria e semiótica das cores.

## Skills e agentes
- `gestao-acessivel`: o manual de operação (comece por ela).
- `acessibilidade-redes`: o checklist de toda publicação.
- `revisar-acessibilidade`: sites, apps web, Android e complementos de leitor de tela.
- `vigia-acessibilidade`: auditoria, pesquisa e diário de aprendizados.
- `configurar-marca`: o arquivo da sua marca, com paleta, fontes, público e regras.
- `gerar-imagens` e `reel-animado`: receitas testadas de artes e vídeos.
- `atendimento-direct`: mensagens e comentários, com honestidade e proteção contra golpes.
- `ronda-da-equipe`: supervisão semanal dos setores.
- `publicar-site`: publica sites estáticos com checagem de acessibilidade e segurança.
- `conferir-links`: links e valores longos copiados por inteiro.
- Agentes `marqueteiro` (estratégia de conteúdo) e `revisor-seguranca` (segredos, dados pessoais e as 14 falhas que um hacker testa).

## Instalar
No Claude Code:

```
/plugin marketplace add zaorion/olhar-zahori
/plugin install olhar-zahori@zahori
```

Depois, peça: "configure a minha marca". O plugin cria o arquivo da marca e passa a usá-lo em todas as tarefas. Para atualizar: `/plugin marketplace update zahori`.

No claude.ai (computador ou celular), você pode enviar cada pasta de `skills/` compactada em .zip em Configurações > Capacidades > Skills.

## Contribuir
Achou uma barreira que o plugin não cobre, um recurso novo de plataforma ou uma mudança de lei? Abra uma issue ou um pull request. A vigia registra os aprendizados no seu computador, e você pode trazê-los para cá para que cheguem a todos.

## Licença e crédito
[Creative Commons Atribuição 4.0 (CC BY 4.0)](LICENSE). Você pode usar, adaptar e até usar comercialmente, desde que dê o crédito:

> Baseado no Olhar Zahori, de Zahori (github.com/zaorion/olhar-zahori), CC BY 4.0.

Consultoria de acessibilidade, sites e apps acessíveis: Zahori, em [github.com/zaorion](https://github.com/zaorion).

---

## English summary
Olhar Zahori is a Claude Code plugin for managing social media, stores, websites and apps with accessibility first:
- alt text, captions, auto-dubbing, no flashing, low cognitive load and plain language;
- WCAG 2.2 and the Brazilian ABNT NBR 17225 web standard;
- a watchdog skill that audits, researches new laws and practices, and keeps a learning log.

The skills are written in Brazilian Portuguese. Install with `/plugin marketplace add zaorion/olhar-zahori`, then `/plugin install olhar-zahori@zahori`. License: CC BY 4.0.
