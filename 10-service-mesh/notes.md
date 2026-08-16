# Service Mesh

  Tratar redes como software

Padrão de rede que permite adicionar, remover comportamentos e declarar intenções no contexto de redes. Cada serviço nessa malha passa a conseguir ter algumas capacidades por padrão, como autenticação, monitoração, discovery, de forma granular, sem que necessariamente o serviço individual precise implementar por conta própria ou mesmo saber como está sendo feito.

## Funcionalidades

* Interceptação de tráfego
* Roteamento avançado
  * Roteamento granular
  * Definir regras sofisticadas de roteamento entre serviços com base em cabeçalhos, paths, versões
  * Ajuda a implementar estratégias de deploy
  * "Quando o serviço A se comunicar com o serviço B, deve ser feito de forma criptografada, somente se o header X estiver definido, no máximo 100 vezes por segundo"
* Modificação de requests
* Balanceamento de carga:
  * "Quando a rota /user for chamada, use o algorítimo round-robin, mas quando for feita pelo serviço y, leve diretamente para o host Y"
* Controles de recursos e resiliência: cirucit breaker, keep alive, rate limit, health checks
  * é possível que uma aplicação faça request para um serviço downstream e tenha falhado, mas o service mesh, antes de dizer que a requisição falhou, pode fazer a retentativa e retornar com o sucesso. A aplicação pode nem saber que isso ocorreu.
* Controles de segurança: criptografia (mtls), autenticação, autenticação
* Metrificação


## Control Plane e Data Plane

* Control plane:
  * Cérebro do mesh
  * controlador e planejados
  * Centralizador da configuração
  * distribui a configuração
  * Coordena o comportamento dos agentes de Data plane
  * define o que e quando será executado
* Data Plane:
  * Braços do mesh
  * Executor do plano colocando em prática as políticas definidas
  * Proxies, sidecars etc
  * recebem as ordens ou podem ir buscar se necessário.

## Implementações

### Client Server SDK

Implementado nas próprias aplicações que fazem consultas ao control plane. Assim, se o control plane falha, as políticas podem não ser aplicadas. O control plane é um ponto de falha.

### Proxies e sidecars

Container adicional num pod que se comunica com o container da aplicação de fato, se comportando como um proxie L4 ou L7. Faz a interceptação para monitorar, modificar quando necessário, aplicar criptografia, retentativas.

### Sidecarless/Proxyless

Implementado diretamente no kernel e nos componentes de rede de mais baixo nível, injetando funções direto nas Syscalls, sem adicionar componentes intermediários, economizando processamento, latência de rede etc, hops. Exemplos (ebpf e ztunnel). Ao invés de ter que fazer por aplicação, é feito por nó, ou por rede inteira.

## Casos de uso e Implementações

* Ambientes com muitos microsserviços que se comunicam entre si
* Ambientes com API compostion pattern (a exemplo dos BFFs)
* Ambientes em que as aplicações nasceram sem autenticação/autorização/monitoração desde o início.
* Ambientes que já se sabe que terão muitos serviços desde o dia 
* Itio Sidecars, Istio AM (proxyless), Linkerd, Cilium eBPF).


## Preocupações de segurança


