---
name: publicar-site
description: Publica uma mudança num site estático (ex.: Cloudflare Pages, Netlify, GitHub Pages pessoal) com checagem de acessibilidade e de segurança, commit claro e verificação do deploy. Use quando o usuário pedir para mudar, atualizar ou publicar algo no site.
---

# Publicar uma mudança no site

O endereço, o repositório e a forma de publicar estão no arquivo da marca. Na maioria dos sites estáticos, cada push na branch principal publica sozinho em cerca de 1 minuto.

## Passos
1. **Entender o pedido.** Se for ambíguo, faça uma única pergunta curta.
2. **Editar** os arquivos com HTML semântico e as cores da marca.
   - Nada de script ou estilo inline se houver CSP (Content-Security-Policy); mova para arquivos.
   - Ao adicionar um domínio externo (como o VLibras), atualize a CSP.
3. **Acessibilidade antes de publicar,** com a skill `revisar-acessibilidade`. No mínimo:
   - toda imagem com `alt` (ou `alt=""` e `aria-hidden` se for decorativa), e ícone ao lado de texto igual escondido do leitor;
   - todo campo com `<label>`; botões e links com texto claro;
   - títulos em ordem (h1, h2, h3) e marcos (header, nav, main, footer);
   - contraste de 7:1 para texto e 3:1 para bordas, ícones e foco, calculado com Python;
   - nada flutuante cobrindo o conteúdo e nada piscando;
   - tema escuro disponível.
4. **Segurança:** antes do push, o agente `revisor-seguranca` no modo rápido (segredos e dados pessoais).
5. **Prévia:** `python -I -m http.server 8765 --bind 127.0.0.1` em segundo plano, aberta no navegador. Diga ao dono o que mudou, na ordem em que o leitor de tela vai ler.
6. **Publicar** quando o dono aprovar: `git add` só dos arquivos mudados, commit no imperativo e com o porquê, `git push`.
7. **Verificar o deploy:** espere cerca de 60 segundos e confira com `curl` que o site responde 200 e mostra a mudança.
8. **Grandes marcos** (seção nova, redesenho): crie uma tag `vX.Y` e faça o push dela.
9. **Relatar** em poucas linhas: o que mudou, o endereço e o que ficou pendente.
