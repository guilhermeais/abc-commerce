# ADR 001: Definição da Stack Base e Padrão Arquitetural

## Contexto
O projeto consiste em um sistema de e-commerce baseado em Event-Driven Architecture (EDA). Os requisitos iniciais preveem uma carga de aproximadamente 5 mil pedidos por dia, com perspectiva de crescimento de 30%. O sistema será desenvolvido e mantido por um único desenvolvedor, o que exige um equilíbrio entre robustez arquitetural e simplicidade operacional (DX - Developer Experience).

## Decisões

### 1. Linguagem de Programação: Go (Golang)
**Decisão:** Utilizar Go para o desenvolvimento de todos os módulos do sistema.

**Justificativa:** 
- **Concorrência:** O modelo de Goroutines facilita a implementação de handlers assíncronos para eventos.
- **Simplicidade:** A linguagem possui uma curva de aprendizado rápida e evita complexidades desnecessárias em sistemas distribuídos.
- **Performance:** Eficiência em tempo de execução e baixo consumo de recursos, permitindo escalabilidade vertical econômica.

### 2. Message Broker: RabbitMQ
**Decisão:** Utilizar RabbitMQ como o mediador central de mensagens.

**Justificativa:**
 - **Roteamento Avançado:** Suporte nativo a diferentes tipos de Exchanges (Direct, Topic, Fanout), essencial para a coreografia/orquestração de eventos.
- **Simplicidade Operacional:** Para o volume projetado, o RabbitMQ oferece latência menor e gerenciamento mais simples em comparação ao Apache Kafka.
- **Garantias de Entrega:** Mecanismos de Acknowledgement (ACK) garantem que mensagens de pedidos não sejam perdidas em caso de falha de um consumidor.

### 3. Padrão Arquitetural: Monolito Modular
**Decisão:** Organizar o código como um Monolito Modular em vez de Microserviços segregados.

**Justificativa:** 
- **Redução de Overhead:** Facilita o deploy, monitoramento e debugging para um desenvolvedor solo.
- **Isolamento de Domínios:** A arquitetura será desenhada com limites claros (Bounded Contexts), permitindo que módulos sejam extraídos para microserviços independentes no futuro com esforço mínimo.
- **Comunicação In-Process:** Permite chamadas locais entre módulos enquanto a latência de rede não for necessária, mas mantendo a integração via eventos para desacoplamento.

### 4. Banco de Dados: PostgreSQL com Schemas por Domínio
**Decisão:** Utilizar uma instância única de PostgreSQL, segregando os dados por domínios através de *Schemas* lógicos (ex: `orders`, `inventory`, `payments`).

**Justificativa:**
 - **Consistência ACID:** Essencial para garantir a integridade de transações financeiras e estoque.
- **Preparação para Escala:** O uso de schemas isolados impede acoplamento via banco de dados (evitando JOINs entre domínios) e facilita a migração para bancos físicos distintos no futuro.
- **Eficiência:** 5 mil pedidos/dia é um volume que o PostgreSQL gerencia com facilidade, permitindo focar na lógica de negócio antes de introduzir complexidade de bancos NoSQL ou Sharding.

### 5. Design Patterns: Domain Driven Design (DDD) e Hexagonal Architecture
**Decisão:** Adotar DDD para modelagem de domínios e Hexagonal Architecture (Ports & Adapters) para isolamento da lógica de negócio.

**Justificativa:**
- **DDD:** Permite uma modelagem rica do domínio de negócio, facilitando a comunicação com stakeholders e manutenção a longo prazo. Essencial para sistemas complexos como e-commerce.
- **Hexagonal Architecture:** Protege o domínio de mudanças tecnológicas, permitindo testes isolados e fácil substituição de infraestrutura (ex: troca de banco ou broker).
- **Manutenibilidade:** Para um desenvolvedor solo, reduz acoplamento e facilita refatorações sem quebrar lógica de negócio.
- **Testabilidade:** Separação clara permite testes unitários puros do domínio.

### 6. Comunicação entre Bounded Contexts: Eventos e Interfaces Abstratas
**Decisão:** Proibir comunicação direta entre bounded contexts. Utilizar eventos assíncronos (RabbitMQ) para integração ou interfaces abstratas para dependências controladas.

**Justificativa:**
- **Desacoplamento:** Mantém a independência dos módulos, facilitando evolução e extração futura para microserviços.
- **Consistência com EDA:** Alinha com a arquitetura orientada a eventos, evitando chamadas síncronas que podem causar cascata de falhas.
- **Testabilidade:** Interfaces abstratas permitem mocks em testes, enquanto eventos podem ser testados via contratos (AsyncAPI).
- **Performance:** Eventos assíncronos evitam bloqueios, crucial para alta disponibilidade em e-commerce.

### 7. Padrões Adicionais: Repository, CQRS e Event Sourcing (Quando Aplicável)
**Decisão:** Utilizar Repository Pattern para abstração de dados. Avaliar CQRS para operações complexas de leitura/escrita e Event Sourcing para trilhas de auditoria em pedidos.

**Justificativa:**
- **Repository:** Padroniza acesso a dados, facilitando testes e troca de tecnologias de persistência.
- **CQRS:** Para cenários onde leituras são complexas (ex: dashboards de vendas), separa comandos de queries para otimização.
- **Event Sourcing:** Mantém histórico completo de mudanças em pedidos, essencial para auditoria e debugging em sistemas financeiros.
- **Justificativa de Uso:** Novos padrões só serão adotados com justificativa clara baseada em necessidades específicas, mantendo simplicidade inicial.