# Executar o deploy no painel

## Abrir o painel

Use a aba do painel da Hostnet já aberta, quando disponível. Se o painel ainda não estiver no navegador, abra o [acesso direto ao App Cloud](https://painel.hostnet.com.br/app-cloud). Use a [página principal do Painel de Controle da Hostnet](https://painel.hostnet.com.br/) se precisar entrar pelo início do painel ou se o acesso direto não carregar.

Se o painel pedir autenticação, peça ao usuário que entre na conta pelo navegador. Após o acesso, confirme o domínio no seletor antes de navegar para um projeto ou executar alterações.

## Selecionar o domínio da conta

No [Painel de Controle da Hostnet](https://painel.hostnet.com.br/), abra o seletor no canto superior direito, junto ao domínio e ao plano ativos. Confira a lista de sites inteira antes de concluir que há um único domínio. Limpe **Filtrar sites** se houver um filtro ativo e percorra a lista quando houver rolagem. O domínio selecionado aqui identifica a conta de hospedagem no painel. O domínio público da aplicação é definido em outra etapa.

- **Um domínio:** se pertencer a uma conta **App Cloud** e corresponder ao destino pedido, prossiga sem pedir confirmação da conta. Se o plano for de outro tipo, informe que o deploy exige uma conta **App Cloud**. Se o domínio indicado pelo usuário não estiver disponível, peça que abra a conta correta.
- **Vários domínios:** pergunte ao usuário qual domínio quer usar, mesmo que só um deles pareça ter App Cloud. Se ele já indicou o domínio, use essa escolha. Considere o tipo de plano exibido no seletor e confirme o domínio e o plano ativos após selecioná-lo. Um rótulo **Plano Cloud** genérico não comprova que a conta seja **App Cloud**.
- **Domínio escolhido sem App Cloud ou tipo incerto:** se estiver confirmado que o plano é de outro tipo, explique que o deploy exige uma conta **App Cloud** e peça outro domínio elegível. Se o plano estiver indefinido, confirme pelo painel antes de prosseguir. Aguarde a definição do destino antes de escolher um projeto ou executar mudanças de deploy.

## Levantar os dados do deploy

Antes de publicar ou alterar qualquer configuração, verifique o que a análise e o painel já informam. Peça em conjunto os dados necessários que faltarem, como conta e ambiente de destino, imagem e registro, domínio desejado, dependências, e-mails obrigatórios e acesso a credenciais. Para senhas e tokens, oriente o preenchimento direto no serviço ou confirme com o usuário se a geração pelo serviço pode ser usada. Aguarde antes de executar etapas que dependem das respostas. Dados criados pelo próprio App Cloud como resultado do deploy, a exemplo do endereço interno de um banco, devem ser lidos no painel quando estiverem disponíveis.

Restrinja as mudanças à aplicação e às dependências necessárias ao deploy ou à atualização. Antes de qualquer exclusão, contratação de recursos ou serviços, ou criação de conta em outro site, obtenha autorização explícita para aquela ação. Isso vale também para correções, limpeza após falha e tentativas de liberar capacidade. Caso a execução possa continuar sem a ação, preserve os recursos e avance com as etapas independentes.

## Escolher ou criar o projeto

Com o domínio App Cloud confirmado no seletor, abra **App Cloud → Projetos → Seus projetos**. Observe os projetos existentes e a coluna **Projetos** em **Recursos do plano**.

- **Sem projetos:** depois de conferir que o plano comporta o deploy, use **Crie seu primeiro projeto → Criar projeto**. Confira o domínio ou nome apresentado pelo painel. Se for obrigatório fornecer um nome e ele ainda não estiver definido, peça-o ao usuário. Se a criação exigir qualquer contratação, solicite autorização específica antes de prosseguir.
- **Com projetos:** se o pedido já fixar o destino, confira-o no painel e prossiga conforme essa escolha. Se o destino estiver em aberto e houver vaga, apresente os projetos existentes e pergunte se deve usar um deles ou criar um novo. Se o plano estiver no limite, apresente os projetos disponíveis para escolha e informe que o plano atual não comporta outro projeto.
- **Novo projeto escolhido:** use **Novo projeto → Criar novo projeto**. Preencha **Nome do projeto**, confira **Domínio do projeto** e clique em **Criar projeto**. O formulário observado aceitava até 59 caracteres, começava com uma letra minúscula e permitia letras minúsculas, números e hífens. A criação fixa o nome e o endereço. Confirme as regras exibidas na sessão atual.

## Conferir a capacidade do plano

Em **Recursos do plano**, registre os valores disponíveis para CPU, memória e armazenamento, além das vagas de projeto. Esses recursos são compartilhados entre os projetos do site. Use o saldo exibido, mesmo se o projeto escolhido estiver vazio. Se for reutilizar uma instância, confira também a capacidade que ela tem para absorver a carga e o espaço que ainda tem disponível. Use **Métricas** quando houver histórico útil, pois uso medido e recursos reservados respondem a perguntas diferentes.

Some CPU, memória e armazenamento da instalação completa, incluindo aplicação web, workers, bancos, caches, volumes e componentes opcionais habilitados, como pgAdmin ou gerenciador de arquivos. Inclua a capacidade temporária se o plano de atualização exigir instâncias em paralelo. Para uma instância existente, calcule o acréscimo sobre a reserva atual sem contar os mesmos recursos duas vezes. Compare em unidades equivalentes, distinguindo MiB e GiB, e confira os mínimos e as reservas efetivas no rodapé dos formulários antes de criar. Confirme também limites de tráfego se forem relevantes ao uso informado.

Para cada recurso, anote **disponível**, **necessário para o deploy** e **saldo estimado após o deploy**. Se faltar capacidade ou o painel não permitir confirmá-la, informe o valor faltante ou desconhecido e suspenda a criação de instâncias até resolver o ponto. Apresente os ajustes de arquitetura que preservem os requisitos. Para contratar recursos ou excluir instâncias existentes, aguarde autorização específica do usuário para a ação.

## Diagnosticar e corrigir falhas

1. Abra **Projeto → Instâncias → instância afetada → Logs**. Se o status for **Com problema**, use também **Visão geral → Ver os logs** quando o aviso oferecer esse atalho. Use os logs do projeto para correlacionar mensagens entre instâncias e os da instância para isolar o componente ou contêiner. Anote o horário e a primeira mensagem relevante. Oculte dados pessoais e credenciais ao registrar trechos.
2. Diferencie falha de pull da imagem, falha de inicialização ou de porta, problema de conexão com dependências e falha de persistência. Compare o log com **Configuração aplicada**, com o código e com o estado dos serviços dependentes. Por exemplo, para `getaddrinfo ENOTFOUND` no PostgreSQL, confira o **Endereço interno** do banco, em vez de usar a URL do pgAdmin. Para permissões de escrita, confira usuário do processo, caminho e montagem antes de alterar qualquer permissão.
3. Aplique a menor correção que resolva a causa identificada e caiba no escopo autorizado. Use **Editar configuração** quando o ajuste for no painel. Se a causa estiver na imagem e o pedido permitir mudar e republicar o código, teste a correção e publique nova tag antes de editar a instância. Preserve os dados durante as tentativas e evite recriar o serviço como forma de diagnóstico. Reavalie o plano se a correção envolver migração irreversível, alteração de exposição ou risco de perda de dados.
4. Confira o estado após a correção, volte aos logs e execute novamente o teste que falhou. Antes de repetir uma operação interrompida, confira se a instância já foi criada ou se a mudança já foi aplicada. Se não houver evidência suficiente, acesso ou correção autorizada, documente a mensagem, o que foi verificado, o estado atual e o ponto que impede continuar.

Para o PostgreSQL, confira o **Endereço interno** da instância em execução antes de iniciar ou atualizar a aplicação. Confira novamente após recriar ou substituir o banco, mesmo com o mesmo nome no painel. Se a aplicação alcançar o banco e receber uma rejeição de autenticação, preserve **Guarde seus segredos** do PostgreSQL quando estiver aberta. Confira host, porta, usuário, nome do banco e o vínculo do segredo, inclusive o nome, o escopo e a variável que a aplicação espera. Um campo protegido preenchido pode conter um valor mascarado. Se precisar refazer a transferência, use **Copiar** da Hostnet e cole diretamente no campo de destino ou peça que o usuário faça isso no painel. Depois, revise os logs e faça uma gravação e leitura reais quando o aplicativo permitir, antes de confirmar **Já guardei os valores** na origem. Obtenha autorização específica se a recuperação exigir excluir ou recriar a instância. [Procedimento de transferência e validação](bancos-e-caches.md#transferir-e-validar-a-senha-do-postgresql)

## Relatório de instalação

Entregue um relatório mesmo quando a execução ficar incompleta. Use o arquivo ou destino indicado no pedido. Se o destino estiver em aberto e a pasta do projeto for gravável, salve um Markdown `deploy-app-cloud.md` na raiz do projeto da aplicação. Se esse arquivo já existir, use um nome com data e hora para preservar o anterior, salvo se o usuário pedir para atualizá-lo. Se não puder salvar na pasta, entregue o relatório no chat.

- **Destino e resultado.** Data, ambiente, projeto e domínio, se o projeto foi criado ou reutilizado e se o deploy foi concluído, parcial ou bloqueado.
- **Configuração aplicada.** Instâncias e contêineres, imagens com tags, portas e visibilidade, serviços dependentes e endpoints apropriados ao público do relatório. Liste nomes e escopos das variáveis e segredos necessários, sem valores sensíveis.
- **Capacidade e dados.** Recursos livres antes do deploy, reservas instaladas e saldo após a execução, identificando medições ou estimativas. Inclua os volumes, pontos de montagem e a estratégia de preservação e backup dos dados.
- **Incidentes e testes.** Erros observados, causas identificadas e correções. Indique o que o painel mostrou e o que foi confirmado por testes de acesso, conexão, funcionamento e persistência. Registre verificações pendentes e o procedimento de atualização ou reversão aplicável.
