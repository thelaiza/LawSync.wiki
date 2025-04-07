### Requisitos Funcionais

| ID      | Descrição                                                                 |
| :------ | :------------------------------------------------------------------------- |
| `RF001` | Permitir o cadastro, edição e exclusão de advogados, secretários e clientes. |
| `RF002` | Diferentes níveis de acesso (advogado, secretário, cliente).                |
| `RF003` | Autenticação via login e senha segura.                                    |
| `RF004` | Advogado pode visualizar e editar seus próprios compromissos.               |
| `RF005` | Secretário pode visualizar e gerenciar agendas de todos os advogados.      |
| `RF006` | Cliente pode visualizar e confirmar seus compromissos.                    |
| `RF007` | Envio automático de notificações por e-mail para lembrar os clientes.    |
| `RF008` | Clientes podem confirmar ou cancelar compromissos.                         |
| `RF009` | Advogados e secretários visualizam o status de confirmação.               |
| `RF010` | Filtragem por advogado, período e status do compromisso.                  |

### Requisitos Não Funcionais

| ID       | Descrição                                                               |
| :------- | :---------------------------------------------------------------------- |
| `RNF001` | Autenticação de usuários utilizando JWT (JSON Web Token).               |
| `RNF002` | Logs de atividades para monitoramento de alterações na agenda.          |
| `RNF003` | Suporte a múltiplos acessos simultâneos sem degradação de desempenho. |
| `RNF004` | Disponibilidade de 99.9% do tempo (SLA de alta disponibilidade).       |
| `RNF005` | Backup diário do banco de dados.                                       |
| `RNF006` | Interface responsiva para acesso via desktop.                           |
| `RNF007` | Fluxo de navegação intuitivo.                                          |

## 📜 Histórias de Usuário

### Advogado

> "Como advogado, eu quero **visualizar e editar minha agenda** para que eu possa organizar meus compromissos de forma eficiente."

**Critérios de Aceitação:**

* ✅ O advogado deve conseguir visualizar sua agenda em uma interface intuitiva e clara.
* ✏️ O sistema deve permitir a edição de compromissos (data, horário, descrição).
* 📝 Deve ser possível adicionar notas internas aos compromissos.
* 🔎 O advogado deve poder filtrar compromissos por data, tipo e status (pendente, confirmado, cancelado).

### Cliente

> "Como cliente, eu quero **receber notificações e confirmar meus compromissos** para garantir minha presença na consulta jurídica."

**Critérios de Aceitação:**

* 📧 O cliente deve receber um e-mail com detalhes do compromisso.
* 🔗 Deve haver um link para confirmação ou cancelamento do compromisso.
* ✔️ O sistema deve registrar a confirmação ou cancelamento na agenda do advogado.
* ⏰ Se o cliente não confirmar, o sistema deve enviar um lembrete automático.

## 💼 Casos de Uso

### Autenticação de Usuário

1.  ➡️ O usuário acessa a página de login.
2.  ➡️ O usuário insere suas credenciais (e-mail e senha).
3.  ✅ O sistema verifica as credenciais e autentica o usuário.
4.  ➡️ O usuário é redirecionado para a interface correspondente ao seu perfil.

    * **Alternativo:** ❌ Credenciais inválidas: o sistema exibe uma mensagem de erro.
    * **Alternativo:** ❓ Esqueceu a senha: pode solicitar uma redefinição.

### Gerenciamento de Usuários

1.  ➡️ O administrador acessa a área de gerenciamento de usuários.
2.  ➕ O administrador pode cadastrar um novo usuário (nome, e-mail, senha, tipo).
3.  ✏️ O administrador pode editar os dados de um usuário existente.
4.  🗑️ O administrador pode excluir um usuário do sistema.
5.  ✔️ O sistema confirma a operação e atualiza a base de dados.

    * **Alternativo:** ⚠️ Erro na entrada de dados: o sistema notifica o administrador.

### Visualização e Edição de Compromissos pelo Advogado

1.  ➡️ O advogado acessa sua agenda.
2.  🗓️ O sistema exibe os compromissos agendados.
3.  🔎 O advogado pode filtrar os compromissos por data, status ou tipo.
4.  ✏️ O advogado pode editar um compromisso (data, horário, descrição).
5.  ✔️ O sistema confirma a alteração e notifica os envolvidos.

    * **Alternativo:** ❌ Edição inválida: o sistema exibe uma mensagem de erro.

### Gerenciamento de Agendas pelos Secretários

1.  ➡️ O secretário acessa a área de gestão de agendas.
2.  🗓️ O sistema exibe as agendas de todos os advogados.
3.  🔎 O secretário pode buscar compromissos por advogado, cliente, data e status.
4.  ➕ O secretário pode agendar novos compromissos (advogado, cliente, data, horário).
5.  ✂️ O secretário pode editar ou cancelar compromissos com justificativa.
6.  ✔️ O sistema confirma as operações e notifica os envolvidos.

    * **Alternativo:** ⚠️ Erro na entrada de dados: o sistema exibe uma mensagem de erro.

### Confirmação de Compromissos pelos Clientes

1.  📧 O sistema envia um e-mail com o link para confirmação.
2.  🔗 O cliente acessa o link e visualiza os detalhes do compromisso.
3.  👍 O cliente pode confirmar o compromisso.
4.  👎 O cliente pode cancelar o compromisso.
5.  ✔️ O sistema registra a resposta e notifica os envolvidos.

    * **Alternativo:** ⏰ Cliente não responde: o sistema pode reenviar a notificação.

### Notificações Automáticas

1.  ⏰ O sistema identifica eventos importantes (próximos compromissos, mudanças).
2.  📧 O sistema envia notificações por e-mail para os usuários envolvidos.
3.  ✅ O usuário recebe a notificação e pode tomar a ação necessária.

    * **Alternativo:** ⚠️ Falha no envio: o sistema tenta reenviar a notificação.