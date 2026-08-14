# Load Balancers

É um padrão de arquitetura de redes e de sistemas distribuídos, que pode ser implementado em diferentes camadas do modelo OSI, como na camada de aplicação (HTTP/HTTPS), na camada de transporte (TCP/UDP) ou na camada de rede (IP). Então Load Balancers não são apenas os seus implementadores como Nginx, HAProxy, AWS ELB, Google Cloud Load Balancing, entre outros. 

```mermaid
graph LR
    A[Cliente] --> B[Load Balancer]
    B --> C[Servidor 1]
    B --> D[Servidor 2]
    B --> E[Servidor 3]
```
Os clientes apenas conhecem os load balancers, que são os pontos de entrada para o serviço, e não os servidores que estão por trás deles. Então também permite otimizar recursos, pois o load balancer pode direcionar requisições para servidores que estão com menos carga, evitando que servidores fiquem ociosos enquanto outros estão sobrecarregados.

Permite também que um único certificado SSL seja utilizado para todos os servidores, evitando a necessidade de instalar certificados em cada servidor individualmente.

As implementações fazem um health check nos servidores, para verificar se eles estão respondendo corretamente, e caso algum servidor esteja com problemas, ele é removido do pool de servidores, evitando que requisições sejam direcionadas para ele. Pode ser feito via L4 (transport layer) ou L7 (application layer), dependendo do tipo de load balancer.

## Escalabilidade e Alta Disponibilidade

Possibilita que mais servidores atendam cargas de trabalho num mesmo contexto, distribuindo requisições entre eles, evitando a sobrecarga de um servidor específico e que a indisponibilidade de um servidor afete o serviço inteiro (single point of failure). Além disso, permite que servidores sejam adicionados ou removidos de forma transparente, sem impactar o serviço (elasticidade horizontal), aumentando a sua  disponibilidade e sua economia, pois essa dinâmica permite que servidores sejam desligados quando não estão sendo utilizados, economizando energia e recursos. 

```mermaid
flowchart LR
    U[Usuários] --> LB[Load Balancer]

    subgraph Normal["Tráfego normal"]
        S1[Servidor 1]
        S2[Servidor 2]
    end

    LB --> S1
    LB --> S2

    ScaleUp{Tráfego aumenta?}
    LB -. métricas .-> ScaleUp
    ScaleUp -- Sim: autoscaling --> S3[Servidor 3<br/>adicionado]

    LB --> S3
    S3 -. entra no pool .-> LB

    ScaleDown{Tráfego diminui?}
    LB -. métricas .-> ScaleDown
    ScaleDown -- Sim: drenar conexões e remover --> S3
    S3 -. sai do pool .-> OFF[Instância encerrada]

    S1 --> DB[(Banco de dados)]
    S2 --> DB
    S3 --> DB
```

Alguns load balancers permitem uma regra de warm-up, que permite que um servidor recém-adicionado ao pool de servidores receba menos requisições até que ele esteja totalmente pronto para atender a carga de trabalho.

Analogamente, também tem o draining ou cool-down, que permite que um servidor seja removido do pool de servidores de forma gradual, permitindo que ele finalize as requisições em andamento antes de ser desligado.

A diferença entre cool-down e draining é que o cool-down é uma configuração de tempo, enquanto o draining é uma configuração de quantidade de requisições. O cool-down permite que um servidor seja removido do pool de servidores após um determinado período de tempo, enquanto o draining permite que um servidor seja removido do pool de servidores após um determinado número de requisições.


## Load Balancer vs Reverse Proxy

Um proxy reverso também é um padrão de arquitetura de redes e sistemas distribuídos, que atua como intermediário entre os clientes e os servidores, recebendo requisições dos clientes e encaminhando-as para os servidores apropriados. Eles inclusive podem ser implementados pelo mesmo software, como Nginx, HAProxy e Envoy, mas com configurações diferentes.

Porém, enquanto um load balancer em essência tem a função de **distribuir** requisições entre múltiplos servidores para otimizar recursos e melhorar a disponibilidade, proxy reverso tem em essência a função de **intermediar** requisições para servidores, permitindo implementar recursos de segurança, filtragem, rate limiting, caching, compressão de conteúdo, autenticação e autorização, entre outros recursos. 

Normalmente, um proxy reverso é posicionado na borda de uma rede, podendo intermediar a requisição para servidores com funções diferentes. Os load balancers normalmente são posicionados entre os clientes e os servidores que possuem a mesma função, são mais especializados em lidar com alto fluxo de requisições, e gerenciar para qual servidor cada requisição deve ser direcionada com base em métricas de desempenho, como tempo de resposta, número de conexões ativas, entre outros.

```mermaid
flowchart TB
    subgraph LB["Load Balancer — distribuir carga entre servidores equivalentes"]
        C1[Clientes] --> L[Load Balancer]
        L -->|menor carga / health check OK| A1[Aplicação 1]
        L -->|menor carga / health check OK| A2[Aplicação 2]
        L -->|menor carga / health check OK| A3[Aplicação 3]
    end

    subgraph RP["Proxy reverso — intermediar e rotear requisições"]
        C2[Clientes] --> P[Proxy reverso]
        P -->|/api| API[API]
        P -->|/admin| ADMIN[Painel administrativo]
        P -->|/static| STATIC[Arquivos estáticos]

        P -. TLS, autenticação, rate limiting,<br/>cache, compressão e filtragem .-> P
    end
```

Eles podem coexistir, inclusive o Istio, que é uma malha de serviço (service mesh) que implementa um proxy reverso em cada pod do Kubernetes, e um load balancer na borda da rede, para distribuir requisições entre os pods.

```mermaid
flowchart LR
    C[Clientes] --> RP[Proxy reverso na borda<br/>TLS, autenticação, WAF,<br/>rate limiting e roteamento]

    RP -->|/api| LB[Load Balancer]
    RP -->|/static| CDN[Cache / arquivos estáticos]

    LB -->|health check OK| P1[Pod / Aplicação 1]
    LB -->|health check OK| P2[Pod / Aplicação 2]
    LB -->|health check OK| P3[Pod / Aplicação N]

    P1 --> DB[(Banco de dados)]
    P2 --> DB
    P3 --> DB
```

## Algorítimos de balanceamento de carga

### Round Robin

É o mais usado, funcionando de forma cíclica, enviando requisições para cada servidor do pool de servidores, um por vez, até que todos os servidores tenham recebido uma requisição, e então reinicia o ciclo. Previne starvation (que é quando um servidor nunca recebe requisições) e sobrecarga desproporcional (que um servidor receba muito mais tráfego que outros), mas não leva em consideração a carga de cada servidor, podendo enviar requisições para servidores que estão sobrecarregados.

Ele é baseado em tempo (quantum), então a cada requisição, o load balancer envia para o próximo servidor do pool, independentemente de ele estar ocupado ou não. E se nesse espaço de tempo tiver ocorrido um aumento abrupto de requisições, um mesmo servidor pode recebê-las.

```mermaid
flowchart LR
    subgraph T1["t1"]
        R1[Requisição 1]
        R2[Requisição 2]
        R3[Requisição 3]
    end

    subgraph T2["t2"]
        R4[Requisição 4]
        R5[Requisição 5]
    end

    subgraph T3["t3"]
        R6[Requisição 6]
    end

    LB[Load Balancer<br/>Round-Robin por lote]

    T1 -->|1º turno| LB
    T2 -->|2º turno| LB
    T3 -->|3º turno| LB

    LB -->|t1: Req. 1, 2 e 3| S1[Servidor 1]
    LB -->|t2: Req. 4 e 5| S2[Servidor 2]
    LB -->|t3: Req. 6| S3[Servidor 3]
```

Quando as requisições vão aumentando aos poucos ao longo do tempo, o round robin funciona bem, mas quando há picos de requisições, ele pode não ser eficiente, pois não leva em consideração a carga de cada servidor.


### Least Requests

Envia para o nó que recebeu menos requisições até o momento, mantendo um contador de requisições para cada servidor. 


```mermaid
flowchart LR
    subgraph T1["t1 — requisições em andamento antes da decisão"]
        A1[Servidor 1: 4 requisições]
        A2[Servidor 2: 2 requisições]
        A3[Servidor 3: 0 requisições]
        R1[Requisição 1]
        R2[Requisição 2]
    end

    subgraph T2["t2 — novas requisições"]
        B1[Servidor 1: 4 requisições]
        B2[Servidor 2: 2 requisições]
        B3[Servidor 3: 2 requisições]
        R3[Requisição 3]
        R4[Requisição 4]
    end

    subgraph T3["t3 — uma nova requisição"]
        C1[Servidor 1: 4 requisições]
        C2[Servidor 2: 2 requisições]
        C3[Servidor 3: 4 requisições]
        R5[Requisição 5]
    end

    LB[Load Balancer<br/>Least Request]

    R1 --> LB
    R2 --> LB
    LB -->|t1: menor carga| S3[Servidor 3]

    R3 --> LB
    R4 --> LB
    LB -->|t2: menor carga| S2[Servidor 2]

    R5 --> LB
    LB -->|t3: menor carga| S2
```

Há um ganho de eficiência em relação ao round robin, pois leva em consideração a carga de cada servidor, mas ainda assim não leva em consideração o tempo de resposta de cada requisição, podendo enviar requisições para servidores que estão demorando mais para responder. O melhor cenário para o Least Requests é quando os servidores possuem tempos de resposta semelhantes. 

Ele é insuficiente para representar a real distribuição de carga. Num cenário em que um novo servidor é adicionado, e o algoritmo não implementou a limpeza do contador, o novo servidor pode acabar recebendo uma quantidade exagerada de requisições num curto espaço de tempo, pois ele começa com o contador zerado.

### Least Connections

É mais sofisticado que o Least Requests e Round Robin, pois leva em consideração o número de conexões ativas de cada servidor, e envia a requisição para o servidor com menos conexões ativas. 

No entanto, ele ainda não leva em consideração o tempo de resposta de cada requisição, podendo enviar requisições para servidores que estão demorando mais para responder, ou que estão com uso intenso de recursos, mas têm menos conexões ativas no momento. O melhor cenário para o Least Connections é quando os servidores possuem tempos de resposta semelhantes. Servidores que lidam com conexões mais exigentes podem acabar sobrecarregados, enquanto um servidor que tem mais conexões ativas, mas que não estão gerando trabalho, será poupado

### Least Outstanding Requests (LOR)

Diferente dos demais, ele analisa as conexões ativas de cada servidor que estão efetivamente processando trabalho, enviando a requisição para um servidor que, mesmo tendo mais conexões, estão gerando menos trabalho.

No entanto, apesar de ser mais sofisticado, ele é mais complexo de implementar e esse monitoramento acaba exigindo mais do próprio load balancer. E ainda não leva em consideração o tempo de resposta de cada requisição.

### IP Hash

Empregada em componentes de rede da camada 4, ela utiliza o endereço IP do cliente para determinar para qual servidor a requisição será enviada. Isso garante que um mesmo cliente sempre será direcionado para o mesmo servidor, permitindo que sessões sejam mantidas sem a necessidade de armazenar informações de sessão em um banco de dados ou cache compartilhado. Então é útil para persistência de sessão, mas não leva em consideração a carga de cada servidor, podendo enviar requisições para servidores que estão sobrecarregados.

Quando os usuários estão atrás de um NAT, o IP que chega no load balancer é o mesmo para todos os usuários, então todos os usuários serão direcionados para o mesmo servidor, podendo sobrecarregá-lo.

Se um IP está gerando mais tráfego que outros, o mesmo servidor irá receber requisições, ainda que outros servidores estejam ociosos.

#### Manglev

Desenvolvido pelo google, ele é uma variação do IP Hash, que utiliza o endereço IP do cliente e um hash de um identificador único da requisição (como o User-Agent ou o Cookie) para determinar para qual servidor a requisição será enviada. Isso garante que um mesmo cliente sempre será direcionado para o mesmo servidor, mas também permite que diferentes clientes sejam direcionados para diferentes servidores, mesmo que estejam atrás do mesmo NAT.

Excelente para roteamento entre datacenters, pois muitas requisições de vários usuários estão passando por um mesmo datacenter que pode ter um mesmo IP de saída, mas com diferentes identificadores de requisição, permitindo que as requisições sejam distribuídas entre os servidores de forma mais eficiente.

Para sistemas de cache distribuído também é bom, pois permite, por exemplo que usuários de uma mesma localidade sejam direcionadas para o mesmo nó de cache que serve um conteúdo que é mais acessado por aquela localidade, evitando que o mesmo conteúdo seja buscado em diferentes nós de cache, aumentando a eficiência do cache distribuído.


### Random

O random é o mais simples de todos, ele envia a requisição para um servidor aleatório do pool de servidores, sem levar em consideração a carga de cada servidor, podendo enviar requisições para servidores que estão sobrecarregados. Ele é útil para testes e simulações, mas não é recomendado para produção. Como é mais simples, também é mais rápido.


## Modelos de LB e Modelo OSI

A maioria de load balancers voltados para softwares mais comuns são na camada 4 ou 7.

### LBs de camada 4 (Transport Layer)
Opera na camada de transporte, lidando com protocolos como TCP e UDP. Ele é mais rápido, pois não precisa analisar o conteúdo da requisição, mas não consegue fazer balanceamento baseado em conteúdo, como URL, cabeçalhos HTTP ou cookies. Ele é mais simples de implementar e mais eficiente em termos de desempenho, mas não oferece recursos avançados de balanceamento de carga.

Roteamento baseado em IP e portas, otimizados para latência e throughput.

Usados para distribuir tráfego de serviços mais basilares, como bancos de dados, servidores de cache, servidores de arquivos e outros serviços que não precisam de análise de conteúdo.

### LBs de camada 7 (Application Layer)

Opera com protocolos mais próximos do usuário, como HTTP, HTTPS, WebSocket e outros protocolos de aplicação. Ele é mais lento, pois precisa analisar o conteúdo da requisição, mas consegue fazer balanceamento baseado em conteúdo. Ele é mais complexo de implementar e menos eficiente em termos de desempenho (gera mais latência), mas oferece recursos avançados de balanceamento de carga.

Suporta SSL/TLS, cache, compressão, autenticação, autorização, roteamento baseado em conteúdo e outros recursos avançados de balanceamento de carga.

Ideal para APIs, microsserviços, aplicações web e outros serviços de usuário. Diferentes requisições podem ser roteadas para diferentes servidores com base em regras de conteúdo, como URL, cabeçalhos HTTP ou cookies. Por exemplo, requisições para /api podem ser roteadas para um conjunto de servidores de API, enquanto requisições para /static podem ser roteadas para um conjunto de servidores de arquivos estáticos.

## Segurança

O load balancer é um ponto de entrada privilegiado: uma falha ou uma configuração permissiva nele pode afetar todos os backends. O algoritmo de balanceamento melhora disponibilidade, mas **não é um controle de autenticação, autorização ou isolamento entre clientes**. Em especial, afinidade de sessão não deve ser usada para decidir que um usuário pode acessar um recurso.

### Controles transversais

- **Reduzir a superfície exposta:** os backends devem aceitar tráfego somente dos load balancers e das redes administrativas necessárias. Separe rede pública, rede interna e plano de administração; não exponha portas de administração, métricas ou health checks à Internet.
- **Proteger o tráfego em trânsito:** use TLS com certificados e chaves protegidos; quando o TLS termina no load balancer, use TLS/mTLS também até o backend quando a rede interna não for um limite de confiança suficiente. Restrinja protocolos, cifras e versões obsoletas.
- **Preservar a identidade com uma fronteira de confiança:** aceite `X-Forwarded-For`, `Forwarded`, `X-Forwarded-Proto` e PROXY protocol apenas de proxies conhecidos. Remova ou substitua esses valores recebidos diretamente do cliente; caso contrário, um atacante pode falsificar IP, esquema HTTPS ou host e contornar auditoria, rate limits e regras de acesso.
- **Limitar abuso de recursos:** imponha limites de conexões, tamanho de cabeçalhos e corpo, taxa de requisições, timeouts de conexão/leitura/idle e limites de filas. Combine-os com WAF, CDN ou proteção contra DDoS quando o serviço for público. Rate limit apenas por IP é insuficiente para clientes atrás de NAT e pode ser contornado por botnets.
- **Tratar health checks como uma interface sensível:** use endpoints dedicados, sem dados, sem efeitos colaterais e, de preferência, com uma verificação de prontidão que não revele detalhes internos. Uma resposta manipulada ou um endpoint sobrecarregado pode retirar nós saudáveis do pool e causar indisponibilidade.
- **Proteger plano de controle e descoberta de serviços:** aplique menor privilégio, autenticação forte, trilha de auditoria e validação de mudanças em APIs, arquivos de configuração, certificados e registros de service discovery. Uma alteração indevida de rota ou de backend pode desviar tráfego para um destino controlado pelo atacante.
- **Proteger sessões, logs e observabilidade:** cookies de sessão devem usar `Secure`, `HttpOnly` e uma política `SameSite` apropriada; afinidade não elimina a necessidade de armazenamento de sessão seguro. Não registre tokens, cookies, credenciais ou corpos sensíveis sem mascaramento e controle de acesso.

### Ameaças específicas por algoritmo

#### Round Robin

Como ele distribui sem considerar custo ou duração da requisição, um atacante pode espalhar requisições caras por todos os nós e transformar uma sobrecarga em indisponibilidade generalizada. Limites por rota/identidade, circuit breaking e limites de concorrência no backend são mais importantes que a alternância uniforme.

#### Least Requests

Requisições lentas ou deliberadamente longas podem manter o contador alto em alguns nós e induzir o balanceador a concentrar novas requisições nos demais. Proteja-se contra conexões e requisições presas com timeouts, limites de execução e métricas de carga que não dependam apenas do contador.

#### Least Connections

É particularmente sensível a *slowloris* e a conexões de longa duração: um atacante pode abrir muitas conexões baratas, mantendo-as ociosas, para alterar a decisão de roteamento e esgotar descritores, memória ou filas. Defina limites por cliente e por backend, timeouts de handshake/idle e políticas próprias para WebSocket e streaming.

#### Least Outstanding Requests (LOR)

Uma requisição que fica em processamento conta como trabalho pendente; portanto, operações caras ou propositalmente bloqueadas podem manipular a métrica e deslocar tráfego para outros nós. Garanta que cancelamentos, timeouts e falhas atualizem o contador corretamente e use proteção contra requisições caras no serviço.

#### IP Hash

O IP é um identificador frágil: NAT, proxies corporativos e redes móveis podem concentrar muitos usuários — ou o tráfego de um atacante — em um único backend, causando hotspot ou DoS direcionado. Não use um IP informado em cabeçalho pelo cliente como chave sem antes estabelecer a cadeia de proxies confiáveis; tampouco use a afinidade por IP como prova de identidade do usuário.

#### Maglev

Quando a chave inclui cookie, `User-Agent` ou outro atributo controlável pelo cliente, um atacante pode variar ou escolher esse valor para buscar colisões e concentrar tráfego em um shard. Normalize e valide a chave, use identificadores de afinidade assinados quando necessário e evite que cabeçalhos não confiáveis definam isolamento, autorização ou partição de cache.

#### Random

Por não reagir à carga, ataques que causam trabalho desigual podem atingir nós já degradados e aumentar a chance de falha em cascata. Para produção, associe-o a health checks robustos, limites de concorrência e mecanismos de sobrecarga; a aleatoriedade não substitui esses controles.

### Ameaças específicas por camada

#### LBs de camada 4 (Transport Layer)

Como o L4 não interpreta HTTP, ele não aplica com precisão políticas por URL, método, cabeçalho, usuário ou conteúdo. Se o TLS estiver em *pass-through*, WAF e inspeção HTTP precisam existir em outra camada. Também é um alvo comum para exaustão de conexões TCP (por exemplo, SYN flood) e flood UDP; use proteção de rede, backlog/limites de conexão e, quando aplicável, mitigação anti-DDoS antes do balanceador. Caso use PROXY protocol para preservar o IP de origem, aceite-o somente de pares autorizados.

#### LBs de camada 7 (Application Layer)

O L7 interpreta HTTP e adiciona superfícies de ataque: divergências entre o parser do load balancer e o do backend podem permitir *HTTP request smuggling*; normalizações diferentes de caminho, `Host` ou cabeçalhos podem contornar regras de roteamento e autorização. Padronize e rejeite mensagens HTTP ambíguas, limite cabeçalhos/corpos e teste as regras de rota. A terminação TLS também torna o balanceador responsável por proteger chaves e pelo trecho potencialmente em texto claro até o backend.

## Implementações

### Envoy

Envoy é um proxy de borda e service mesh de alto desempenho, projetado para microsserviços. Ele opera principalmente na camada 7, mas também pode atuar na camada 4. Suporta balanceamento de carga avançado, roteamento baseado em conteúdo, observabilidade, autenticação e autorização. É amplamente utilizado em arquiteturas de microsserviços e ambientes de nuvem.

Mantido pela Cloud Native Computing Foundation (CNCF), ele é escrito em C++ e possui uma arquitetura modular, permitindo que seja facilmente integrado com outros sistemas e ferramentas. Ele também suporta protocolos modernos como gRPC, HTTP/2 e WebSocket, tornando-o uma escolha popular para arquiteturas de microsserviços.

Suporte a vários algoritmos de balanceamento de carga, incluindo round-robin, least request, e hash-based. Ele também oferece recursos avançados como circuit breaking, rate limiting, retries, timeouts e health checks.

Também suporta service discovery, permitindo que ele descubra automaticamente novos serviços e instâncias à medida que são adicionados ou removidos do ambiente. Ele pode ser integrado com sistemas de orquestração como Kubernetes, permitindo que ele se adapte dinamicamente às mudanças na infraestrutura.

### Nginx

Leve, estável e com baixo consumo de recursos, o Nginx é um servidor web e proxy reverso de alto desempenho, que também pode atuar como load balancer. Ele suporta balanceamento de carga na camada 7, com recursos avançados como roteamento baseado em conteúdo, cache, compressão, autenticação e autorização. É amplamente utilizado em arquiteturas de microsserviços e ambientes de nuvem por sua flexibilidade e facilidade de configuração.

Pode ser servidor web, proxy reverso, load balancer e cache HTTP. Suporta protocolos como HTTP, HTTPS, TCP e UDP, tornando-o versátil para diferentes tipos de aplicações.

Voltado para camada 7, apesar de também suportar balanceamento de carga na camada 4, porém não é o mais recomendado.

### HAProxy

Eficiente, confiável e com suporte a alta disponibilidade, o HAProxy é um software de código aberto que atua como load balancer e proxy reverso (menos indicado). Ele suporta balanceamento de carga na camada 4 e 7, com recursos avançados como roteamento baseado em conteúdo, cache, compressão, autenticação e autorização. É amplamente utilizado em arquiteturas de microsserviços e ambientes de nuvem por sua robustez e desempenho. Muito usado como balanceador entre datacenters. Também faz SSL/TLS offloading, permitindo que o HAProxy gerencie a criptografia e descriptografia de tráfego seguro, aliviando a carga dos servidores backend.

### Traefik

Muito usado como ingress controller em clusters Kubernetes, o Traefik é um proxy reverso e load balancer (majoritariamente) moderno, projetado para microsserviços. Ele suporta balanceamento de carga na camada 7, com recursos avançados como roteamento baseado em conteúdo, cache, compressão, autenticação e autorização. É amplamente utilizado em arquiteturas de microsserviços e ambientes de nuvem por sua facilidade de configuração e integração com sistemas de orquestração. Permite modificação de configurações em tempo de execução, sem necessidade de reiniciar o serviço, tornando-o ideal para ambientes dinâmicos e escaláveis.

### Ingress Controllers

Padrão de arquitetura de redes e sistemas distribuídos, que atua como intermediário entre os clientes e os serviços em um cluster Kubernetes, recebendo requisições dos clientes e encaminhando-as para os serviços apropriados. Eles podem ser implementados por diferentes softwares, como Nginx, HAProxy, Traefik, Envoy, entre outros.
