# Normas e leis de acessibilidade digital

Use para dizer de onde vem cada regra. Quando citar ao usuário, prefira o número do critério da WCAG e um nome curto ("WCAG 2.4.7, foco visível").

## Leis e normas brasileiras

- **Lei Brasileira de Inclusão (Lei 13.146/2015), artigo 63:** os sites mantidos por empresas com sede ou representação comercial no Brasil, e por órgãos de governo, precisam ser acessíveis. É a base legal; a lei não traz regras técnicas.
- **ABNT NBR 17225:2025**, "Acessibilidade em conteúdo e aplicações web — Requisitos". Publicada em 11/03/2025, alinhada à WCAG 2.2, com requisitos e recomendações. Vale para sites, apps web e sistemas. Consulta gratuita no site da ABNT; cópia em PDF no site da Câmara dos Deputados.
- **ABNT NBR 17060:2022:** acessibilidade de aplicativos em dispositivos móveis. Use para apps Android.
- **eMAG 3.1** (Modelo de Acessibilidade em Governo Eletrônico): obrigatório para sites do governo; é uma boa referência em português, mas é mais antigo que a WCAG 2.2.

## Padrões e leis internacionais (situação em 12/2026; confira antes de citar datas)

- **Estados Unidos:**
  - ADA Título III (comércio): os tribunais aplicam aos sites, com a WCAG 2.1/2.2 AA como referência.
  - ADA Título II (governos estaduais e locais): exige a WCAG 2.1 AA. Os prazos foram adiados em 1 ano por uma regra provisória publicada no Federal Register em 20/04/2026.
  - Section 508: órgãos federais, com a WCAG 2.0 AA.
- **União Europeia:**
  - European Accessibility Act (Diretiva 2019/882): em vigor desde 28/06/2025 para comércio eletrônico e serviços ao consumidor. Microempresas de serviços estão isentas.
  - Diretiva 2016/2102: setor público, com declaração de acessibilidade e canal de retorno.
  - Norma EN 301 549: o capítulo 9 corresponde à WCAG (9.1.1.1 = WCAG 1.1.1). A V3.2.1, baseada na WCAG 2.1, é a citada no Jornal Oficial. A V4.1.1 (setembro de 2026, baseada na WCAG 2.2) só vale como presunção de conformidade depois de citada.
- **Três casos:**
  - site de fora: começar pela lei de lá;
  - site do Brasil: LBI, NBR 17225, Libras e VLibras;
  - sempre: a regra mais protetora das três regiões, marcada como boa prática quando não for obrigatória.
- **Detalhes completos:** no plugin Zahori Sunglasses, arquivo `skills/accessibility-scan/references/laws-and-standards.md`. Ao mudar uma lei aqui, mude lá também.

- **WCAG 2.2** (W3C, outubro de 2023). Níveis A, AA e AAA. O mínimo de mercado e o exigido na prática é o **AA**; a meta da casa é chegar ao AAA onde der (contraste, alvos de toque).
- **WAI-ARIA 1.2** e o **ARIA Authoring Practices Guide (APG)**: como fazer abas, diálogos, acordeões, menus e outros componentes funcionarem com leitor de tela e teclado.
- **Diretrizes de plataforma:** Material Design e as orientações de acessibilidade do Android (alvos de 48 dp); Apple Human Interface Guidelines (44 pt).

## Critérios da WCAG mais usados aqui

- 1.1.1 Conteúdo não textual (A): texto alternativo.
- 1.3.1 Informações e relações (A): estrutura semântica, rótulos, títulos.
- 1.3.2 Sequência com significado (A): a ordem do código é a ordem de leitura.
- 1.4.1 Uso de cores (A): nada só por cor.
- 1.4.3 Contraste mínimo (AA): 4,5:1 para texto, 3:1 para texto grande.
- 1.4.4 Redimensionar texto (AA): 200% sem perder conteúdo.
- 1.4.6 Contraste melhorado (AAA): 7:1 para texto, 4,5:1 para texto grande.
- 1.4.10 Reflow (AA): 320 px de largura sem rolagem horizontal.
- 1.4.11 Contraste não textual (AA): 3:1 para bordas de campos, ícones e foco.
- 1.4.12 Espaçamento de texto (AA).
- 2.1.1 Teclado (A) e 2.1.2 Sem armadilha de teclado (A).
- 2.2.2 Pausar, parar, ocultar (A): nada se mexe sozinho sem controle.
- 2.3.1 Três flashes ou abaixo do limite (A): nada pisca mais de 3 vezes por segundo (epilepsia fotossensível).
- 2.3.3 Animação a partir de interações (AAA): respeitar movimento reduzido.
- 2.4.1 Ignorar blocos (A): link de pular.
- 2.4.2 Página com título (A).
- 2.4.3 Ordem do foco (A).
- 2.4.6 Cabeçalhos e rótulos (AA).
- 2.4.7 Foco visível (AA).
- 2.4.11 Foco não encoberto (AA, novo na 2.2).
- 2.5.3 Rótulo no nome (A): o nome lido contém o texto visível.
- 2.5.5 Tamanho do alvo melhorado (AAA): 44×44 px.
- 2.5.7 Movimentos de arrastar (AA, novo na 2.2): alternativa sem arrastar.
- 2.5.8 Tamanho mínimo do alvo (AA, novo na 2.2): 24×24 px.
- 3.1.1 Idioma da página (A).
- 3.2.1 e 3.2.2 Em foco e em entrada (A): nada muda de contexto sozinho.
- 3.2.6 Ajuda consistente (A, novo na 2.2).
- 3.3.1 Identificação do erro (A), 3.3.2 Rótulos ou instruções (A), 3.3.3 Sugestão de erro (AA).
- 3.3.7 Entrada redundante (A, novo na 2.2): não pedir de novo o que já foi digitado.
- 3.3.8 Autenticação acessível (AA, novo na 2.2): login sem teste cognitivo, colar senha permitido.
- 4.1.2 Nome, função, valor (A): componentes com nome, papel e estado.
- 4.1.3 Mensagens de status (AA): avisos lidos sem mover o foco (aria-live).

## Manter atualizado

Leis e normas mudam. A skill `vigia-acessibilidade` pesquisa novidades e registra no diário de aprendizados; confira o diário antes de citar uma norma.
