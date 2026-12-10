---
name: configurar-marca
description: Cria ou revisa o arquivo da marca (identidade, paleta, fontes, público, contas, regras e pendências) que as outras skills do pacote Zahori Four Pillars leem, aplicando teoria e semiótica das cores, harmonia e contraste acessível. Use quando o projeto ainda não tiver arquivo da marca, quando o usuário quiser criar ou mudar cores, logo, fontes ou identidade visual, ou ao começar a gerenciar uma marca nova.
---

# Configurar a marca

Cada marca tem um arquivo próprio (`marca.md` na raiz do projeto, ou o caminho que o CLAUDE.md do projeto indicar). Ele guarda os dados; o como trabalhar está na skill `gestao-acessivel`. Marcas diferentes nunca dividem um arquivo.

## Passos
1. **Converse antes de escolher:**
   - o que a marca vende ou faz;
   - para quem;
   - qual sensação deve passar;
   - que marcas o dono admira ou rejeita;
   - se já existem logo e cores.
   Uma pergunta por vez, em linguagem simples.
2. **Proponha a paleta com método** (seção abaixo), com o porquê de cada cor.
3. **Meça o contraste** de toda combinação de texto e fundo com a fórmula de luminância relativa da WCAG (calcule com Python; não estime a olho). A meta é 7:1 para texto, e o mínimo é 4,5:1 (3:1 para texto grande, ícones e bordas).
4. **Mostre uma prévia** (uma arte simples em HTML com as cores e as fontes) e espere a aprovação do dono.
5. **Grave o arquivo da marca** a partir de `modelo-marca.md` (nesta pasta), preenchendo só o que for verdade. Campos sem resposta ficam como "[a definir]".
6. **Crie o kit:** um `marca.css` com variáveis (`--cor-fundo`, `--cor-1`, `--cor-2`, fontes) e um template base de post (1080 x 1350) e de story (1080 x 1920). Todas as artes partem dele.

## Cores com método
- **Semiótica** (a sensação que cada cor costuma provocar; varia com a cultura, então confirme com o público):
  - Azul: confiança, calma, tecnologia, céu e som.
  - Verde: natureza, economia, saúde, "pode seguir".
  - Vermelho: urgência, paixão, alerta. Use com cuidado: em excesso cansa, e piscando é risco para pessoas com epilepsia.
  - Laranja: energia, preço acessível, convite.
  - Amarelo: atenção, alegria. Tem pouco contraste sobre fundo branco.
  - Roxo: criatividade, luxo, espiritualidade.
  - Preto: sofisticação, foco, noite. Fundo escuro realça cores vivas.
  - Branco e cinzas: limpeza, espaço, neutralidade.
- **Harmonia:**
  - complementares (opostas no círculo cromático) dão destaque;
  - análogas (vizinhas) dão unidade;
  - tríades dão variedade.
  - Uma cor principal, uma de apoio e os neutros bastam. O degradê entre duas cores da marca pode virar assinatura.
- **Mensagem certa:** a cor combina com o que a peça diz? (Promoção não pede a mesma paleta que um aviso sério.)
- **Acessibilidade da paleta:**
  - nunca transmitir informação só pela cor;
  - testar as combinações para daltonismo (vermelho e verde lado a lado sem outro sinal é a mais comum de falhar);
  - nada de cor neon piscando;
  - fundo escuro como padrão do pacote, com versão clara se o público pedir. O contraste vale para os dois.
- **Fontes:** sem serifa, legíveis, com boa diferença entre I, l e 1. No máximo duas famílias (títulos e texto). Nunca cursivas para texto. Prefira fontes com licença livre (Google Fonts, licença OFL) e guarde os arquivos no kit.

## Logo
- Simples, legível em tamanho pequeno e em preto e branco.
- Com uma versão para fundo escuro.
- Sempre com texto alternativo: o nome da marca. A descrição completa do logo vai uma vez na página "Sobre" ou de Acessibilidade.
- Se o logo atual foi feito com IA genérica, registre a troca como pendência, sem pressa.
