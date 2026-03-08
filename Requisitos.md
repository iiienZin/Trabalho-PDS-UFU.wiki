# Requisitos

As **histórias de usuário do projeto** e os **requisitos não funcionais** definidos durante o desenvolvimento do sistema.

O backlog do projeto foi organizado utilizando a metodologia **Scrum**, sendo dividido em **4 sprints** com um total de **8 histórias de usuário**.

---

# Histórias do Usuário

| ID | História de Usuário | Sprint | Status |
|----|---------------------|--------|--------|
| US01 | Como usuário leigo, quero abrir a aplicação para acessar o sistema. | Sprint 1 | Entregue |
| US02 | Como usuário leigo, quero clicar em um botão para iniciar uma análise do sistema. | Sprint 1 | Entregue |
| US03 | Como usuário leigo, quero visualizar o uso de CPU para entender o desempenho do computador. | Sprint 2 | Entregue |
| US04 | Como usuário leigo, quero visualizar o uso de memória RAM para saber se o computador está lento. | Sprint 2 | Entregue |
| US05 | Como usuário leigo, quero liberar espaço no computador para melhorar o desempenho do sistema. | Sprint 3 | Entregue |
| US06 | Como usuário leigo, quero registrar as análises realizadas para consulta futura. | Sprint 3 | Entregue |
| US07 | Como usuário leigo, quero visualizar um estado geral do sistema para entender rapidamente a situação do computador. | Sprint 4 | Entregue |
| US08 | Como usuário leigo, quero que o sistema seja fácil e seguro de usar. | Sprint 4 | Entregue |

---

# Detalhamento das Histórias

## US01 — Abrir aplicação

**Descrição**

Permitir que o usuário consiga abrir o sistema e visualizar a interface principal.

**Tasks**

- Criar janela principal da aplicação  
- Definir título do sistema  
- Testar abertura da aplicação  

**Status:** Entregue

---

## US02 — Iniciar análise do sistema

**Descrição**

Permitir que o usuário inicie uma análise do sistema através de um botão na interface.

**Tasks**

- Criar botão **“Analisar sistema”**  
- Exibir mensagem **“Analisando…”**  
- Testar funcionamento do botão  

**Status:** Entregue

---

## US03 — Monitoramento de CPU

**Descrição**

Permitir que o usuário visualize o uso atual do processador.

**Tasks**

- Utilizar a biblioteca **psutil** para obter dados da CPU  
- Exibir valor na interface  
- Testar funcionamento da exibição  

**Status:** Entregue

---

## US04 — Monitoramento de Memória RAM

**Descrição**

Permitir que o usuário visualize o uso atual da memória RAM.

**Tasks**

- Utilizar **psutil** para leitura da memória  
- Exibir valor na interface  
- Testar funcionamento da exibição  

**Status:** Entregue

---

## US05 — Limpeza de arquivos temporários

**Descrição**

Permitir que o usuário libere espaço no computador através da limpeza da pasta TEMP.

**Tasks**

- Criar botão **“Liberar espaço”**  
- Apagar arquivos da pasta TEMP  
- Exibir mensagem de sucesso  

**Status:** Entregue

---

## US06 — Registro de histórico

**Descrição**

Permitir que o sistema registre as análises realizadas pelo usuário.

**Tasks**

- Criar banco de dados **SQLite**  
- Criar tabela de histórico  
- Salvar data e descrição da análise  

**Status:** Entregue

---

## US07 — Estado geral do sistema

**Descrição**

Apresentar ao usuário um resumo simples sobre o estado atual do computador.

**Tasks**

- Criar mensagem de status do sistema  
- Ajustar textos exibidos ao usuário  
- Testar fluxo completo da aplicação  

**Status:** Entregue

---

## US08 — Facilidade e segurança de uso

**Descrição**

Garantir que o sistema seja simples de utilizar e apresente uma interface amigável.

**Tasks**

- Revisar textos da interface  
- Ajustar cores e organização visual  
- Testar todas as funcionalidades  

**Status:** Entregue

---

# Requisitos Não Funcionais

Os requisitos não funcionais definem características de qualidade que o sistema deve atender.

| ID | Requisito |
|----|-----------|
| RNF01 | O sistema deve possuir uma interface simples e intuitiva para usuários leigos. |
| RNF02 | O sistema deve apresentar informações de CPU e memória de forma clara. |
| RNF03 | O sistema deve executar as análises rapidamente. |
| RNF04 | O sistema deve realizar a limpeza da pasta TEMP de forma segura. |
| RNF05 | O código do sistema deve ser organizado e de fácil manutenção. |
| RNF06 | O sistema deve registrar o histórico de análises utilizando banco de dados SQLite. |