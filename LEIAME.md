# Site estudio tubù — como funciona

Endereço: **https://estudiotubu.com.br**. Custo mensal: **R$ 0**, só o domínio (pago na GoDaddy).

| Peça | Para quê | Custo |
|---|---|---|
| GitHub (conta Mapiccolo) | guarda os arquivos do site | grátis |
| Cloudflare (Worker `estudio-tubu`) | publica o site e cuida do DNS do domínio | grátis, uso comercial permitido |
| Pages CMS | painel onde a Marina edita | grátis |
| GoDaddy | onde o domínio foi comprado | já pago |

Cada alteração no GitHub (pelo Pages CMS ou no código) é publicada sozinha pelo Cloudflare em cerca de 1 minuto.

## Configuração (já feita)
- **Cloudflare → Workers & Pages → estudio-tubu:** ligado ao repositório `Mapiccolo/estudio-tubu-site`, branch `main`, comando de build `node build.js`.
  Custom domain: `estudiotubu.com.br`.
- **Domínio:** na GoDaddy, os servidores de nomes apontam para o Cloudflare (`alexa.ns.cloudflare.com` e `brian.ns.cloudflare.com`).
  O DNS é editado no Cloudflare, não na GoDaddy.
- **www:** registro `A www 192.0.2.1` (nuvem laranja) + Redirect Rule "WWW to root": `www.estudiotubu.com.br` leva para `estudiotubu.com.br`.
- **HTTPS:** SSL/TLS → Edge Certificates → Always Use HTTPS ligado.

## Pages CMS (painel)
- Entrar em **app.pagescms.org** → **Sign in with GitHub** (a Marina com a conta Mapiccolo; colaboradores com a própria conta).
- O app Pages CMS precisa estar instalado na conta Mapiccolo com acesso ao repositório
  (GitHub → Settings → Applications → Pages CMS → Configure).

## Como a Marina usa
- **Novo projeto:** Projetos → Add an entry → nome, thumbnail, fotos (na ordem do scroll), texto curto, ficha técnica e as cores → Save.
- **Ordem na lista:** campo "Ordem na lista" (1 aparece primeiro).
- **Esconder um projeto sem apagar:** desmarcar "Mostrar no site".
- **Duas fotos verticais na mesma linha:** marcar "Lado a lado com a próxima foto" na primeira das duas.
- **Ficha técnica:** campos vazios não aparecem. Itens a mais (Marcenaria, Paisagismo…) em "Ficha técnica — itens extras".
- **Link numa palavra** (texto do projeto, Colaboradores, itens extras e texto do Sobre): `[palavra](https://endereço)`.
- **Quebras de linha** digitadas no texto (poemas, listas) aparecem iguais no site.
- **Cores:** em cada projeto ("Cor de fundo da página", "Cor do texto e do logo") e em "Aparência do site" para as páginas de projetos e Sobre.
- **Contatos e texto do Sobre:** em "Sobre e contatos".

**Dica:** exportar as fotos em JPG com ~1600–2000 px no lado maior (cerca de 300–600 KB cada). Isso deixa o site rápido.

## Arquivos
- `content/projetos/*.json`: um arquivo por projeto (o painel cria e edita).
- `content/estudio.json`: texto do Sobre e contatos.
- `content/aparencia.json`: cores das páginas de projetos e Sobre.
- `media/`: imagens enviadas pelo painel.
- `index.html`, `style.css`, `app.js`: o desenho do site.
- `build.js`: junta os projetos em `content/projetos.json` a cada publicação (roda sozinho no Cloudflare).
- `.pages.yml`: os campos do painel. Atenção: nomes de campo com dois-pontos precisam ficar entre aspas, senão o painel acusa "configuração inválida".

Fonte provisória (Inter Tight) até haver licença web da Neue Montreal / Ufficio Display. Logo em PNG: trocar pelo SVG das designers.
