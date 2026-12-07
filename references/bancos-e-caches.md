# Bancos e caches no App Cloud

Abra **App Cloud → Projetos → Abrir projeto → Instâncias → Catálogo de apps → Instalar banco de dados e cache**. Use uma instância separada para a dependência compatível e, para comunicação interna, prefira o mesmo projeto. Reutilize uma instância existente somente depois de conferir versão, isolamento, capacidade e autorização. Obtenha os dados de conexão efetivos no painel ou na referência oficial do serviço. Preencha as variáveis e segredos esperados pelo aplicativo. Os nomes usados no Docker Compose local podem ser diferentes dos endereços que a Hostnet mostra.

## PostgreSQL

1. Selecione **PostgreSQL**, preencha a **Identificação** e clique em **Continuar para PostgreSQL**.
2. Defina **Limite de CPU**, **Limite de memória**, **Armazenamento de dados → Tamanho**, **Usuário de acesso ao banco de dados** e **Nome do banco de dados padrão**. Os mínimos observados eram **0,5 vCPU**, **512 MiB** e **100 MiB**. Dimensione pela carga e pelos dados esperados.
3. Em **Credenciais e segredos**, defina a **Senha de acesso ao banco de dados** (`POSTGRES_PASSWORD`). Em **Configurações de Acesso externo**, mantenha **Habilitar acesso externo** desativado quando o aplicativo puder usar a rede interna. Clique em **Continuar para pgAdmin**.
4. **Habilita a interface web do pgAdmin** é opcional. Se precisar dela, o formulário pede recursos e armazenamento próprios, e-mail e senha do administrador, endereço SMTP, porta, opção de SSL/TLS direto, usuário e senha SMTP. Use **Testar conta de e-mail**. O formulário observado mostrava porta `465` e SSL/TLS direto ativado. Use a configuração do seu provedor. Clique em **Criar instância**. Se a senha do PostgreSQL foi gerada pelo painel com autorização do usuário, preserve a janela **Guarde seus segredos** e siga o procedimento abaixo.
5. Antes de iniciar ou atualizar a aplicação, abra **Visão geral → Endereço interno** na instância PostgreSQL em execução e confira **Host** e **Porta**. Se a janela de segredos estiver aberta, consulte a instância em outra aba. Repita a checagem sempre que o banco for recriado ou substituído, mesmo que o nome exibido seja o mesmo. A porta observada no exemplo era `5432`. O endereço em **Endereços e DNS** do pgAdmin pertence à interface web. Na aplicação, use o nome do banco e o usuário configurados, o endpoint conferido e o segredo no escopo do processo que se conecta.

### Transferir e validar a senha do PostgreSQL

1. Mantenha a janela **Guarde seus segredos** do PostgreSQL aberta até confirmar que a aplicação se conectou. Use outra aba para configurar a aplicação ou consultar a instância do banco, se necessário.
2. Use **Copiar** ao lado de `POSTGRES_PASSWORD` na própria janela da Hostnet. Cole imediatamente no campo protegido do segredo de destino, em **Credenciais e segredos**. No Mural, o nome de destino é `DB_PASSWORD`. Nunca obtenha a senha lendo o campo protegido por automação ou inspecionando a área de transferência. Um campo preenchido pode conter um valor mascarado e não comprova a transferência. Se a cópia e a colagem diretas não funcionarem, peça ao usuário que faça a transferência no painel, sem compartilhar a senha no chat.
3. Confira o **Endereço interno** do banco em execução antes de iniciar ou atualizar a aplicação. Valide a autenticação nos logs da aplicação e, quando ela permitir, faça uma gravação seguida da leitura do mesmo registro para confirmar a operação no PostgreSQL. Só clique em **Já guardei os valores** na janela do PostgreSQL depois da validação e de guardar o segredo conforme a orientação do usuário.
4. Se houver falha de autenticação, preserve a janela de origem e confira host e porta, usuário, nome do banco e vínculo do segredo com o processo que se conecta antes de repetir o teste. Se a recuperação exigir excluir ou recriar uma instância existente, obtenha autorização específica antes de agir. Após qualquer recriação ou substituição, confira novamente o **Endereço interno** e use os dados da instância atual.

Confira versão do servidor, extensões, privilégios, encoding e compatibilidade antes de migrar. Planeje backup e teste de restauração conforme a arquitetura do banco. [Documentação de backup e restauração do PostgreSQL](https://www.postgresql.org/docs/current/backup.html)

## DocumentDB

1. Selecione **DocumentDB**, preencha **Nome da instância** e, se necessário, **Domínio personalizado**. Clique em **Continuar para DocumentDB**.
2. Selecione **Versão da aplicação**. Em **Configurações do PostgreSQL → Armazenamento de dados**, defina o **Tamanho do volume**. Confira **Limite de CPU** e **Limite de memória**. Os mínimos observados eram **1 GiB** de volume, **0,5 vCPU** e **512 MiB**.
3. Defina **Usuário inicial de acesso** e **Senha inicial de acesso**. O painel indica que são usados na criação dos dados e ficam bloqueados após a criação. Em **Nível de log do gateway** (`DOCUMENTDB_LOG_LEVEL`), a tela observada oferecia `trace`, `debug`, `info`, `warn` e `error`.
4. Em **Acesso externo**, mantenha **Habilitar acesso externo** desativado se a rede interna atender ao cenário. Clique em **Criar instância** e salve o segredo mostrado na janela **Guarde seus segredos**.

O catálogo descreve o DocumentDB como compatível com MongoDB. Valide versão do protocolo, driver, autenticação, TLS, índices e operações usadas pelo aplicativo antes de decidir pela substituição. Confirme host, porta, parâmetros e método de backup e restauração para o serviço efetivamente contratado. Use as configurações do gateway no cliente da aplicação.

## Redis

1. Selecione **Redis**, preencha **Nome da instância** e clique em **Continuar para Redis**. Confira o campo **Tag da imagem** antes de indicar ou fixar uma versão. A captura de configuração mostra o campo vazio.
2. Defina **Limite de CPU**, **Limite de memória** e, em **Configurações**, **Limite de memória para dados** e **Política de remoção de chaves**. Os limites observados no formulário eram **0,5 vCPU** e **128 MiB** para a instância. A memória para dados deve considerar folga para o processo e a persistência.
3. Em **Persistência**, decida se ativa **Armazenamento persistente**. Em **Credenciais e segredos**, defina **Senha do Redis** (`REDIS_PASSWORD`). Revise e clique em **Criar instância**. Guarde a senha na janela **Guarde seus segredos**.

Para cache descartável, escolha uma política de remoção coerente com as chaves e valide que a aplicação consegue reconstruí-las. Para filas, sessões ou dados que precisam sobreviver, avalie persistência, comportamento quando a memória acaba, exigências da biblioteca, backup e recuperação. A tela observada mostrava `noeviction` e oferecia `allkeys-lru`, `allkeys-lfu`, `allkeys-random`, `volatile-lru`, `volatile-lfu`, `volatile-random` e `volatile-ttl`. Considere instâncias separadas se cache e fila exigirem políticas ou disponibilidade diferentes. [Políticas de remoção do Redis](https://redis.io/docs/latest/develop/reference/eviction/) · [Persistência do Redis](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)
