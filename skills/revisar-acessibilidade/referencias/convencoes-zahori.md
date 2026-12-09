# Convenções Zahori

Convenções criadas por quem usa leitor de tela todos os dias, além das normas. Valem para sites, apps, SaaS e complementos de leitor de tela, salvo quando o dono do projeto decidir outra coisa.

## Leitura e navegação
- Link "Pular para o conteúdo principal" no topo, apontando para `#main-content`.
- Uma tela por vez: ao trocar de tela, o foco vai para o `<h1>` dela e o NVDA anuncia o título.
- Tela inicial limpa: só o que importa naquele momento (ex.: só o login antes de entrar).
- Menu principal previsível: botão de menu à esquerda, notificações à direita, cada item abre uma tela própria.
- Acordeão estrito: numa lista longa de blocos que abrem e fecham, abrir um fecha o anterior, para reduzir o número de Tabs.
- Menos paradas para o leitor de tela: informações que andam juntas ficam num só elemento, lido de uma vez. Exemplo do preço: um único `<p>` com o preço atual e o de referência numa frase só ("R$ 1.099, novo custa a partir de R$ 1.400"). O visual pode separar os dois (riscado, menor, outra cor) com `<span>` e CSS, nunca com dois blocos. A vírgula ou o ponto dentro da frase dão a pausa natural da voz. Evitar `<del>` e `<s>`, que o NVDA anuncia como "excluído". Num cartão de produto, a ordem de leitura é imagem, nome, preço, descrição, botão.
- Sem pop-ups, dropdowns flutuantes ou janelas que prendam o foco sem necessidade. Quando um diálogo for necessário, ele segue o padrão do APG.

## Avisos
- Uma região `aria-live="polite"` para confirmações ("Mensagem copiada", "Oferta salva", "Filtro aplicado") e uma `assertive` só para erros que impedem continuar.
- Toda ação sem mudança visível na posição do foco precisa de um aviso falado.
- Nunca usar `alert()`.

## Escolhas visuais
- Tema escuro como padrão, com tema claro disponível; os dois com texto em 7:1.
- Fonte ajustável pelo próprio app (em `rem`), salva entre visitas.
- Respeitar movimento reduzido.
- Visual sóbrio: bordas finas, pouca cor, sem brilho neon, sem gradientes chamativos, sem etiquetas piscando. Evitar a "cara de app feito por IA" (cartões arredondados iguais, emojis em títulos, selos de status inventados).

## Página de Acessibilidade dentro de cada app
- Item fixo no menu: "Acessibilidade".
- Ajustes de fonte, tema e movimento, salvos no aparelho.
- Lista de atalhos de teclado e gestos do TalkBack.
- Normas seguidas, em linguagem simples.
- Um formulário ou contato para relatar barreiras.

## Alternativas sem câmera e sem visão
- Sempre que houver QR Code (ex.: parear o WhatsApp), oferecer também o código de pareamento em texto, com botão de copiar.
- Nada que dependa de arrastar, de ver uma imagem ou de reconhecer cor.

## Textos de ofertas e afiliados
- Toda mensagem de oferta gerada termina com o aviso de que é link de afiliado (transparência exigida pelo CONAR e pelos marketplaces).
