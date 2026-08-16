# Back-end for Front-end

Padrão de arquitetura apresentado por Sam Newman (2015) que se propõe resolver o problema gerado por front-ends cada vez mais complexos, que usam e apresentam muitas informações de back-ends diferentes. Além disso, cada tipo de cliente (mobile, web, desktop) pode precisar de informações diferentes ou em formatos diferentes. 

A proposta é que existam back-ends especializados para fornecer as informações necessárias para os clientes no formato que eles precisam, sem que o serviço original precise fornecer API's específicas para as necessidades de clientes específicos. O front-end não precisa conhecer os múltiplos microsserviços que interagem para formar o dado que ele precisa apresentar, basta conhecer a abstração do BFF que por sua vez tem o trabalho de orquestrar o que for necessário para formar aquela informação, sem que front-ends precisem conhecer e implementar lógica de negócios.

É mais um intermediário entre o cliente e o serviço principal, porém é uma aplicação em si que não tem a função de infraestrutura que LBs e Gateways têm.

Pode necessitar de autenticação e autorização própria se não estiver centralizada no API Gateway e pode necessitar de cache próprio. Tem o trabalho de conhecer as entradas e saídas esperadas dos serviços relacionadas, consolidar e compor para retornar ao cliente.

Resolve a complexidade de ter que lidar com diversos serviços diferentes e formatos de resposta diferentes, porém adiciona a complexidade de mais um serviço para manter e integrar no ambiente.

BFFs também permitem, assim como o API Gateway, ajuda a versionar e ter estratégias de deploy, testes de novos recursos e jornadas (com feature toggles) e sua descontinuação.

Outra vantagem, por conta da segregação de serviços por tipo de cliente, podemos ter métricas específicas por jornada. Podemos saber se a experiência no Web está melhor que no Mobile, saber se o tempo de resposta de um BFF está melhor que no outro, determinar SLA's e SLO's específicos.

## Microfrontends

Não é um tipo de BFF, mas se relaciona pelo fato de retirar complexidade de um front-end com muitas responsabilidades. Cada jornada de negócio pode ter um front-end especializado com regras, tecnologias, interação que se adapte melhor a cada caso de uso.

## Resiliência e Blast Radius

BFFs segregam canais, mas compartilham back-ends, então pode causar indisponibilidade do BFF se um dos serviços de que ele depende falhar. Por isso é importante usar alguns padrões de resiliência.

### Circuit Breaker (disjuntor)

Ajudam a tratar a eventual indisponibilidade de uma das dependências por meio na monitoração da saúde entre o BFF e a dependência. Podemos definir um threshold de 50% de erros entre BFF e serviço downstream, e, enquanto não chegar nesses 50%, o fluxo de interação segue. Se passar de 50%, podemos interromper esse fluxo (circuit break), assim evitando que o downstream continue a receber requisições enquanto está degradado e evitando que o BFF continue tendo que lidar com erros, timeouts ou conexões abertas sem respostas. O erro é retornado mais rapidamente para o cliente e evita que inconsistências sejam geradas por conta de estados degradados de serviços downstream.

### Fallback
Além disso, também é possível redirecionar tráfego durante um circuit break para outros serviços de fallback, algum cache etc.

### Retries

Para casos em que um bff já conseguiu se comunicar e iniciar procedimentos com outras dependências, mas apenas uma delas estejam falhando impedindo de o fluxo ser finalizado, podemos implementar estratégias de retentativas, impedindo que o trabalho feito seja necessariamente perdido. Podemos tentar novamente continuar o fluxo somente no downstream que estava falhando até que ele esteja se comportando conforme o planejado.

Um número máximo de retentativas seguidas pode ser configurada (retries simples), mas também podemos estabelecer um espaço de tempo crescente entre retentativas (exponential backoff) para que não piore a degradação do serviço downstream. Também pode ser configurada uma fila para que as requisições ao serviço degradado possam esperar até que ele seja restaurado.

O serviço downstream precisa de estratégias para lidar com essas retentativas e pedidos enfileirados. Além disso, é preciso que as operações sejam idempotentes, para que retentativas não dupliquem estados ou gerem erros.


## Preocupações de Segurança


