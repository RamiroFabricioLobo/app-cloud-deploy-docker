# Aplicação web no App Cloud

Use **App Cloud → Projetos → Abrir projeto → Instâncias → Catálogo de apps → Instalar meu próprio aplicativo → Aplicação web → Configurar aplicativo**. Se a aplicação depender de banco ou cache no App Cloud, deixe as dependências disponíveis antes de iniciar o contêiner que as usa.

## Identificação e contêineres

Em **Identificação**, dê um **Nome da instância**, confirme o domínio padrão ou preencha **Domínio personalizado** se for usar um domínio próprio. Confirme a propriedade quando o painel solicitar. Clique em **Continuar para Aplicação**.

| Campo | Preenchimento |
|---|---|
| **Nome da imagem** e **Tag da imagem** | Repositório completo da imagem e tag publicada. Exemplo fictício `ghcr.io/minha-equipe/mural` e `1.1.0`. |
| **Visibilidade** | **Público** para tráfego da internet. **Privado** para uso interno. Confirme como o serviço consumidor acessa um contêiner privado. |
| **Subdomínio** | Para um contêiner público, `@` indica o domínio principal da instância. Confira a URL efetiva no formulário. |
| **Porta HTTP** | Porta em que a aplicação escuta dentro do contêiner. Confira o bind e a porta do processo, mesmo que o Compose publique outra porta no host. |
| **Pontos de montagem** | Ative **Armazenamento** na aplicação. Informe **Subdiretório do armazenamento** e o **Caminho no container** em cada contêiner que acessará o diretório. |
| **Opções avançadas** | Defina **Comando** e **Argumentos** apenas quando precisar substituir a inicialização que a imagem fornece. Confira a semântica no painel com a imagem utilizada. |

Para incluir outro contêiner, use **Adicionar container**. Nas **Opções avançadas** do contêiner, use **Variáveis de ambiente**, por **Tabela** ou **Texto (.env)**, e **Credenciais e segredos → Adicionar segredo**. Os mesmos grupos na seção **Aplicação** valem para a aplicação inteira. Use o escopo necessário e evite duplicar o mesmo nome entre escopos. Confira a opção de disponibilizar o segredo por variável quando o processo esperar uma variável de ambiente.

Se a aplicação usa PostgreSQL, confira **Visão geral → Endereço interno** na instância do banco em execução antes de criar ou atualizar a aplicação. Repita a verificação após recriação ou substituição, mesmo que o nome do banco no painel seja igual. Quando a senha tiver sido gerada no painel com autorização, mantenha a janela **Guarde seus segredos** do PostgreSQL aberta e configure a aplicação em outra aba, se necessário. Use **Copiar** da Hostnet e cole diretamente no campo protegido do segredo em **Credenciais e segredos** (`DB_PASSWORD` no Mural). Um valor mascarado pode parecer preenchido e falhar na autenticação. Se a transferência direta falhar, peça ao usuário que a faça no painel. [Transferência e validação da senha do PostgreSQL](bancos-e-caches.md#transferir-e-validar-a-senha-do-postgresql)

## Armazenamento, recursos e publicação

1. Em **Credenciais para registro privado de imagens**, preencha domínio, usuário e token de leitura se a imagem exigir autenticação. A visibilidade do registro e a visibilidade HTTP são independentes. [Docker e registros](docker-e-registros.md)
2. Em **Limites de recursos**, ajuste CPU e memória conforme o consumo e a capacidade do plano. Em **Armazenamento**, ative e dimensione o volume quando houver arquivos persistentes. No formulário observado, os mínimos da aplicação eram **0,5 vCPU**, **128 MiB** e **100 MiB** de armazenamento quando ativado. Confira os limites atuais no rodapé.
3. Nas **Opções avançadas** da aplicação, o **Tempo limite de encerramento** observado era de 30 segundos. Ajuste quando o processo precisar de mais tempo e souber concluir tarefas ou liberar recursos ao receber o sinal de parada.
4. Clique em **Continuar para Gerenciador de arquivos**. Ative **Habilita o gerenciador de arquivos** somente quando precisar dessa interface para administrar o volume. O gerenciador exige **Armazenamento** ativado, usuário e senha próprios e recursos adicionais. Os mínimos observados para esse componente eram **0,5 vCPU** e **512 MiB**. A montagem usada pela aplicação é configurada na etapa **Aplicação**.
5. Revise as configurações e clique em **Criar instância**. Se aparecer **Guarde seus segredos** na Aplicação web, salve os valores no local seguro escolhido pelo usuário antes de confirmar essa janela. O aviso informa que os valores deixam de ser exibidos depois que ela fecha. Mantenha a janela de origem do PostgreSQL aberta até confirmar a autenticação nos logs da aplicação e, quando possível, em uma gravação seguida da leitura no banco. Só então confirme **Já guardei os valores** na janela do PostgreSQL, após guardar a senha conforme a orientação do usuário.

## Acompanhar ou editar

Volte a **Instâncias** e abra a aplicação. Use **Visão geral → Endereços e DNS** para conferir o endereço e **Configuração aplicada → Ver configuração completa** ou **Editar configuração** para revisar ou atualizar parâmetros. Use **Logs** para falhas de inicialização ou aplicação, e **Métricas** para conferir pressão de recursos. Se o status estiver **Com problema**, o aviso da **Visão geral** também pode oferecer **Ver os logs**. Valide o acesso e o fluxo funcional solicitado após a aplicação ficar disponível.
