# Como subir para o GitHub e virar link (GitHub Pages)

Este pacote já está no formato de um repositório: uma página inicial com os dois aplicativos,
o bingo em `sorteador-de-bingo/` e o afinador em `afinador/`, cada um instalável no celular.

## Passo a passo (pelo site, sem instalar nada)
1. Entre em https://github.com com a sua conta. Se ainda não tem conta, crie uma grátis.
2. Clique no **+** no canto superior direito → **New repository**.
3. Nome do repositório: `meus-aplicativos` (ou o nome que você quiser).
4. Deixe **Public** se a ideia é portfólio e link para compartilhar. Clique em **Create repository**.
5. Na página do repositório vazio, clique em **uploading an existing file**.
6. Descompacte o ZIP no seu computador, abra a pasta `meus-aplicativos` e arraste **todo o conteúdo dela**
   (não a pasta em si) para a área de envio. Clique em **Commit changes**.
7. Vá em **Settings → Pages**. Em **Build and deployment → Source**, escolha **Deploy from a branch**,
   branch **main**, pasta **/ (root)**. Clique em **Save**.
8. Espere 1 ou 2 minutos e recarregue a página: o GitHub mostra o endereço publicado.

## Os links que você vai poder mandar
- Página com os dois aplicativos: `https://SEU-USUARIO.github.io/meus-aplicativos/`
- Bingo direto: `https://SEU-USUARIO.github.io/meus-aplicativos/sorteador-de-bingo/`
- Afinador direto: `https://SEU-USUARIO.github.io/meus-aplicativos/afinador/`

Quem abrir no celular pode tocar em **Instalar aplicativo** e deixar o ícone na tela inicial.

## Cuidados importantes
- Repositório **público** significa que qualquer pessoa pode ver e copiar o código. Para portfólio isso é ótimo,
  mas a venda continua sendo pelas lojas (Play Store etc.), onde o aplicativo vai fechado.
- Nunca suba sua chave de assinatura (`.jks`) nem senhas para o GitHub. O `.gitignore` deste pacote já bloqueia isso.
- Para atualizar um aplicativo depois, é só enviar o `index.html` novo por cima do antigo no repositório.
