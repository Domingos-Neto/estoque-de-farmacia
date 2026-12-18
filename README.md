# Estoque de Farmácia (cliente PWA)

Site estático autocontido (sem CDN e sem dependências): `index.html`,
`manifest.webmanifest`, `sw.js` e ícones. Fala com o servidor de licenças
em `https://prevtech-license-server.onrender.com` (rotas
`/v1/farmacia/*`).

Versão **compartilhada por unidade**: o código `FARM-XXXX-XXXX-XXXX` é da
unidade cliente (UBS/farmácia) e serve para o primeiro acesso — cria a
unidade e o usuário administrador. Depois, toda a equipe entra com e-mail
e senha, de qualquer aparelho, e todos veem o mesmo estoque.

Funcionalidades: dashboard (totais, estoque crítico, lotes vencendo/
vencidos, movimentações do dia e dos últimos 7 dias, alertas), itens com
busca/cadastro/edição/exclusão, saldo e status BAIXO/ZERADO, lotes por
item com validade (destaque vencido e vencendo em até 60 dias) e saldo
por lote, entradas e saídas por item+lote com histórico de quem lançou e
estorno para correção, gestão de usuários pelo administrador e exportação
CSV (abre no Excel). **Nenhum dado de paciente** é lançado neste sistema.

## Como a unidade usa

1. Abrir o endereço do sistema e, no primeiro acesso, informar o código
   **FARM-** recebido na compra.
2. Criar a unidade e o usuário administrador (nome, e-mail e senha).
3. Em **Usuários**, o administrador cadastra a equipe (nome, e-mail,
   senha e tipo). Cada pessoa entra com seu e-mail e senha — não precisa
   do código de novo.
4. Cadastrar os itens em **Itens → Novo item** e os lotes em
   **Itens → Lotes** (validade + quantidade inicial).
5. Lançar entradas/saídas em **Movimentações** e acompanhar os alertas
   no **Dashboard**. Lançou errado? **Estornar** corrige o saldo.
6. Se a licença vencer ou for bloqueada, o acesso fecha até a renovação.

## Como publicar no GitHub Pages (quando aprovado)

1. Publicar primeiro a atualização do servidor de licenças (módulo
   Farmácia/FARM) e conferir ao vivo.
2. Criar um repositório **público** novo (sugestão: `estoque-de-farmacia`),
   sem README inicial, e liberar o acesso do Muse a ele (Only select
   repositories, mantendo os demais marcados).
3. Subir estes arquivos na branch `main`: `index.html`,
   `manifest.webmanifest`, `sw.js`, `icon.svg` (logo embutida) e este README.
4. No repositório: **Settings → Pages → Build and deployment →
   Deploy from a branch → `main` / `(root)` → Save**.
5. Em 1–2 minutos o sistema fica em
   `https://domingos-neto.github.io/estoque-de-farmacia/`.
6. Gerar uma licença FARM de teste no `/admin`, fazer o teste fictício
   ponta a ponta (primeiro acesso, usuário da equipe, item, lote,
   entrada, saída, estorno, exportação) e revogar o código de teste
   depois.

Nenhum dado da unidade fica neste repositório: usuários, itens, lotes e
movimentações ficam só no servidor (banco privado), nunca na página.
Não há código de demonstração nesta versão.

## Como testar localmente (antes de publicar)

1. Na pasta `license-server`, rodar o servidor local:
   `npm install` (uma vez) e `npm run dev` (sobe em
   `http://localhost:3333`, com banco em memória se não houver
   `DATABASE_URL`).
2. Gerar uma licença FARM de teste no painel local
   `http://localhost:3333/admin` (token de desenvolvimento impresso na
   inicialização, se nenhum segredo estiver configurado).
3. Servir esta pasta, por exemplo:
   `python3 -m http.server 8000` dentro de `estoque-farmacia-pwa/`.
4. Abrir `http://localhost:8000/?api=http://localhost:3333` — o
   parâmetro `?api=` aponta o PWA para o servidor local e fica salvo no
   aparelho. Sem esse parâmetro, o PWA usa o servidor oficial.
5. Usar só dados fictícios no teste.
