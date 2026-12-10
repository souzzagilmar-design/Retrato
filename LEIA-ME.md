# Álbum de fotografias — como colocar no ar

Esta pasta é o app completo. Ele não depende do Claude: cada pessoa que abrir
tem o seu próprio álbum, guardado no próprio celular.

## O que tem aqui

| Arquivo | Para que serve |
|---|---|
| index.html | O app inteiro |
| manifest.webmanifest | Nome, cores e ícone do app na tela inicial |
| sw.js | Faz o app abrir mesmo sem internet |
| icon-*.png, apple-touch-icon.png | Ícones (Android, iPhone e navegador) |

## Colocar no ar de graça (GitHub Pages) — cerca de 10 minutos

1. Crie uma conta grátis em github.com.
2. Clique em **New repository** (o botão "+" no topo). Dê o nome `album`,
   marque **Public** e clique em **Create repository**.
3. Na página do repositório, clique em **uploading an existing file**.
   Arraste **todos os arquivos desta pasta** (não a pasta, os arquivos de dentro)
   e clique em **Commit changes**.
4. Vá em **Settings → Pages**. Em *Source*, escolha **Deploy from a branch**,
   branch **main**, pasta **/ (root)** e clique em **Save**.
5. Espere 1 ou 2 minutos. O endereço aparece no topo dessa mesma página,
   algo como `https://SEU-USUARIO.github.io/album/`.

Pronto: esse é o link para mandar para qualquer pessoa.

> Outra opção ainda mais rápida: app.netlify.com/drop — é só arrastar a pasta
> inteira na página e ele gera um link na hora.

## Como a pessoa instala no celular

- **Android (Chrome):** abrir o link → menu ⋮ → **Adicionar à tela inicial**
  (ou **Instalar app**).
- **iPhone (Safari):** abrir o link → botão de compartilhar → **Adicionar à Tela de Início**.

O álbum abre em tela cheia, com ícone próprio, e funciona sem internet.

## Importante sobre as fotos

- As fotos ficam guardadas **só no aparelho** de cada pessoa.
- Se a pessoa trocar de celular, limpar os dados do navegador ou desinstalar,
  o álbum some. Por isso existe **Fazer backup** (na tela de Editar): ele gera
  um arquivo `.json` com tudo. Guarde no Drive, no e-mail ou no WhatsApp.
- Para voltar ou passar para outro aparelho: **Restaurar backup** e escolher o arquivo.
- Mandar o arquivo de backup para outra pessoa é também um jeito de ela ver o
  seu álbum completo no celular dela.

## Quando quiser mudar alguma coisa no app

1. Substitua o `index.html` no GitHub pelo novo.
2. Abra o `sw.js` e troque `album-v1` por `album-v2` (depois v3, v4…).
   Isso avisa os celulares que existe versão nova.
3. Os álbuns das pessoas **não são apagados** nas atualizações.

## Se um dia quiser a Play Store

1. Com o app já no ar, entre em pwabuilder.com, cole o endereço e gere o
   pacote Android.
2. Crie a conta de desenvolvedor no Google Play Console (taxa única de US$ 25,
   com verificação de identidade e um período de testes antes de publicar).
3. Envie o pacote gerado. As atualizações continuam sendo feitas só no GitHub.
