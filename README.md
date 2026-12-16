# Repertório

Primeira versão do aplicativo pessoal de repertórios para redação.

## Arquivos
- `index.html`: aplicativo (interface e funcionalidades).
- `manifest.webmanifest`: configurações de instalação como PWA.
- `sw.js`: cache básico para funcionamento offline após a primeira visita.
- `icon.svg`: ícone da Rê.

## Publicar no GitHub Pages
1. Envie todos os arquivos desta pasta para a raiz do repositório.
2. No GitHub, abra **Settings → Pages**.
3. Em **Build and deployment**, escolha **Deploy from a branch**.
4. Selecione a branch `main` e a pasta `/(root)` e salve.
5. Aguarde o endereço do site aparecer na mesma página.

## Dados e privacidade
As fichas são armazenadas no `localStorage` do navegador e não são enviadas ao GitHub. Quem tiver acesso ao mesmo perfil do navegador/aparelho poderá acessar esses dados. Limpar os dados do navegador pode apagá-los. Use o botão de backup para exportar um JSON e guarde-o em local seguro.

## Observação
Esta é uma primeira versão simples. O ícone é vetorial e pode ser substituído por outro arquivo de imagem depois.
