# Caixa Familiar

Dashboard de finanças da família (HTML único) com Supabase e instalação como aplicativo.

## Arquivos
`index.html`, `manifest.webmanifest`, `sw.js`, os ícones `*.png` e `supabase.sql` (este só roda no Supabase, não precisa subir).

## Publicar
1. Supabase > Authentication > Providers > Email: desligue **Confirm email**.
2. Supabase > SQL Editor: cole `supabase.sql` e clique em **Run**.
3. GitHub: suba os arquivos na raiz do repositório e ative Settings > Pages (branch `main`, pasta `/root`).
4. No celular, abra o endereço do Pages e use "Adicionar à tela inicial".

## Perfis e senhas
Ficam no bloco `CAIXA_CONFIG` no início do `index.html`. Troque as senhas padrão antes de publicar.
As senhas ficam legíveis no código: servem para separar perfis na tela, não para proteger dados sensíveis.
