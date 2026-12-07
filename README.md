# App Cloud Deploy Docker

Skill em português para planejar, executar e verificar o deploy de aplicações Docker no App Cloud da Hostnet. Pensada para clientes, desenvolvedores e equipes que trabalham com assistência de IA.

## O que a skill faz

- Analisa o Dockerfile, o Compose, os serviços e onde a aplicação grava dados.
- Propõe a divisão entre **Aplicação web**, workers e serviços de **PostgreSQL**, **DocumentDB** ou **Redis**, conforme o que o projeto realmente usa.
- Define portas, variáveis, segredos e volumes. Para uploads e outros dados persistentes, orienta a testar o que acontece quando o contêiner é substituído.
- Prepara o deploy e as atualizações com verificações de capacidade, migrações, testes e condições para voltar à versão anterior.
- Quando você pede a execução e o ambiente permite, usa o navegador conectado ao painel, verifica os logs, corrige problemas dentro do escopo autorizado e entrega um relatório.

A skill pede os dados obrigatórios que estiverem faltando. Contratar recursos, excluir itens ou criar contas externas exige autorização específica. Senhas e tokens são inseridos diretamente no serviço. A skill inclui sua [base de conhecimento](references/README.md) e pode ser usada em outros projetos.

## Como obter a skill

O [repositório no GitHub](https://github.com/RamiroFabricioLobo/app-cloud-deploy-docker) é a fonte de distribuição.

No GitHub Desktop, escolha **Code → Open with GitHub Desktop**. Se preferir usar Git pelo terminal, execute:

```bash
git clone https://github.com/RamiroFabricioLobo/app-cloud-deploy-docker.git
```

Use a pasta `app-cloud-deploy-docker` resultante. Ao instalar por cópia, mantenha `SKILL.md` e `references/` juntos e deixe de fora a pasta oculta `.git`.

Se a ferramenta pedir um ZIP para upload, prepare-o localmente a partir do clone. Copie `SKILL.md` e `references/` para uma pasta chamada `app-cloud-deploy-docker` e compacte essa pasta. O arquivo deve conter `app-cloud-deploy-docker/SKILL.md` e `app-cloud-deploy-docker/references/`.

## Instalação por ferramenta

| Ferramenta | Instalação | Como chamar |
|---|---|---|
| Codex | Copie a pasta da skill para `.agents/skills/` na raiz do projeto da aplicação ou para `~/.agents/skills/` para uso pessoal. | `$app-cloud-deploy-docker`. [Guia do Codex](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills) |
| ChatGPT Work | Em um workspace elegível com upload habilitado, abra **Plugins → Skills → Add → Upload from your computer** e selecione o arquivo preparado localmente. Aguarde a verificação e confira se a skill aparece na lista. | Procure a skill pelo nome ou descreva a tarefa em um pedido no Work. [Guia de skills no ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) · [Guia de skills e plugins](https://learn.chatgpt.com/docs/skills-and-plugins) |
| Claude Cowork | Com execução de código e criação de arquivos habilitadas, abra **Customize → Skills → Create skill → Upload a skill** e envie o ZIP preparado localmente. Habilite a skill se a interface solicitar. | Peça para usar a skill `app-cloud-deploy-docker` na tarefa do Cowork. [Guia do Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) |
| Claude Code | Copie a pasta para `.claude/skills/` na raiz do projeto ou para `~/.claude/skills/` para uso pessoal. | `/app-cloud-deploy-docker`. [Guia do Claude Code](https://code.claude.com/docs/en/skills) |
| Google Antigravity | Copie a pasta para `.agents/skills/` na raiz do workspace ou para `~/.gemini/config/skills/` para uso global. | No App e na CLI interativa, use `/app-cloud-deploy-docker`. Na IDE, confira a skill em **Customizations** e peça seu uso pelo nome. [Guia do Antigravity](https://antigravity.google/docs/skills/) |

Em outras ferramentas, confira se elas aceitam o formato [Agent Skills](https://agentskills.io/specification) e disponibilizam os arquivos de `references/` para leitura. O mecanismo de instalação varia por produto e ambiente.

## Primeiros pedidos

Para testar a instalação da skill sem alterar o painel, comece pelo modo de planejamento.

> Use app-cloud-deploy-docker para analisar este projeto. Prepare o plano de deploy, explique onde ficam o banco e os uploads e indique como testar uma atualização.

Quando quiser executar, indique a conta e o projeto se já souber quais usar.

> Use app-cloud-deploy-docker para implantar a imagem já publicada no projeto de homologação. Confira a capacidade do plano, valide o acesso e a persistência dos dados e entregue um relatório.

**Execução pelo navegador.** Instalar a skill habilita suas instruções. Para executar o deploy, o ambiente da IA também precisa de acesso aos arquivos necessários e de um navegador que ela possa operar com uma sessão autenticada na Hostnet. Para publicar uma imagem, precisa ainda de acesso autorizado ao registro e aos recursos de build ou publicação requeridos. Se essas capacidades estiverem indisponíveis, peça o plano e o passo a passo para execução manual. Os métodos de instalação acima seguem a documentação dos produtos. A execução completa pelo navegador depende do ambiente e deve ser validada antes de uso em produção.

## Atualizações e licença

Para manter a skill, edite os arquivos no repositório local. Revise as diferenças no GitHub Desktop antes de registrar o commit e publicar no GitHub. Para atualizar uma instalação, obtenha a versão revisada no GitHub e reinstale ou reimporte conforme a ferramenta.

Licença [MIT](LICENSE).
