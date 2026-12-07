# Docker e registros de imagens

## Do desenvolvimento ao App Cloud

- Use `Dockerfile`, Compose, arquivos de exemplo e código para identificar a imagem de cada serviço, `ENTRYPOINT` e `CMD`, arquitetura, usuário, diretório de trabalho, bind HTTP, volumes, dependências e verificação de saúde. No Compose, `ports` pode mapear uma porta externa diferente da porta interna. `depends_on`, bind mounts do computador, redes e nomes locais precisam ser traduzidos para o ambiente de destino.
- Coloque código e dependências na imagem. Use `.dockerignore` para excluir segredos, `.env` de produção, uploads, dumps e outros dados locais que não devem entrar no contexto de build. Inspecione `COPY` e scripts de build antes de publicar. Cumpra as exigências de build e execução sem incorporar credenciais em camadas ou argumentos de build expostos. [Dockerfile](https://docs.docker.com/reference/dockerfile/) · [Segredos de build](https://docs.docker.com/build/building/secrets/)
- Teste o build e o processo de inicialização com variáveis de teste. Confira a arquitetura compatível com o App Cloud antes de selecionar uma plataforma no build. Se precisar mudar arquitetura ou tag para um deploy, valide o manifesto e o artefato que o painel baixará.

## Publicar e configurar a imagem

1. Confirme a conta, organização, repositório e a visibilidade desejada no registro. Se faltar uma conta, serviço ou permissão, consulte o usuário antes de publicar. Criar conta ou contratar serviço externo exige confirmação explícita. Use uma tag exclusiva da versão e preserve a imagem anterior para reversão. Registre o digest quando disponível para verificar qual imagem foi publicada. Evite substituir uma tag já em uso em produção.
2. Use uma credencial autorizada a publicar. Faça login no registro e ajuste o comando de build ao projeto real. Exemplo com nome e tag fictícios:

   ```bash
   docker build -t ghcr.io/minha-equipe/mural:1.1.0 .
   docker push ghcr.io/minha-equipe/mural:1.1.0
   ```

3. Confirme que o repositório tem a tag publicada e que a imagem pode ser lida com a visibilidade e a credencial escolhidas. Em **Nome da imagem**, informe `ghcr.io/minha-equipe/mural` ou `docker.io/minha-equipe/mural`. Em **Tag da imagem**, informe `1.1.0` no exemplo.

## Registro privado no painel

| Campo | Docker Hub | GitHub Container Registry |
|---|---|---|
| **Domínio do registro** | `docker.io` quando o painel pede o domínio | `ghcr.io` |
| **Usuário do registro** | Docker ID com leitura no repositório | Usuário do GitHub com leitura no pacote |
| **Token de acesso** | Token com leitura, como **Repo Read-only** quando disponível | Token pessoal clássico com `read:packages`, com acesso ao pacote e autorização SSO se exigida |

Se faltar um token, solicite ao usuário que o configure diretamente ou autorize a geração no serviço de registro. No Docker Hub, abra as configurações da conta, acesse **Personal access tokens** e gere um token com acesso de leitura. No GitHub, abra **Settings → Developer settings → Personal access tokens → Tokens (classic)** e gere um token com `read:packages`. Garanta que a conta tenha leitura no pacote e autorize SSO se a organização exigir. Confira nomes e permissões na documentação atual antes de orientar a geração. O token deve ser inserido diretamente em **Credenciais para registro privado de imagens** do App Cloud. Use credenciais distintas para publicação e leitura quando houver essa opção. [Docker Hub](https://docs.docker.com/security/access-tokens/) · [GitHub Container Registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)

Se a imagem não iniciar, verifique nome, tag, arquitetura, visibilidade e permissões do registro. Quando a imagem é baixada e o processo encerra, confira comando, porta interna, variáveis, permissões de escrita e acesso aos serviços dependentes. [Guia do painel](aplicacao-web.md)
