# Base de conhecimento para deploy Docker no App Cloud

Esta pasta acompanha a skill `app-cloud-deploy-docker`. Ela reúne a operação do painel em texto e as decisões de arquitetura necessárias para publicar uma aplicação própria. Os guias do painel registram a interface observada em dezembro de 2026. Nomes, requisitos e valores podem variar por plano, versão e ambiente. Ao executar um deploy, confira a interface atual. [Central de Ajuda da Hostnet](https://ajuda.hostnet.com.br/app-cloud-hostnet-kubernetes/)

| Referência | Quando consultar |
|---|---|
| [Aplicação web](aplicacao-web.md) | Configuração de contêineres, redes, armazenamento, segredos, logs e edição de instância. |
| [Bancos e caches](bancos-e-caches.md) | Escolha e configuração de PostgreSQL, DocumentDB e Redis. |
| [Docker e registros](docker-e-registros.md) | Leitura do projeto, publicação de imagens e credenciais de Docker Hub e GitHub Container Registry. |
| [Persistência e atualizações](persistencia-e-atualizacoes.md) | Montagens, uploads, banco, filas, migrações, testes e reversão. |
| [Execução pelo painel](execucao-no-painel.md) | Seleção da conta App Cloud, escolha ou criação de projeto, capacidade do plano, diagnóstico pelos logs e relatório de instalação. |

## Como usar a skill

Copie a pasta inteira `app-cloud-deploy-docker`, incluindo `SKILL.md` e `references/`, para a pasta `.agents/skills/` do projeto que contém sua aplicação, ou para a pasta pessoal de skills do Codex. Abra o projeto no Codex e use um pedido como os exemplos abaixo. [Documentação de skills locais do Codex](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

> $app-cloud-deploy-docker Analise este projeto e proponha o deploy no App Cloud. Quero saber onde ficam o PostgreSQL, os uploads e o worker, e como atualizar sem perder dados.

> $app-cloud-deploy-docker Implante a imagem já publicada no meu registro no projeto de homologação indicado no painel. Valide o acesso, a conexão com o banco e a persistência dos uploads antes de encerrar.
