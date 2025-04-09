# Agenda Jurídica - Documentação

## 📋 Requisitos

### Requisitos Funcionais

| ID       | Descrição                                                                                  |
|----------|--------------------------------------------------------------------------------------------|
| `RF001`  | O sistema deve permitir o cadastro, login e logout de advogados.                           |
| `RF002`  | Advogados autenticados podem cadastrar, editar e excluir seus próprios compromissos.       |
| `RF003`  | Cada compromisso deve conter data, horário, título e descrição.                            |
| `RF004`  | Os compromissos devem ser exibidos em um calendário interativo.                            |
| `RF005`  | Deve ser possível filtrar compromissos por data.                                           |
| `RF006`  | O calendário deve permitir a navegação por meses.                                          |
| `RF007`  | O sistema deve impedir o cadastro de compromissos com horários inválidos.                  |

### Requisitos Não Funcionais

| ID       | Descrição                                                                                  |
|----------|--------------------------------------------------------------------------------------------|
| `RNF001` | Autenticação de usuários utilizando JWT.                                                   |
| `RNF002` | Logs de atividades para monitoramento de alterações nos compromissos.                      |
| `RNF003` | Suportar múltiplos acessos simultâneos sem degradação de desempenho.                       |
| `RNF004` | Interface responsiva para desktop.                                                         |
| `RNF005` | Fluxo de navegação intuitivo para gerenciamento de compromissos.                           |
| `RNF006` | Tempo de resposta inferior a 2 segundos para operações principais.                         |

## 👤 Histórias de Usuário

### Advogado

> "Como advogado, quero **visualizar e gerenciar minha agenda em um calendário** para acompanhar meus compromissos."

**Critérios de Aceitação:**
- ✅ Visualizar compromissos em calendário interativo (visualização mensal)
- 🗓️ Cada compromisso exibe: data, horário, título e descrição
- 🔎 Poder filtrar compromissos por data
- ✏️ Cadastrar, editar e excluir meus próprios compromissos

## ⚙️ Casos de Uso

### Autenticação

1. ➡️ Acessa página de login
2. ➡️ Insere e-mail e senha
3. ✅ Sistema autentica e redireciona para a agenda
   - ❌ Alternativo: Credenciais inválidas → mensagem de erro

### Cadastro de Compromisso

**Fluxo Principal:**
1. ➡️ Advogado acessa sua agenda
2. ➕ Clica em "Novo Compromisso" ou seleciona data/horário
3. ➡️ Preenche: data, horários, título e descrição
4. ✅ Salva o compromisso

**Fluxos Alternativos:**
- ⚠️ Horários inválidos → mensagem de erro
- ⚠️ Campos obrigatórios não preenchidos → notificação

### Edição de Compromisso

**Fluxo Principal:**
1. ➡️ Visualiza agenda no calendário
2. ✏️ Clica no compromisso para editar
3. ➡️ Modifica campos desejados
4. ✅ Salva alterações

### Exclusão de Compromisso

**Fluxo Principal:**
1. ➡️ Visualiza agenda no calendário
2. 🗑️ Clica no compromisso para excluir
3. ➡️ Confirma a exclusão
4. ✅ Compromisso é removido

### Visualização no Calendário

**Fluxo Principal:**
1. ➡️ Acessa a área da agenda
2. 🗓️ Sistema exibe compromissos no calendário
3. 🔍 Clica em compromisso para ver detalhes completos
4. ◀️ ▶️ Navega entre meses

### Filtragem de Compromissos

**Fluxo Principal:**
1. ➡️ Acessa sua agenda
2. 🔎 Seleciona data no filtro
3. ✅ Calendário exibe apenas compromissos daquela data
4. ➡️ Remove filtro para ver agenda completa