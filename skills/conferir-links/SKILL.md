---
name: conferir-links
description: Confere se um link, endereço, chave, código ou hash foi copiado por inteiro, sem faltar nem sobrar nada (sinais "=" no final, parâmetros depois de "?", barras, aspas, espaços, pontuação colada). Use SEMPRE que for copiar, colar, escrever ou criar um link ou valor longo em um site, formulário, arquivo de configuração, README, bio de rede social ou pedido no GitHub, e quando o usuário pedir para revisar links.
---

# Conferir links

Motivo: um endereço de formulário de e-mail marketing foi copiado sem os dois "==" do final e o formulário parou de funcionar. Um caractere a menos ou a mais quebra o link sem aviso.

## Antes de usar um link ou valor longo

1. **Copie da fonte, nunca de memória.** Pegue o valor do lugar original (página, painel, arquivo, saída de comando) e não o redigite nem o "corrija".
2. **Compare o começo e o fim.** Diga para si os 10 primeiros e os 10 últimos caracteres da fonte e confira que são idênticos no destino. Os pontos que mais quebram:
   - `=` ou `==` no final (base64, tokens, endereços do Brevo e similares);
   - tudo o que vem depois de `?` e `&` (parâmetros) e de `#`;
   - barra `/` final, `www.`, `https://`;
   - `%20`, `%C3%A1` e outros códigos: não decodifique nem codifique de novo;
   - `&amp;` vindo do HTML: no navegador ele vale `&`, então use a forma certa para o destino.
3. **Nada a mais.** Verifique se não entrou ponto final, vírgula, parêntese, aspas, `>` ou espaço colado ao link. Em Markdown, confira `[texto](link)`: o `)` não faz parte do link.
4. **Compare o tamanho.** Para valores longos (chaves, hashes, endereços de formulário), compare o número de caracteres da fonte e do destino com um comando (por exemplo, `${#var}` no Bash ou `.Length` no PowerShell).

## Depois de colar

5. **Teste o link de verdade:**
   - `curl -sL -o /dev/null -w "%{http_code} %{url_effective}" "<link>"`, sempre com o link entre aspas.
   - 200 está certo. 403 ou 302 em Facebook, Instagram e OLX costuma ser bloqueio a robôs, não um link quebrado: confirme abrindo no navegador ou comparando com a fonte original.
   - Para arquivos (como uma release `.nvda-addon`), baixe e compare tamanho e SHA-256 com o arquivo local.
6. **Releia no destino final.** Depois de salvar (arquivo publicado, formulário enviado, bio salva), leia de novo o valor gravado lá, não o que você pretendia gravar, e confira o fim.
7. **Diga ao usuário o resultado** em uma linha por link: o link, o "ok" ou o problema, e o que foi corrigido. Em lista simples, sem tabelas (mais fácil de ouvir com leitor de tela).

## Ao revisar um site ou repositório inteiro

- Extraia todos os `href`, `src` e `action` (`grep -oE '(href|src|action)="[^"]*"'`) e os links em Markdown.
- Teste cada link externo com curl e compare com a fonte original, se existir (página antiga, painel do serviço, perfil da rede social).
- Nunca mostre chaves secretas por inteiro na conversa: compare por tamanho e pelos 6 primeiros e 6 últimos caracteres.
