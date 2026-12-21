<p align="center">
  <img src="assets/icon.png" alt="Logo Fastify Snippets" width="128">
</p>

<h1 align="center">Fastify Snippets</h1>

<p align="center">Atalhos para criar servidores, rotas, plugins e testes com Fastify.</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=EstevamSouza.fastify-snippets-for-vscode"><img alt="Visual Studio Marketplace" src="https://img.shields.io/badge/Marketplace-0.0.6-0078D4"></a>
  <a href="https://github.com/estevam5s/fastify-snippets-for-vscode/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/estevam5s/fastify-snippets-for-vscode/actions/workflows/ci.yml/badge.svg"></a>
  <img alt="VS Code" src="https://img.shields.io/badge/VS%20Code-1.40.0%2B-2C2C32">
  <img alt="Licença MIT" src="https://img.shields.io/badge/licen%C3%A7a-MIT-2C2C32">
</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=EstevamSouza.fastify-snippets-for-vscode">Marketplace</a> ·
  <a href="https://lojaextensoes.sysresearch.com.br/itens/EstevamSouza.fastify-snippets-for-vscode">Encaixe</a> ·
  <a href="CHANGELOG.md">Mudanças</a> ·
  <a href="https://github.com/estevam5s/fastify-snippets-for-vscode/issues">Problemas</a>
</p>

Do servidor mínimo aos plugins e decoradores: os atalhos cobrem as partes que se repetem em todo projeto Fastify, em JavaScript e TypeScript.

## Índice

- [Instalação](#instalação)
- [Como usar](#como-usar)
- [Atalhos](#atalhos)
- [Desenvolvimento](#desenvolvimento)
- [Publicação e CI](#publicação-e-ci)
- [Problemas e sugestões](#problemas-e-sugestões)
- [Licença](#licença)

## Instalação

No VS Code, abra o painel de extensões (`Ctrl+Shift+X`), procure por **The Ultimate Fastify Snippets (Version 0.0.5)** e clique em **Instalar**. Pelo terminal:

```bash
code --install-extension EstevamSouza.fastify-snippets-for-vscode
```

Também dá para baixar o `.vsix` nas [releases](https://github.com/estevam5s/fastify-snippets-for-vscode/releases) ou na [página da extensão na Encaixe](https://lojaextensoes.sysresearch.com.br/itens/EstevamSouza.fastify-snippets-for-vscode) e usar **Instalar do VSIX** no menu do painel de extensões.

## Como usar

1. Abra um arquivo em JavaScript ou TypeScript.
2. Digite um prefixo da lista, por exemplo `ffhello`.
3. Aperte `Tab` ou `Enter` para inserir e `Tab` de novo para pular entre os campos.

## Atalhos

São **31 atalhos**.

### Js

29 atalhos em JavaScript.

| Prefixo | O que insere |
|---|---|
| `ffhello` | Create an hello world server |
| `ffregister`, `ffplugin` | Add an empty plugin |
| `ffprintroutes` | Print to stdout the routes tree |
| `fferrorhandler` | Add a custom error handler |
| `ffdecorateserver` | Add a server decorator |
| `ffdecoraterequest` | Add a request decorator |
| `ffdecoratereply` | Add a reply decorator |
| `ffonrequest`, `hookonrequest` | Add an instance fastify onRequest hook |
| `ffpreparsing`, `hookpreparsing` | Add an instance fastify preParsing hook |
| `ffprevalidation`, `hookprevalidation` | Add an instance fastify preValidation hook |
| `ffprehandler`, `hookprehandler` | Add an instance fastify preHandler hook |
| `ffpreserialization`, `hookpreserialization` | Add an instance fastify preSerialization hook |
| `ffonerror`, `hookonerror` | Add an instance fastify onError hook |
| `ffonsend`, `hookonsend` | Add an instance fastify onSend hook |
| `ffonresponse`, `hookonresponse` | Add an instance fastify onResponse hook |
| `ffontimeout`, `hookontimeout` | Add an instance fastify onTimeout hook |
| `ffonready`, `hookonready` | Add the fastify onReady application hook |
| `ffonclose`, `hookonclose` | Add the fastify onClose application hook |
| `ffonroute`, `hookonroute` | Add the fastify onRoute application hook |
| `ffonregister`, `hookonregister` | Add the fastify onRegister application hook |
| `ffaddschema`, `ffsharedschema`, `ffjsonschema`, `ffschema` | Add a shared JSON schema to fastify |
| `ffnotfound`, `ff404` | Add the default 404 not found handler |
| `fflisten`, `ffstart` | Start the fastify server |
| `ffclose`, `ffstop` | Stop the fastify server |
| `ffregisteropts`, `ffpluginopts` | Register a plugin with options |
| `ffregistercb`, `ffplugincb` | Register a plugin with a callback |
| `ffregisterasync`, `ffpluginasync` | Register a plugin with async/await |
| `ffregisterpromise`, `ffpluginpromise` | Register a plugin with a promise |
| `ffregisteroptscb`, `ffpluginoptscb` | Register a plugin with options and a callback |

### Ts

2 atalhos em TypeScript.

| Prefixo | O que insere |
|---|---|
| `ffhello` | Create an hello world server |
| `ffhello-types` | Create an hello world server with types |

### Exemplo

`ffonroute`, `hookonroute` vira:

```js
fastify.addHook('onRoute', function hook (routeOptions) {
  // routeOptions.method
  // routeOptions.schema
  // routeOptions.url
  // routeOptions.path
  // routeOptions.routePath
  // routeOptions.bodyLimit
  // routeOptions.logLevel
  // routeOptions.logSerializers
  // routeOptions.prefix
  // routeOptions[hooksName] to get the hooks array
})
```

## Desenvolvimento

```bash
git clone https://github.com/estevam5s/fastify-snippets-for-vscode.git
cd fastify-snippets-for-vscode
node scripts/verificar.mjs   # confere arquivos, JSON, comandos e chaves esquecidas
npm run empacotar             # gera o .vsix
```

Para testar no editor, abra a pasta no VS Code e aperte `F5`, ou instale o `.vsix` gerado com `code --install-extension fastify-snippets-for-vscode-0.0.6.vsix`.

## Publicação e CI

Cada envio para a `main` passa pelo [GitHub Actions](.github/workflows/ci.yml): confere a extensão e gera o pacote.

Uma tag de versão publica:

```bash
npm version patch            # sobe a versão e cria a tag
git push --follow-tags
```

Se a versão do `package.json` ainda não saiu, crie só a tag: `git tag v0.0.6 && git push origin v0.0.6`.

O fluxo envia o `.vsix` e o código para a [Encaixe](https://lojaextensoes.sysresearch.com.br), que publica no Visual Studio Marketplace, e cria a release aqui com o pacote anexado. O repositório não guarda senha: a loja confere a identidade que o próprio GitHub assina em cada execução e só aceita a extensão deste repositório. Antes de criar a tag, escreva a versão nova no [CHANGELOG.md](CHANGELOG.md).

## Problemas e sugestões

Abra uma [issue](https://github.com/estevam5s/fastify-snippets-for-vscode/issues) com a versão do VS Code, o que você fez e o que esperava ver. O que mudou em cada versão está no [CHANGELOG.md](CHANGELOG.md).

## Licença

[MIT](LICENSE).
