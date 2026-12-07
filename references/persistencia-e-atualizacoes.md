# Persistência, atualização e reversão

## Dados e responsabilidades

| Tipo de dado | Decisão e verificação |
|---|---|
| Código e dependências | Empacote na imagem. Verifique a identidade da imagem e se uma montagem encobre parte do código. |
| Uploads e arquivos gerados | Trace o caminho real de leitura e escrita. Use armazenamento persistente ou um serviço externo já validado. Verifique proprietário, permissões e compatibilidade com processos web e workers. |
| Banco ou arquivo SQLite | Valide formato, compatibilidade, bloqueios e modo de backup. Para SQLite com mais de um processo ou réplica, confirme as garantias de escrita antes de manter o arquivo em volume compartilhado. Planeje conversão antes de trocar de mecanismo. |
| Cache, filas e sessões | Classifique o que pode ser reconstruído e o que exige recuperação. Confirme a política de memória, persistência e reprocessamento seguro de filas. |
| Arquivos temporários e logs | Confirme se precisam ser retidos por requisitos funcionais ou operacionais. Deixe temporários descartáveis fora do volume de dados quando possível. |

Registre para cada dado a origem, o caminho no contêiner, o serviço que grava, quem lê, o destino persistente, o método de backup e o teste. Para montagens lidas por mais de um contêiner, valide se ambos precisam do mesmo subdiretório e se o App Cloud suporta o compartilhamento desejado. Confirme comportamento entre instâncias e réplicas antes de depender dele.

## Exemplo de uploads

Uma aplicação grava arquivos em `/app/uploads`. Em **Aplicação → Armazenamento**, ative o volume e dimensione-o. No contêiner que grava, use `uploads` em **Subdiretório do armazenamento** e `/app/uploads` em **Caminho no container**. Se um worker precisa dos mesmos arquivos, verifique o compartilhamento e monte o diretório no caminho que ele usa. Monte o diretório de dados especificamente para evitar encobrir `/app` inteiro. Se já houver arquivos no contêiner antigo, copie e confira esses dados no armazenamento de destino antes que o processo antigo seja substituído.

Revise `ENTRYPOINT`, migrations e inicialização por padrões como exclusão de diretórios, cópias que sobrescrevem, restauração automática de dumps, limpeza ou alteração ampla de permissões. Crie dados iniciais de forma repetível, preservando registros e arquivos já existentes. O comportamento de preenchimento inicial de um volume Docker depende da montagem. Verifique o comportamento do volume do App Cloud com um teste controlado e prepare explicitamente os dados iniciais de que a aplicação depende. [Volumes no Docker](https://docs.docker.com/engine/storage/volumes/)

## Atualizar com dados existentes

1. Registre a versão em execução, a imagem e tag anteriores, o banco, as montagens e a configuração sem valores de segredos. Confirme a capacidade disponível e a existência de backup recuperável de banco e arquivos. Em aplicações que relacionam registros a objetos ou arquivos, planeje um ponto de recuperação coerente para ambos.
2. Teste a nova versão em homologação com dados adequados ao teste. Revise migrations, compatibilidade com a versão antiga e efeitos sobre workers, filas e alterações de formato de arquivo. Se houver migração incompatível, defina como coordenar escrita e tráfego, como executá-la uma vez e como recuperar em caso de interrupção. Se a atualização exigir uma parada, combine a janela correspondente quando ela ainda não estiver autorizada.
3. Publique e confirme uma tag específica. Atualize a configuração na instância certa e preserve o banco e as montagens, salvo se o plano incluir uma migração deliberada. Valide inicialização, conectividade, logs e ao menos um fluxo funcional. Se a aplicação grava uploads, teste leitura de um arquivo criado antes da atualização e a criação de um arquivo novo. Se usa filas, teste envio e processamento de uma tarefa controlada.
4. Se houver falha, decida pela imagem anterior somente se ela continuar compatível com esquema, formatos e configuração atuais. Uma reversão de imagem não reverte migração de dados. Se a alternativa for reverter a migração ou restaurar backup, confirme quais escritas posteriores podem ser perdidas, o ponto de restauração e a autorização antes de aplicar.

Registre a tag efetiva, o que foi testado e o estado observado. Se uma checagem só foi proposta, mantenha-a como pendência e indique como executá-la.
