# API Gateways

É um padrão de exposição de serviços, uma camada de abstração que atua como um ponto de entrada para um conjunto de serviços, geralmente em uma arquitetura de microsserviços. Ele é responsável por receber as requisições dos clientes e encaminhá-las para os serviços apropriados, além de fornecer funcionalidades adicionais, como autenticação, autorização, rate limiting, caching, logging e monitoramento.

Assim como o load balancer, é uma camada intermediária entre os clientes e os serviços, porém com o objetivo de ser uma interface unificada de contato com o conjuntos de sistemas internos, e não apenas um balanceador de carga. Ele pode ser implementado como um proxy reverso, mas com funcionalidades adicionais para gerenciar a comunicação entre os clientes e os serviços. É uma API que esconde a complexidade dos múltiplos sistemas internos que podem dar conta de uma fluxo de negócio.

Um cliente conhece apenas o endereço do gateway e uma chamada de endpoint, sem precisar se preocupar com os detalhes dos serviços internos, retorna ou faz a ação que o client solicitou. Um simples endpoint /login passando usuário e senha pode ser encaminhado para um serviço de gerenciamento de identidades, que com base em alguns fingerprints de segurança, validações e regras de negócio, pode chamar outros serviços internos para validar a identidade do usuário, gerar tokens de acesso, registrar logs de auditoria, entre outros. O cliente não precisa conhecer todos esses detalhes, apenas o endpoint do gateway.

## Problemas resolvidos

* Exposição de endpoints privados por meio de pontos de contato controlados. 
* Complexidade de o cliente conhecer os diversos endpoints de microsserviços
* Controle de Auth e Rate Limiting centralizado
* Controle de ciclo de vida de aplicações, permitindo trocar rotas de serviços internos sem impactar o cliente

## Uso em monolitos

Normalmente, monolitos já expõem uma API para os clientes, mas em alguns casos, pode ser interessante expor um gateway para o monolito, principalmente quando se deseja ter controle de autenticação e autorização centralizado, rate limiting, ou quando se deseja expor apenas alguns endpoints do monolito para o cliente, mantendo outros endpoints internos privados.


```mermaid
flowchart LR
    CLIENTES[Clientes] --> GATEWAY

    subgraph EXTERNA["Rede externa"]
        GATEWAY[API Gateway<br/>Endpoints públicos:<br/>/cadastro<br/>/compras<br/>/reserva<br/>/pagamentos]
    end

    subgraph PRIVADA["Rede privada"]
        subgraph MONOLITO["Monolito"]
            CADASTRO[Módulo de cadastro]
            COMPRAS[Módulo de compras]
            RESERVA[Módulo de reserva]
            PAGAMENTOS[Módulo de pagamentos]
            BACKOFFICE[Módulo de backoffice]
            RELATORIOS[Módulo de relatórios]
        end
    end

    GATEWAY -->|/cadastro| CADASTRO
    GATEWAY -->|/compras| COMPRAS
    GATEWAY -->|/reserva| RESERVA
    GATEWAY -->|/pagamentos| PAGAMENTOS
```

## Uso em microsserviços

Ponto único de entrada para os microsserviços, permitindo que o cliente não precise conhecer todos os endpoints dos serviços internos, e fornecendo funcionalidades adicionais como autenticação e autorização granulares, rate limiting, caching, logging e monitoramento, regras de roteamento específicas baseadas em headers, cookies, parâmetros de query, entre outros. Além disso, permite que os serviços internos evoluam e mudem sem impactar o cliente, desde que a interface do gateway permaneça consistente.

Também é útil para entender quais serviços existem, pelo menos para os que precisam de exposição externa, num cenário em que centenas de desenvolvedores estão trabalhando em diferentes microsserviços, e o gateway pode fornecer uma visão unificada de todos os serviços disponíveis, com documentação e exemplos de uso.

Também é útil fornecer um conjunto de endpoints coesos do ponto de vista de cliente, mas que para os serviços internos significam coisas diferentes. Uma requisição GET para /passagens pode ser encaminhada para um serviço de reservas, que por sua vez chama um serviço de pagamentos, e outro serviço de gerenciamento de assentos, e retorna uma resposta unificada para o cliente. Já um POST em /passagens pode ser encaminhado para um serviço de pagamentos, que por sua vez chama um serviço de reservas, e outro serviço de gerenciamento de assentos, e retorna uma resposta unificada para o cliente. 