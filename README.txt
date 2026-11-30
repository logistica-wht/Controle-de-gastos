# Caixa Familiar

- App sem senha de perfil: escolha Rafael ou Simone.
- Rafael tem acesso de administrador; Simone é perfil familiar.
- Ícone original aplicado como favicon, ícone PWA e Apple touch icon.
- URL e publishable key do Supabase estão configuradas no HTML.

## Publicar no GitHub Pages
1. Envie todos os arquivos deste pacote para a raiz do repositório.
2. Em Settings > Pages, selecione Deploy from branch e a branch principal / root.
3. Abra a URL publicada.

## Supabase
O HTML usa a publishable key, que é apropriada para clientes, mas a segurança dos dados depende de políticas RLS adequadas no banco.
O código também utiliza uma conta técnica de autenticação automática com credenciais configuradas no HTML. Isso não é seguro para um site público; recomendamos substituir por autenticação real ou revisar completamente as permissões e políticas antes de publicar.
O arquivo SQL/schema não foi fornecido, portanto não foi criado nem alterado.
