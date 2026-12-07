---
name: app-cloud-deploy-docker
description: Analisa aplicações Docker e planeja ou executa seu deploy no App Cloud da Hostnet. Use para mapear serviços, bancos, caches, volumes, registros, segredos, migrações, atualizações e rollback de uma aplicação própria.
---

# Deploy de aplicações Docker no App Cloud

Use a [base incluída na skill](references/README.md). Trabalhe com **Aplicação web**, **PostgreSQL**, **DocumentDB** e **Redis**. Para dependências fora desse escopo, identifique o requisito, valide a compatibilidade e indique o que precisa de outra solução ou confirmação antes de decidir. Use o projeto real como fonte para o comportamento da aplicação.

## Defina o modo de trabalho

- **Planejar** quando o usuário pedir análise, arquitetura ou passo a passo. Inspecione os arquivos disponíveis, faça verificações locais compatíveis com o pedido e entregue o plano.
- **Executar** quando o usuário pedir o deploy ou a atualização. Confirme o ambiente, projeto, instância, imagem, exposição e escopo a partir do pedido e do que o painel mostra. Use a aba da Hostnet já aberta no navegador ou [abra o painel](references/execucao-no-painel.md#abrir-o-painel). Siga o roteiro para selecionar ou criar o projeto, conferir a capacidade total, diagnosticar falhas e entregar o relatório final.

## Confirme dados e autorizações antes de executar

- Antes de escolher um projeto ou conferir a capacidade do plano, verifique o [seletor de domínios da Hostnet](references/execucao-no-painel.md#selecionar-o-domínio-da-conta). Com um único domínio App Cloud, prossiga sem perguntar qual conta usar. Com vários domínios, peça a escolha do usuário se ela ainda não estiver definida. Só avance no painel depois de confirmar que o domínio escolhido pertence a uma conta App Cloud.
- Analise o projeto e consulte a configuração existente em modo de leitura. Reúna as informações obrigatórias ainda ausentes em uma única pergunta antes de publicar a imagem, criar instâncias ou alterar a configuração, sempre que puder identificá-las de antemão. Aproveite as informações já fornecidas. Se um campo obrigatório só aparecer durante o deploy, pause a ação que depende dele e pergunte ao usuário.
- Jamais invente e-mails, contas, senhas, tokens ou outros dados de configuração ausentes. Use valores fornecidos pelo usuário ou observados na origem autorizada. Quando faltar um segredo, peça ao usuário que o informe diretamente no serviço ou que autorize a geração pelo serviço, quando disponível. Mantenha valores sensíveis fora do chat, dos logs e do relatório. Marcadores de documentação servem apenas ao planejamento.
- Limite as alterações ao que for necessário para o deploy ou a atualização da aplicação em foco. Preserve outros projetos, aplicações, recursos e configurações compartilhadas. Se precisar mudar uma dependência compartilhada com outra aplicação, explique o impacto e peça autorização específica antes de alterar.
- Uma autorização de deploy não abrange contratar recursos no App Cloud, apagar ou excluir qualquer item, contratar serviços de terceiros ou criar contas externas. Para qualquer uma dessas ações, solicite autorização explícita e específica antes de executar, identificando o alvo e a consequência. Sem essa autorização, deixe a ação pendente e prossiga com o que for independente.

## Analise o projeto e escolha a arquitetura

1. Leia `Dockerfile`, Compose, `.dockerignore`, exemplos de variáveis, scripts de inicialização, código de configuração, migrations, tarefas e rotinas de escrita em disco. Trace os caminhos efetivos e os nomes de variáveis que a aplicação realmente lê. Inspecione referências a segredos sem imprimir seus valores. Registre a evidência por arquivo e trecho relevante. Se tiver só uma imagem pronta, use a documentação e os metadados disponíveis e deixe explícito o que ainda depende de inspeção ou teste.
2. Classifique cada serviço por função, comando, porta, dependência e exposição. Separe bancos e caches em instâncias próprias quando os serviços do catálogo forem compatíveis. Decida se web, workers e outros processos ficam na mesma Aplicação web ou em instâncias distintas conforme ciclo de vida, falhas, escala, comunicação e necessidade de compartilhar arquivos. Valide recursos do App Cloud dos quais o projeto dependa, como processos sem HTTP, tarefas agendadas ou acesso compartilhado entre réplicas, antes de prometer suporte.
3. Para cada caminho de escrita e cada conjunto de dados, aplique o [roteiro de persistência, atualização e reversão](references/persistencia-e-atualizacoes.md). Verifique se a imagem ou o script de inicialização apaga, recria, copia por cima ou muda permissões nos dados montados. Para atualizar produção, identifique dados já existentes, backup e restauração, migrações e compatibilidade com a versão anterior.
4. Mapeie os campos do painel usando [Aplicação web](references/aplicacao-web.md) e [Bancos e caches](references/bancos-e-caches.md). Use [Docker e registros](references/docker-e-registros.md) para build, tag, publicação e credenciais de leitura da imagem. Confirme host, porta, compatibilidade, capacidade e recursos no ambiente de destino. Quando uma informação ausente mudar a arquitetura ou ameaçar dados existentes, faça uma pergunta específica e avance com as partes independentes.

## Entregue um plano executável

Inclua a arquitetura recomendada e seu motivo, uma tabela por serviço com instância, imagem e tag, comando, porta, visibilidade, dependências e capacidade, e outra tabela para os dados com origem, caminho no contêiner, destino persistente, preservação e teste. Liste nomes e escopos das variáveis e dos segredos. Use marcadores como `<TOKEN_DO_REGISTRO>` para valores sensíveis no plano. Dê a ordem de publicação, configuração, migração e testes. Para uma atualização, inclua critérios para prosseguir, interromper e reverter, com o estado dos dados esperado em cada etapa.

## Aplique e verifique quando solicitado

Antes de criar instâncias, confira **Recursos do plano** contra a demanda total da aplicação e suas dependências. Se houver capacidade e a conta ainda não tiver projetos, crie o primeiro projeto como parte do deploy autorizado. Se já houver projetos e o destino ainda não estiver definido, pergunte se o usuário quer usar um dos existentes ou criar outro quando houver vaga. Respeite a escolha de projeto já expressa pelo usuário.

Confirme o registro e a conta corretos antes de publicar uma imagem. Use a sessão autenticada da Hostnet para o painel. Se uma credencial, login ou autenticação precisar da participação do usuário, solicite que ele conclua o passo diretamente no serviço. Preserve o sigilo dos valores em logs e respostas. Antes de mudanças irreversíveis, perda possível de dados ou troca de exposição pública fora do pedido, solicite autorização específica. Para mudanças reversíveis já autorizadas, prossiga após as verificações previstas no plano.

Quando o usuário autorizar a geração da senha do PostgreSQL, siga o [procedimento de transferência e validação](references/bancos-e-caches.md#transferir-e-validar-a-senha-do-postgresql). Mantenha **Guarde seus segredos** do banco aberta. Use **Copiar** da Hostnet e cole diretamente no campo protegido do segredo da aplicação. Nunca leia o campo protegido por automação para obter a senha. Se a transferência direta falhar, peça ao usuário que a faça no painel, sem enviar o valor pelo chat. Confira o **Endereço interno** do banco em execução antes de iniciar ou atualizar a aplicação e novamente depois de recriar ou substituir o banco. Confirme a autenticação pelos logs da aplicação e por um teste real de gravação e leitura quando possível. Só então confirme **Já guardei os valores**, após guardar o segredo conforme a orientação do usuário.

Depois de salvar, confirme o estado no painel, a URL ou conexão e os testes funcionais autorizados. Para persistência, valide um registro ou arquivo controlado antes e depois de uma substituição autorizada em ambiente adequado. Se a publicação falhar, leia os logs da instância e do componente afetado, diagnostique a causa, aplique a correção autorizada e repita as checagens. Encerre cada execução com o [relatório de instalação](references/execucao-no-painel.md#relatório-de-instalação), inclusive se um bloqueio impedir a conclusão.
