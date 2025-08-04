# **Histórias de Usuário - Organizadores**

**RF001: Acessar o sistema como Organizador**
* **Prioridade:** Alta
* **História de usuário:** Como um organizador, quero me autenticar no sistema utilizando minhas credenciais do SUAP para que eu possa acessar as ferramentas administrativas do campus.
* **Critérios de aceitação:** Dado que estou na página de login, quando informo minhas credenciais válidas do SUAP, então sou autenticado com sucesso e redirecionado ao painel do organizador.

**RF002: Encerrar sessão como Organizador**
* **Prioridade:** Alta
* **História de usuário:** Como um organizador, quero encerrar minha sessão de forma segura para proteger os dados e garantir a integridade da plataforma.
* **Critérios de aceitação:** Dado que estou autenticado, quando clico em "logout", então minha sessão é finalizada e sou redirecionado à tela de login.

**RF003: Gerenciar ciclo de vida das competições**
* **Prioridade:** Alta
* **História de usuário:** Como organizador, quero criar, listar, editar, visualizar e excluir competições para administrar os eventos esportivos do campus.
* **Critérios de aceitação:** Dado que estou autenticado, quando acesso o módulo de competições, então posso realizar todas as operações CRUD de competições.

**RF004: Controlar status e progresso das competições**
* **Prioridade:** Alta
* **História de usuário:** Como organizador, quero marcar competições como iniciadas ou finalizadas para registrar seu progresso e habilitar etapas seguintes.
* **Critérios de aceitação:** Dado que acesso os detalhes da competição, quando altero o status para iniciada ou finalizada, então o sistema registra e atualiza o progresso adequadamente.

**RF005: Acompanhar classificação das competições**
* **Prioridade:** Alta
* **História de usuário:** Como organizador, quero marcar competições como iniciadas ou finalizadas para registrar seu progresso e habilitar etapas seguintes.
* **Critérios de aceitação:** Dado que acesso os detalhes da competição, quando altero o status para iniciada ou finalizada, então o sistema registra e atualiza o progresso adequadamente.

**RF006: Administrar modalidades esportivas do campus**
* **Prioridade:** Alta
* **História de usuário:** Como organizador, quero gerenciar o catálogo de modalidades esportivas para manter atualizados os tipos de esporte disponíveis.
* **Critérios de aceitação:** Dado que estou autenticado, quando acesso o módulo de modalidades, então posso criar, listar, editar, visualizar e excluir modalidades.

**RF007: Visualizar competições por modalidade**
* **Prioridade:** Alta
* **História de usuário:** Como organizador, quero listar todas as competições de uma modalidade para facilitar o planejamento e divulgação.
* **Critérios de aceitação:** Dado que acesso uma modalidade, quando escolho ver as competições associadas, então vejo uma lista filtrada corretamente.

**RF008: Consultar equipes participantes de uma competição**
* **Prioridade:** Alta
* **História de usuário:** Como organizador, quero consultar as equipes inscritas em uma competição para garantir que os participantes estejam corretos.
* **Critérios de aceitação:** Dado que acesso os detalhes de uma competição, quando clico para visualizar as equipes, então vejo a lista completa e atualizada.

**RF009: Estruturar e configurar confrontos da competição**
* **Prioridade:** Alta
* **História de usuário:** Como organizador, quero definir a estrutura da competição (grupos, liga, eliminatórias) para organizar as partidas da competição.
* **Critérios de aceitação:** Dado que estou no painel de competição, quando gero ou visualizo a estrutura, então vejo a composição dos jogos, rodadas e grupos, quando aplicável, gerados.

**RF010: Gerenciar cronograma dos jogos**
* **Prioridade:** Alta
* **História de usuário:** Como organizador, quero gerenciar o cronograma completo dos jogos para coordenar a execução da competição.
* **Critérios de aceitação:** Dado que acesso a competição, quando navego entre rodadas e jogos, então visualizo datas, horários e status de cada partida.

**RF011: Gerenciar andamento e resultados dos jogos**
* **Prioridade:** Alta
* **História de usuário:** Como organizador, quero marcar jogos como iniciados/finalizados e atualizar placares para registrar corretamente os resultados em tempo real.
* **Critérios de aceitação:** Dado que acesso o painel do jogo, quando altero status ou placar, então o sistema atualiza as informações.

**RF012: Visualizar solicitações pendentes do campus**
* **Prioridade:** Alta
* **História de usuário:** Como organizador, quero listar as solicitações pendentes do meu campus para entender e priorizar as demandas.
* **Critérios de aceitação:** Dado que acesso o módulo de solicitações, quando clico na listagem, então vejo a lista de pendências.

**RF013: Aprovar solicitações pendentes**
* **Prioridade:** Alta
* **História de usuário:** Como organizador, quero aprovar uma solicitação pendente para que a ação solicitada pelo aluno seja efetivada no sistema.
* **Critérios de aceitação:** Dado que acesso os detalhes de uma solicitação, quando clico em "aprovar", então a ação é registrada e refletida no sistema.

**RF014: Rejeitar solicitações pendentes**
* **Prioridade:** Alta
* **História de usuário:** Como organizador, quero rejeitar uma solicitação pendente com a opção de fornecer um motivo para impedir alterações inadequadas e comunicar a decisão ao solicitante.
* **Critérios de aceitação:** Dado que acesso os detalhes de uma solicitação, quando clico em "rejeitar" e informo um motivo, então a solicitação é negada e o aluno é notificado.

**RF015: Visualizar detalhes de uma solicitação**
* **Prioridade:** Alta
* **História de usuário:** Como organizador, quero verificar os detalhes de uma solicitação, para que possa decidir aprovar ou negar a solicitação com base nos dados.
* **Critérios de aceitação:** Dado que acesso a lista de solicitações, quando clico sobre uma solicitação, então vejo as informações relativas a essa solicitação e posso escolher "Negar" ou "Aprovar".

**RF016: Inserir comentários sobre lances dos jogos**
* **Prioridade:** Média
* **História de usuário:** Como organizador, quero inserir comentários sobre os lances dos jogos para enriquecer a experiência dos alunos que acompanham.
* **Critérios de aceitação:** Dado que estou na tela de um jogo, quando insiro um comentário com tempo e descrição, então ele é exibido aos espectadores do jogo.

**RF017: Consultar histórico de atividades**
* **Prioridade:** Média
* **História de usuário:** Como organizador, quero visualizar os logs de auditoria do meu campus para monitorar ações relevantes e manter rastreabilidade.
* **Critérios de aceitação:** Dado que estou autenticado, quando acesso o módulo de auditoria, então visualizo os registros do meu campus.

**RF018: Analisar detalhes de um log específico**
* **Prioridade:** Média
* **História de usuário:** Como organizador, quero acessar os detalhes completos de um log para entender melhor o evento registrado.
* **Critérios de aceitação:** Dado que acesso a lista de logs, quando seleciono um registro, então vejo todos os detalhes da operação.

# **Histórias de usuário - Alunos**

**RF019: Acessar o sistema como Aluno**
* **Prioridade:** Alta
* **História de usuário:** Como aluno, quero me autenticar no sistema utilizando minhas credenciais do SUAP para que eu possa acessar as funcionalidades do sistema relativas ao aluno.
* **Critérios de aceitação:** Dado que estou na página de login, quando informo minhas credenciais válidas do SUAP, então sou autenticado com sucesso e redirecionado ao painel do aluno.

**RF020: Encerrar sessão como Aluno**
* **Prioridade:** Alta
* **História de usuário:** Como aluno, quero encerrar minha sessão de forma segura para proteger minhas informações e evitar acessos não autorizados.
* **Critérios de aceitação:** Dado que estou autenticado, quando clico no botão de logout, então minha sessão é encerrada e sou redirecionado à tela de login.

**RF021: Gerenciar participação e dados da minha equipe**
* **Prioridade:** Alta
* **História de usuário:** Como aluno, quero solicitar criação, atualização dos membros ou exclusão da minha equipe para manter as informações corretas para participação nas competições.
* **Critérios de aceitação:** Dado que estou autenticado como representante, quando envio uma solicitação de criação, edição ou exclusão de equipe, então a solicitação é registrada para aprovação de um organizador.

**RF022: Administrar os membros da minha equipe**
* **Prioridade:** Alta
* **História de usuário:** Como aluno, quero visualizar e solicitar alterações na lista de membros da equipe para manter o elenco atualizado.
* **Critérios de aceitação:** Dado que acesso os dados da minha equipe, quando visualizo ou solicito adições/remoções de membros, então vejo a lista atualizada ou tenho a solicitação registrada para avaliação.

**RF023: Visualizar informações sobre modalidades e competições do campus**
* **Prioridade:** Alta
* **História de usuário:** Como aluno, quero consultar modalidades e competições do meu campus para me manter atualizado sobre eventos esportivos e oportunidades de participação.
* **Critérios de aceitação:** Dado que estou autenticado, quando navego pelo catálogo de modalidades e competições, então vejo informações completas, como jogos, grupos e classificação.

**RF024: Acompanhar o placar dos jogos em tempo real**
* **Prioridade:** Alta
* **História de usuário:** Como aluno, quero visualizar o placar dos jogos em tempo real para acompanhar o andamento mesmo sem estar presente fisicamente.
* **Critérios de aceitação:** Dado que um jogo está em andamento, quando acesso a página do jogo, então vejo o placar sendo atualizado em tempo real.

**RF025: Interagir em um chat durante as partidas**
* **Prioridade:** Alta
* **História de usuário:** Como aluno, quero interagir com outros espectadores em um chat durante os jogos para comentar os lances e compartilhar a emoção do jogo.
* **Critérios de aceitação:** Dado que estou visualizando um jogo, quando abro a seção de chat, então posso enviar e ler mensagens em tempo real.

**RF026: Sincronizar agenda de jogos com Google Calendar**
* **Prioridade:** Média
* **História de usuário:** Como aluno, quero sincronizar os jogos das minhas equipes com o Google Agenda para organizar melhor minha agenda esportiva e pessoal.
* **Critérios de aceitação:** Dado que estou autenticado, quando autorizo a sincronização, então os jogos da minha equipe são adicionados ao meu Google Agenda.