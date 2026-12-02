# GamificationAll MóduloPredial v1.0.0

Site oficial estático. A página inicial oferece os downloads do GitHub Releases e acesso à build WebGL em `/jogar/`.

## Teste local

Sirva esta pasta por HTTP. Para testar o jogo, o servidor deve aplicar os cabeçalhos de `vercel.json`. Abra a página inicial, selecione **Jogar no navegador** e aguarde o menu do jogo. As três respostas `.br` devem trazer `Content-Encoding: br`, com os tipos MIME indicados abaixo.

| Arquivo | Content-Type |
| --- | --- |
| `WebGL.framework.js.br` | `application/javascript` |
| `WebGL.wasm.br` | `application/wasm` |
| `WebGL.data.br` | `application/octet-stream` |
| `WebGL.loader.js` | `application/javascript`, sem `Content-Encoding: br` |

## Publicação após aprovação

Atualize a pasta `modulopredial-site` do repositório existente. Na Vercel, mantenha essa pasta como **Root Directory**, **Framework Preset** em **Other**, comando de build vazio e diretório de saída padrão. São os arquivos extraídos em `jogar/` que devem ser hospedados. Os ZIPs do Windows e macOS são servidos pelo GitHub Releases.

Valide uma implantação de preview antes de promover para produção. Confira o menu do WebGL, o retorno ao site e os cabeçalhos de `/jogar/Build/` no domínio HTTPS. [Configuração da Vercel](https://vercel.com/docs/project-configuration/vercel-json)

## Vídeo de gameplay

Em `config.js`, preencha `gameplayUrl` e defina `gameplayType` como `youtube` ou `mp4`. Com a URL vazia, a seção mantém o espaço de gameplay em breve.
