# Caixa Familiar

Sistema de controle de gastos da família em uma única página HTML, sem servidor e sem dependências.

- **Painel:** medidor de percentual da renda gasta, renda, despesa, economia e saldo do mês, gastos por categoria e histórico de 6 meses.
- **Avisos e notificações:** gastos acima da renda, categoria perto ou acima do limite, cartão pesado, vencimentos próximos, compras parceladas e mais. Sino com contador e faixa de alerta no topo.
- **Lançamentos:** renda, despesas (fixas ou do mês), cartão de crédito com fatura, categoria, pessoa e parcela, e economias. O valor aceita soma, como `41+95+27`.
- **Metas:** limite mensal por categoria e percentual de aviso.
- **Contas e família:** login com e-mail e senha, dados compartilhados e atualizados em tempo real (Supabase).
- **Backup:** exporta e importa um arquivo `.json` (Metas > Backup).

## Como publicar no GitHub Pages

1. Crie um repositório no GitHub e envie estes arquivos para a branch `main`.
2. Abra **Settings > Pages** e em **Source** escolha **GitHub Actions**.
3. Faça um push (ou rode o workflow **Publicar no GitHub Pages** em Actions). O endereço aparece no fim da execução, no formato `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

Sem o Actions, também funciona: em **Settings > Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`.

## Supabase (dados compartilhados entre a família)

Com o Supabase, todos entram com e-mail e senha, veem os mesmos lançamentos e a tela atualiza sozinha quando outra pessoa lança algo. Sem ele, o sistema funciona em modo local (veja a seção seguinte).

1. Crie um projeto em [supabase.com](https://supabase.com) (o plano gratuito basta).
2. Abra **SQL Editor > New query**, cole o conteúdo de `supabase/migrations/0001_caixa_familiar.sql` e rode. Isso cria as tabelas, as regras de acesso e o tempo real.
3. Em **Project Settings > API**, copie a **Project URL** e a chave **anon public** e cole em `config.js`:
   ```js
   window.CAIXA_CONFIG = {
     supabaseUrl: "https://SEU-PROJETO.supabase.co",
     supabaseAnonKey: "SUA-CHAVE-ANON"
   };
   ```
4. Em **Authentication > URL Configuration**, ponha o endereço do GitHub Pages em **Site URL** e também em **Redirect URLs**. Em **Authentication > Providers > Email**, deixe a confirmação de e-mail ligada (mais seguro) ou desligue para testar mais rápido.
5. Faça o commit do `config.js` e envie para o GitHub. A chave anon é pública por desenho e pode ficar no repositório: quem protege os dados são as regras de acesso (RLS) do passo 2. **Nunca** coloque a chave `service_role` em nenhum arquivo do site.
6. Abra o site, crie sua conta e crie a família. Em **Metas > Família** está o código de convite: envie para a Simone e o Rafael entrarem com a conta deles.
7. Opcional: para trazer os dados das planilhas, copie o código da família em `supabase/seed_planilhas.sql`, cole no lugar de `COLE-O-CODIGO-AQUI` e rode no SQL Editor.

Como os dados ficam protegidos: cada tabela tem Row Level Security ligada e só quem é membro da família lê ou altera os lançamentos dela. Criar família e entrar por código passam por funções do banco (`criar_familia` e `entrar_familia`). Cada pessoa participa de uma família só. Quem sabe o código entra na família, então trate o código como uma senha.

## Onde ficam os dados no modo local

Os lançamentos ficam no `localStorage` do navegador de quem usa. Isso significa:

- cada aparelho e cada navegador tem seus próprios dados;
- limpar os dados do navegador apaga os lançamentos;
- use **Exportar backup** com frequência e **Importar backup** para levar os dados a outro aparelho.

O repositório não guarda nenhum dado financeiro. Se o repositório for público, qualquer pessoa pode abrir a página, mas só vê os dados que ela mesma lançar.

## Rodar localmente

Abra `index.html` no navegador. Para servir por HTTP: `python3 -m http.server 8000` e acesse `http://localhost:8000`.

## Arquivos

- `index.html`: o sistema inteiro (HTML, CSS e JavaScript).
- `config.js`: endereço e chave pública do Supabase.
- `supabase/migrations/0001_caixa_familiar.sql`: tabelas, regras de acesso e funções.
- `supabase/seed_planilhas.sql`: dados iniciais das planilhas (opcional).
- `.github/workflows/pages.yml`: publicação automática no GitHub Pages (publica só `index.html` e `config.js`).
- `.nojekyll`: evita o processamento do Jekyll.
