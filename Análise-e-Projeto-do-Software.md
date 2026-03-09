# Análise e Projeto do Software

Nesta seção mostramos como o sistema foi estruturado, explicando a arquitetura utilizada, os principais módulos da aplicação e algumas decisões de projeto tomadas durante o desenvolvimento. Para ajudar na visualização da estrutura do sistema, também são apresentados diagramas UML que mostram como os componentes se organizam e se relacionam.

---

# Projeto Arquitetural

O sistema foi desenvolvido utilizando uma **arquitetura em camadas**, separando as responsabilidades entre **interface do usuário, lógica da aplicação e persistência de dados**. Essa organização ajuda a manter o código mais limpo, facilita a manutenção e permite que o sistema evolua de forma mais organizada ao longo do tempo.

A arquitetura do sistema é composta pelas seguintes camadas:

- **Interface (Front-end):** responsável pela interação com o usuário e pela apresentação das funcionalidades do sistema.
- **Camada de Aplicação:** onde ficam as regras de negócio e o processamento das funcionalidades.
- **Camada de Persistência:** responsável por salvar, buscar e gerenciar as informações no banco de dados.

Essa divisão permite que cada parte do sistema seja desenvolvida e modificada sem afetar diretamente as outras camadas, deixando o projeto mais organizado.

## Diagrama de Arquitetura

<img width="350" src="https://github.com/user-attachments/assets/b1a9e4b8-4476-46bd-aaa6-382b9932e9c9" />

As cores foram utilizadas no diagrama apenas para facilitar a identificação das diferentes camadas da arquitetura do sistema.

---

# Projeto de Componentes

Para organizar melhor o funcionamento do sistema, a aplicação foi dividida em **módulos**, onde cada componente possui uma função específica dentro do sistema.

## Principais componentes do sistema

| Componente | Responsabilidade |
|------------|------------------|
| Interface do Usuário | Permitir a interação do usuário com o sistema |
| Controladores | Receber requisições da interface e direcionar as operações |
| Serviços | Implementar as regras de negócio da aplicação |
| Banco de Dados | Armazenar e gerenciar as informações do sistema |

## Diagrama de Componentes

<img width="185" height="454" alt="image" src="https://github.com/user-attachments/assets/f05ae59b-3ad3-4973-a937-b9d18dcae784" />

As cores foram utilizadas no diagrama apenas para facilitar a identificação das diferentes camadas do sistema.  
Esse diagrama mostra os principais módulos da aplicação e como eles se comunicam durante a execução das funcionalidades.

---

# Propriedades e Princípios de Projeto

Durante o desenvolvimento foram utilizados alguns princípios de engenharia de software para manter o código mais organizado, modular e fácil de manter.

Um dos principais princípios aplicados foi o de **separação de responsabilidades**, onde cada módulo do sistema possui uma função bem definida. Isso evita que uma única classe concentre muitas funções diferentes e ajuda a manter o código mais claro.

No sistema desenvolvido, existem módulos responsáveis por:

- monitorar o uso de **CPU**
- monitorar o uso de **memória RAM**
- realizar a **limpeza da pasta temporária (temp)** do sistema

Exemplo:

```python
class MonitoramentoService:
    def verificar_cpu(self):
        # lógica para verificar uso da CPU

    def verificar_memoria(self):
        # lógica para verificar uso da memória RAM


class LimpezaTempService:
    def limpar_pasta_temp(self):
        # lógica para remover arquivos da pasta temp