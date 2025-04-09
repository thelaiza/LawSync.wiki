### Requisitos Funcionais

| ID      | Descrição                                                                                                                               |
| :------ | :--------------------------------------------------------------------------------------------------------------------------------------- |
| `RF001` | O sistema deve permitir o cadastro, login e logout de usuários (advogados e secretários).                                               |
| `RF002` | Usuários autenticados podem cadastrar, editar e excluir compromissos.                                                                  |
| `RF003` | Cada compromisso deve conter data, horário, título e descrição.                                                                         |
| `RF004` | Secretários podem visualizar e editar todos os compromissos; advogados apenas os seus próprios.                                         |
| `RF005` | Os compromissos devem ser exibidos em um calendário interativo.                                                                        |
| `RF006` | Deve ser possível filtrar compromissos por advogado e data.                                                                              |
| `RF007` | Ao cadastrar um compromisso, o usuário deve poder especificar o advogado responsável (para secretários).                                |
| `RF008` | O sistema deve exibir o nome do advogado responsável em cada compromisso visualizado.                                                  |
| `RF009` | O calendário deve permitir a navegação por meses.                                                                                       |
| `RF010` | Ao editar um compromisso, o usuário deve ser capaz de alterar a data, horário, título, descrição e o advogado responsável (para secretários). |
| `RF011` | O sistema deve impedir o cadastro de compromissos com horários inválidos (ex: horário de fim anterior ao horário de início).             |

### Requisitos Não Funcionais

| ID      | Descrição                                                                               |
| :------ | :-------------------------------------------------------------------------------------- |
| `RNF001` | Autenticação de usuários utilizando JWT (JSON Web Token).                               |
| `RNF002` | Logs de atividades para monitoramento de alterações nos compromissos.                   |
| `RNF003` | O sistema deve suportar múltiplos acessos simultâneos sem degradação de desempenho. |
| `RNF004` | Interface responsiva para acesso via desktop.                                           |
| `RNF005` | Fluxo de navegação intuitivo para facilitar a marcação e gerenciamento de compromissos. |
| `RNF006` | O tempo de resposta para a maioria das operações deve ser inferior a 2 segundos.      |

## 📜 Histórias de Usuário

### Advogado

> "Como advogado, eu quero **visualizar minha agenda em um calendário** para que eu possa acompanhar meus compromissos."

**Critérios de Aceitação:**

* ✅ O advogado deve conseguir visualizar seus compromissos em um calendário interativo, com opções de visualização por mês.
* 🗓️ Cada compromisso deve exibir data, horário, título e descrição.
* 🔎 O advogado deve poder filtrar seus compromissos por data.
* ✏️ O advogado deve poder cadastrar, editar e excluir seus próprios compromissos.

### Secretário

> "Como secretário, eu quero **gerenciar a agenda de todos os advogados** para que eu possa organizar os compromissos do escritório."

**Critérios de Aceitação:**

* ✅ O secretário deve ter acesso a um calendário interativo que exibe os compromissos de todos os advogados, com opções de visualização por mês.
* 🧑‍⚖️ Cada compromisso deve exibir data, horário, título, descrição e o nome do advogado responsável.
* 🔎 O secretário deve poder filtrar os compromissos por advogado.
* ➕ O secretário deve poder cadastrar novos compromissos, especificando o advogado responsável, data, horário, título e descrição.
* ✂️ O secretário pode editar ou excluir qualquer compromisso.

## 💼 Casos de Uso

### Autenticação de Usuário

1.  ➡️ O usuário acessa a página de login.
2.  ➡️ O usuário insere suas credenciais (e-mail e senha).
3.  ✅ O sistema verifica as credenciais e autentica o usuário.
4.  ➡️ O usuário é redirecionado para a interface correspondente ao seu perfil.

    * **Alternativo:** ❌ Credenciais inválidas: o sistema exibe uma mensagem de erro.
    * **Alternativo:** ❓ Esqueceu a senha: pode solicitar uma redefinição (este fluxo pode ser um requisito futuro).

### Gerenciamento de Usuários

1.  ➡️ O administrador (ou um secretário com permissão) acessa a área de gerenciamento de usuários.
2.  ➕ O administrador clica na opção de cadastrar um novo usuário.
3.  ➡️ O administrador informa nome, e-mail, senha e tipo de usuário (advogado ou secretário).
4.  ✅ O sistema valida os dados e cadastra o novo usuário.

    * **Alternativo:** ⚠️ Erro na entrada de dados (ex: e-mail já existente): o sistema notifica o administrador.

### Cadastro de Compromisso

**Fluxo Principal (Advogado):**

1.  ➡️ O advogado acessa sua agenda no calendário.
2.  ➕ O advogado seleciona uma data e horário ou clica em um botão de "Novo Compromisso".
3.  ➡️ O sistema exibe um formulário para preencher os detalhes do compromisso: data, horário de início, horário de fim, título e descrição.
4.  ✅ O advogado preenche os campos e salva o compromisso.

**Fluxo Principal (Secretário):**

1.  ➡️ O secretário acessa a área de gestão de agendas.
2.  ➕ O secretário seleciona uma data e horário no calendário de um advogado específico ou clica em um botão de "Novo Compromisso".
3.  ➡️ O sistema exibe um formulário para preencher os detalhes do compromisso: advogado responsável, data, horário de início, horário de fim, título e descrição.
4.  ✅ O secretário preenche os campos e salva o compromisso.

**Fluxo Alternativo (Cadastro de Compromisso):**

* ⚠️ Caso os horários sejam inválidos (fim anterior ao início), o sistema exibe uma mensagem de erro.
* ⚠️ Caso algum campo obrigatório não seja preenchido, o sistema notifica o usuário.

### Edição de Compromisso

**Fluxo Principal (Advogado):**

1.  ➡️ O advogado visualiza sua agenda no calendário.
2.  ✏️ O advogado clica no compromisso que deseja editar.
3.  ➡️ O sistema exibe um formulário com os detalhes do compromisso.
4.  ✏️ O advogado modifica os campos desejados (data, horário, título, descrição).
5.  ✅ O advogado salva as alterações.

**Fluxo Principal (Secretário):**

1.  ➡️ O secretário visualiza a agenda no calendário.
2.  ✏️ O secretário clica no compromisso que deseja editar.
3.  ➡️ O sistema exibe um formulário com os detalhes do compromisso, incluindo o advogado responsável.
4.  ✏️ O secretário modifica os campos desejados (advogado responsável, data, horário, título, descrição).
5.  ✅ O secretário salva as alterações.

**Fluxo Alternativo (Edição de Compromisso):**

* ⚠️ Caso haja algum problema ao salvar as alterações, o sistema notifica o usuário.

### Exclusão de Compromisso

**Fluxo Principal (Advogado):**

1.  ➡️ O advogado visualiza sua agenda no calendário.
2.  🗑️ O advogado clica no compromisso que deseja excluir.
3.  ➡️ O sistema exibe uma mensagem de confirmação para a exclusão.
4.  ✅ O advogado confirma a exclusão.

**Fluxo Principal (Secretário):**

1.  ➡️ O secretário visualiza a agenda no calendário.
2.  🗑️ O secretário clica no compromisso que deseja excluir.
3.  ➡️ O sistema exibe uma mensagem de confirmação para a exclusão.
4.  ✅ O secretário confirma a exclusão.

### Visualização de Compromissos no Calendário

**Fluxo Principal:**

1.  ➡️ O usuário (advogado ou secretário) acessa a área da agenda.
2.  🗓️ O sistema carrega e exibe os compromissos no calendário, mostrando data, horário e título de cada compromisso.
3.  ➡️ O usuário pode navegar pelo calendário utilizando controles de navegação (próximo mês, anterior).
4.  🔍 Ao clicar em um compromisso, o sistema exibe os detalhes completos (data, horário, título, descrição e advogado responsável).

### Filtragem de Compromissos

**Fluxo Principal (Secretário):**

1.  ➡️ O secretário acessa a área da agenda.
2.  🔎 O secretário localiza os campos de filtro (dropdown para seleção de advogado e um seletor de data).
3.  ➡️ O secretário seleciona um advogado e/ou uma data.
4.  ✅ O sistema atualiza o calendário para exibir apenas os compromissos que correspondem aos critérios de filtro.
5.  ➡️ O secretário pode remover os filtros para visualizar todos os compromissos novamente.

**Fluxo Principal (Advogado):**

1.  ➡️ O advogado acessa sua agenda.
2.  🔎 O advogado localiza o seletor de data.
3.  ➡️ O advogado seleciona uma data.
4.  ✅ O sistema atualiza o calendário para exibir apenas os seus compromissos naquela data.
5.  ➡️ O advogado pode remover o filtro para visualizar sua agenda completa.