# Módulos e Componentes

**1. Módulo: Autenticação**
> Responsável por autenticar usuários e manter sessões seguras.

**🔹 Componentes:**
> LoginForm: formulário de login.

> JWTService: geração e validação de tokens JWT.

> AuthMiddleware: middleware para proteger rotas.

> SessionRedirector: redirecionamento de usuários após login com base no tipo (advogado/secretário).

> PasswordRecovery (futuro): solicitação de redefinição de senha.

***

**2. Módulo: Gerenciamento de Usuários**
> Permite CRUD de usuários.

**🔹 Componentes:**
> UserList: exibe todos os usuários cadastrados.

> UserForm: formulário para criação/edição de usuários.

> UserService: lida com lógica de criação, leitura, atualização e exclusão.

> RoleSelector: escolha de tipo de usuário no cadastro.

> ValidationNotifier: alerta de erros (ex: e-mail já existente).

***

**3. Módulo: Calendário e Compromissos**
> O coração do sistema: exibição e gestão de compromissos jurídicos.

**🔹 Componentes:**
> CalendarView: exibe o calendário interativo.

> AppointmentCard: exibe informações resumidas no calendário (data, horário, título).

> AppointmentModal: modal com detalhes e ações (editar/excluir).

> NewAppointmentForm: formulário de criação de compromisso.

> EditAppointmentForm: formulário de edição.

> AppointmentService: lógica de CRUD de compromissos.

> AppointmentValidator: validações como data/hora inválida.

***

**4. Módulo: Filtragem e Busca**
> Filtra compromissos por advogado, data e status.

**🔹 Componentes:**
> DateFilter: seletor de datas.

> LawyerFilter: dropdown de advogados.

> ResetFilterButton: remove filtros aplicados.

> FilteredAppointmentsList: lista de compromissos atualizada.

***

**5. Módulo: Notificações**
> Gerencia alertas automáticos para os usuários.

**🔹 Componentes:**
> EmailNotifier: envio de lembretes por e-mail.

> NotificationScheduler: agendamento de notificações baseado na data do compromisso.

> UserNotificationPreferences (futuro): configurações de recebimento.

***

**6. Módulo: Histórico e Logs**
> Auditoria e rastreabilidade das ações realizadas no sistema.

**🔹 Componentes:**
> LogTracker: registra alterações nos compromissos.

> HistoryViewer (admin): visualização dos logs.

> LogExporter (futuro): exportação de logs em CSV/PDF.

***

**7. Módulo: Interface e Navegação**
> Responsável pelo layout e experiência do usuário.

**🔹 Componentes:**
> SidebarMenu: menu de navegação lateral (agenda, usuários, configurações).

> Header: barra superior com informações do usuário logado.

> ResponsiveWrapper: adapta o layout para dispositivos desktop/tablet.

> PageWrapper: encapsula conteúdo principal com estilo uniforme.

> ErrorToast: exibe mensagens de erro e sucesso.

> PageNotFound: rota para páginas inexistentes.

***

**8. Módulo: Backend API**
> Gerencia todas as requisições e persistência de dados.

**🔹 Componentes:**
> UserController: endpoints de gerenciamento de usuários.

> AuthController: endpoints de login e autenticação.

> AppointmentController: endpoints de compromissos.

> NotificationController: endpoints de notificações (caso haja).

> LogController: endpoints de histórico e auditoria.

> MiddlewareAuth: valida JWT nas rotas privadas.

> RateLimiter: limita acessos consecutivos ao sistema.

***

**9. Módulo: Banco de Dados**
> Estrutura relacional para armazenar informações.

**🔹 Tabelas:**
> usuarios (id, nome, email, senha_hash, tipo_usuario)

> compromissos (id, data, horario_inicio, horario_fim, titulo, descricao, advogado_id)

> logs (id, usuario_id, acao, data_hora)

> tokens (id, usuario_id, jwt_token, expiracao)

> (futuro): notificacoes, recuperacao_senha

