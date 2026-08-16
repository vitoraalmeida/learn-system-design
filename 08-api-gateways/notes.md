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

Também é útil para git@github.com:vitoraalmeida/system-design.gitentender quais serviços existem, pelo menos para os que precisam de exposição externa, num cenário em que centenas de desenvolvedores estão trabalhando em diferentes microsserviços, e o gateway pode fornecer uma visão unificada de todos os serviços disponíveis, com documentação e exemplos de uso.

Também é útil fornecer um conjunto de endpoints coesos do ponto de vista de cliente, mas que para os serviços internos significam coisas diferentes. Uma requisição GET para /passagens pode ser encaminhada para um serviço de reservas, que por sua vez chama um serviço de pagamentos, e outro serviço de gerenciamento de assentos, e retorna uma resposta unificada para o cliente. Já um POST em /passagens pode ser encaminhado para um serviço de pagamentos, que por sua vez chama um serviço de reservas, e outro serviço de gerenciamento de assentos, e retorna uma resposta unificada para o cliente. 


## Comparação com Load balancers

Enquanto os Load balances distribuem tráfego entre réplicas de uma mesma aplicação, os API Gateways abstraem endpoints e permite aplicar governança aos requests para vários serviços diferentes. Ajuda a expor somente alguns endpoints selecionados, de diversos serviços diferentes num ponto único de contato.


Normalmente, os Gateways são servidos **através** de balanceadores.

## Features

### Roteamento inteligente e granular

* Baseado em path, métodos e regras de protocolo HTTP
* Roteamento 1:N
* Flexibilidade para reorganizar ou substituir serviços
* Clientes não precisam conhecer a arquitetura interna.

### Autenticação e autorização

* Centralização no Gateway reduz duplicação nos serviços e permite escalar a segurança e padronizar acessos.

* O gateway pode expor um endpoint de login que redireciona para um serviço especializado de autenticação, ou o Front end pode direcionar direto ao serviço de autenticação, gerando um token que contém as permissões e outras informações necessárias para o serviço de autorização identificar o que pode e não pode ser executado pelo usuário. O gateway lê o token e possui comunicação com o serviço de autorização para saber se pode deixar a requisição passar ou não.

### Rate Limiting e Throttling 

As aplicações e o próprio gateway pode necessitar de limitadores de contato, pois, a depender de quando tráfego e processamento eles suportam por design, eles podem não aguentar a carga que receberem.

O rate limiting ajuda a controlar a quantidade de transações por segundo que chegam no serviço de forma preventiva. Pode ser configurado de forma global para o gateway ou granular por endpoint, por aplicação final, por usuários, devices, ips etc. Por exemplo, podemos definir que o gateway em si só irá processar 1000 requisições por segundo e o que passar será rejeitado ou enfileirado para posterior atendimento. Também podemos definir que o endpoint /login só vai processar 100 requisições por segundo ou que um determinado IP só pode fazer 5 requisições de login por segundo.

Isso permite inclusive estabelecer cotas e planos de uso de uma API, de forma que determinado cliente só pode usar o serviço até um certo limite de interações.

O Throttling é uma redução das capacidades do gateway de forma reativa para quando, por exemplo, o rate limit global do gateway já foi atingido e ele começou a se degradar, e assim podemos reduzir o limite preestabelecido momentaneamente até que o gateway volte ao seu estado normal.

No exemplo de um plano de uso, podemos configurar que quando um determinado cliente atinge seu limite de requisições o tempo de resposta será incrementado, ou simplesmente o limite será reduzido por tempo determinado.

#### Algorítimos

* Token bucket: Fazendo analogia a uma balde que tem um volume máximo de tokens (nesse caso requisições, mas poderia ser bytes por requisição, bytes trafegados por segundo etc), é permitida a interação (inserção de novos tokens) até que o balde atinja sua capacidade máxima. Após atingido, retorna um erro. Mas pode ser que o balde tenha uma capacidade total de 300 tokens e permita 100 tokens por segundo, então se o usuário usou apenas 50 tokens em um segundo, eu posso permitir que ele use, no próximo ciclo, 150 tokens, pois ele não usou todos os que podia no segundo anterior. Se o usuário não fez nada durante 3 segundos, em uma requisição só ele pode usar 300 tokens de vez. Isso ajuda a lidar com picos (bursts) de requisições que podem ter sido gerados por uma fila que demorou demais de repassar trabalho, ou por conta de jobs que rodam em momentos específicos. 

* Leak bucket: os limites são rígidos. Se você pode utilizar 100 tokens por segundo e não usa, você perdeu aquele limite, então no próximo segundo você não pode usar 200 achando que acumulou crédito.


### Gestão e versionamento

O gateway permite que múltiplas versões de uma mesma aplicação possam coexistir. Eu posso ter uma V1 que tinha determinadas features, mas a V2 adicionou mais features e vai depreciar outras. O gateway pode permitir que as features continuem acessíveis pela v1 por um tempo sem que a v2 precise ter os endpoints que não serão mais usados no futuro.

Também possibilita fazer canary deploy,que permite que a nova versão receba tráfego de forma controlada, permitindo ver como ela está se comportando, checar erros etc. Aos poucos podemos aumentar o tráfego para a nova versão até que fique evidente de que ela é capaz de receber todo o tráfego.


## Preocupações de segurança

