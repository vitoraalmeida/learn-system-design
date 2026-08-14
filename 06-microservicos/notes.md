# Modelos de arquitetura e microsserviços

## Lei de Conway

A Lei de Conway observa que os sistemas tendem a refletir as estruturas de comunicação das organizações que os criam. Ela é uma heurística útil, não uma regra determinística: a arquitetura também é influenciada pelo domínio, pelos requisitos de disponibilidade, pela tecnologia e pelas decisões de liderança.

Por isso, os limites de serviços costumam funcionar melhor quando há equipes com autonomia e responsabilidade claras sobre uma capacidade de negócio. Muitos times pequenos podem produzir muitos serviços, mas isso não é, por si só, um bom desenho: serviços demais aumentam chamadas remotas, custo operacional e coordenação. O chamado *reverse Conway maneuver* reorganiza a comunicação e as responsabilidades das equipes para favorecer os limites arquiteturais desejados.

A divisão em equipes de front-end, back-end e dados também não determina o uso de aplicações separadas nem de *server-side rendering*. Essas escolhas devem partir dos requisitos do produto; a Lei de Conway ajuda a antecipar os atritos de comunicação e de propriedade que cada escolha criará.


## Monólitos

A aplicação é entregue como uma única unidade implantável. Seus módulos normalmente se comunicam por chamadas locais, compartilham o mesmo processo e são publicados juntos. Um monólito pode ter módulos bem isolados — um **monólito modular** — e pode usar mais de um banco ou serviço externo; o que o caracteriza não é ter um único banco, mas o ciclo de entrega e execução acoplado da aplicação.

É possível executá-lo em várias réplicas atrás de um balanceador. Portanto, monólito não significa, por definição, instância única, baixa escala ou ponto único de falha.


![exemplo-diagrama-monolito](diagrama-monolito.png)

### Vantagens

* Processos unificados de codificação, testes e entrega.
* Gestão de dependências mais simples.
* Não exige protocolos mais complexos de comunicação entre serviços, como RPC e mensageria.
* Transações e consistência dentro da aplicação tendem a ser mais simples, especialmente quando os módulos compartilham uma mesma base transacional.
* Operação mais simples, com menos processos, contratos remotos e pontos de observabilidade.
* Facilidade em testes de integração, pois todos os componentes estão no mesmo processo.
* Equipes pequenas podem trabalhar de forma mais eficiente, pois não há necessidade de coordenação entre times.
* Bem adequado para MVPs, domínios ainda pouco compreendidos e equipes que ainda não conseguem sustentar a operação distribuída.
* Aplicações grandes e com muitos requests por segundo também podem ser monolíticas, desde que a arquitetura seja bem planejada e a aplicação seja bem estruturada.


### Desafios
* Overhead de build e deploy, pois qualquer alteração exige a reimplantação de toda a aplicação.
* É possível escalar horizontalmente a aplicação inteira, mas não apenas o módulo que recebe mais carga; isso pode desperdiçar recursos.
* Desafio de manutenção, pois a codebase tende a crescer e se tornar complexa com o tempo.
* Componentes concorrentes compartilham CPU, memória, *pool* de conexões e ciclo de liberação; uma tarefa pesada pode degradar funções não relacionadas sem bons limites internos.
* Manutenção no codebase por muitas pessoas pode levar a conflitos e dificuldades de coordenação.
* O *blast radius* de um erro de processo ou de uma publicação tende a ser maior. Isolamento por módulo, *feature flags*, réplicas e implantação gradual reduzem, mas não eliminam, esse risco.

### Desafios específicos de segurança em monólitos

* Um processo e, muitas vezes, uma conta de banco compartilhados facilitam privilégios excessivos. Um módulo comprometido pode alcançar dados ou operações de outros módulos se não houver autorização interna e separação de permissões.
* Autenticação e autorização centralizadas simplificam a implementação, mas uma falha em um filtro, *middleware* ou biblioteca comum pode expor muitas rotas de uma vez. A autorização deve continuar sendo verificada por recurso e ação no servidor.
* Segredos, configurações e dependências compartilhados aumentam o impacto de um vazamento ou de uma vulnerabilidade. Credenciais devem ter menor privilégio e ser rotacionadas; atualizações devem incluir inventário e testes de regressão de segurança.
* Logs e erros agregados podem reunir dados pessoais, tokens e consultas sensíveis. Devem ser minimizados, mascarados e protegidos por controles de acesso.


### Ameaças em arquiteturas monolíticas

* **Injeção e execução remota:** uma entrada não validada em uma rota pública pode atingir consultas, interpretadores, *templates* ou comandos. Consultas parametrizadas, validação por lista de valores permitidos e isolamento de processos reduzem esse risco.
* **Escalada de privilégio e acesso indevido:** uma falha de autorização horizontal ou vertical em um módulo pode expor todo o conjunto de dados acessível ao processo. Testes de autorização, segregação de contas e políticas no banco são defesas complementares.
* **Indisponibilidade compartilhada:** consultas caras, vazamento de memória ou esgotamento de conexões em uma funcionalidade podem interromper toda a aplicação. Limites de recursos, *timeouts*, filas e limitação de taxa contêm o impacto.
* **Cadeia de suprimentos e publicação:** uma dependência comprometida ou uma implantação incorreta afeta o artefato inteiro. Fixar versões, verificar procedência, analisar dependências e fazer *rollout* gradual diminuem a exposição.


## Microsserviços

Uma arquitetura de microsserviços divide o sistema em serviços implantáveis de forma independente, cada um responsável por uma capacidade de negócio bem delimitada. Os serviços se comunicam por APIs, RPC ou mensageria e podem ser implementados e escalados de forma independente quando há necessidade real.

Um serviço não precisa ter repositório, linguagem ou servidor de banco exclusivos. O ponto essencial é a **propriedade dos dados e das regras**: outro serviço não deve alterar diretamente tabelas internas ou depender do schema privado. Um banco físico compartilhado pode ser uma etapa de transição, desde que o acesso e a responsabilidade por cada conjunto de dados continuem claros.

Microsserviços trocam a simplicidade de chamadas locais pela complexidade de rede, falhas parciais, contratos versionados e consistência entre dados. Eles são uma escolha organizacional e operacional, não um pré-requisito para escalar.

![diagrama-microsserviços](diagrama-microsservicos.png)

### Vantagens
* Escalabilidade independente, permitindo que cada serviço seja escalado de acordo com sua demanda.
* Flexibilidade na escolha de tecnologias, permitindo que cada serviço utilize a tecnologia mais adequada para sua funcionalidade.
* Ciclo de vida independente, permitindo atualizar ou implantar um serviço sem republicar todos os demais, desde que seus contratos compatíveis sejam preservados.
* Possibilidade de isolamento de falhas e de *blast radius* menor, quando dependências, limites, *timeouts* e degradação controlada são projetados explicitamente.
* Melhor organização do código, pois cada serviço é responsável por uma funcionalidade específica, facilitando a manutenção e evolução do sistema.
* Times podem possuir serviços e tomar decisões locais dentro de padrões comuns; ainda é necessária coordenação para contratos, dados compartilhados e experiências de ponta a ponta.


### Desafios

* Chamadas de rede podem falhar, expirar, ser duplicadas ou chegar fora de ordem. APIs e consumidores de eventos precisam de *timeouts*, retentativas com *backoff* e *jitter*, idempotência e compatibilidade de versões.
* Gestão de dependências mais complexa, pois cada serviço pode ter suas próprias dependências e versões de bibliotecas.
* Dificuldade de testes de integração, pois os serviços estão distribuídos e podem ter diferentes ambientes de execução.
* Necessidade de monitoramento e observabilidade, pois a aplicação é distribuída e pode ser difícil identificar problemas e gargalos.
* Maior overhead de build e deploy, pois cada serviço tem seu próprio ciclo de vida e pode exigir diferentes processos de build e deploy.
* Dificuldade de manter consistência de dados, pois cada serviço pode ter seu próprio banco de dados e modelo de dados, exigindo estratégias de sincronização e consistência eventual.
* Necessidade de coordenação entre equipes, pois diferentes equipes podem estar trabalhando em serviços distintos que dependem uns dos outros, exigindo comunicação e alinhamento constante.
* Maior complexidade de operação, pois a aplicação é distribuída e pode exigir diferentes estratégias de monitoramento, logging, tracing e alerting para garantir a disponibilidade e performance do sistema.
* Quando mal feito, pode levar a problemas de acoplamento entre serviços, dificultando a evolução e manutenção do sistema e gerando grande blast radius, onde uma falha em um serviço pode afetar muitos outros serviços que dependem dele.
* *Retries* sem limite podem amplificar uma falha. Orçamento de tentativas, *circuit breakers*, limitação de concorrência, filas, *dead-letter queues* (DLQs) e degradação funcional devem ser escolhidos conforme cada dependência.
* Não há transação ACID automática entre serviços. Sagas, *outbox*, compensações e reconciliação tratam muitos fluxos; *two-phase commit* existe, mas costuma aumentar acoplamento e reduzir disponibilidade, sendo excepcional em microsserviços.
* Dificuldade de depuração e troubleshooting, pois a aplicação é distribuída e pode ser difícil rastrear a origem de um problema ou falha.
* Dificuldade de manter as documentações entre times que dependem uns dos serviços dos outros, exigindo comunicação constante e alinhamento entre equipes.

### Desafios específicos de segurança em microsserviços

* Cada chamada interna atravessa uma fronteira de confiança. Rede privada, *service mesh* ou API gateway não substituem identidade de carga de trabalho, autenticação mútua e autorização no serviço que atende à requisição.
* A identidade do usuário e a identidade do serviço são diferentes e ambas podem ser relevantes. Tokens encaminhados entre serviços precisam ter audiência, escopos, validade e cadeia de delegação verificáveis; não se deve confiar cegamente em cabeçalhos recebidos do cliente.
* A proliferação de serviços cria mais imagens, bibliotecas, contas, segredos, pipelines e configurações. Inventário, atualização contínua, assinatura/procedência de artefatos e permissões mínimas são requisitos operacionais, não detalhes opcionais.
* Eventos e filas precisam de autenticação do produtor, autorização do consumidor, criptografia em trânsito, validação de schema, deduplicação e controle de retenção. Um evento não é confiável apenas porque foi recebido de um barramento interno.
* Telemetria distribuída pode concentrar identificadores pessoais, tokens e conteúdo de mensagens. Propagação de contexto, *traces* e logs devem mascarar dados sensíveis e usar controles de acesso e retenção.


### Ameaças em arquiteturas de microsserviços

* **Movimento lateral:** ao comprometer um serviço exposto, um atacante tenta usar suas credenciais para chamar serviços internos. mTLS, políticas de rede, credenciais por serviço e autorização por ação limitam o alcance.
* **Confusão de identidade ou de contexto:** confiar em `user-id`, `tenant-id` ou papéis enviados por cabeçalhos sem validação permite falsificação e acesso entre clientes. A identidade deve ser validada e os dados de autorização devem ser derivados de fontes confiáveis.
* **SSRF e descoberta interna:** serviços que buscam URLs fornecidas pelo usuário podem alcançar metadados de nuvem, painéis administrativos ou APIs internas. Restringir destinos, DNS, portas e saída de rede é necessário.
* **Reprodução e adulteração de mensagens:** eventos duplicados, atrasados ou forjados podem cobrar duas vezes, desfazer uma revogação ou modificar estado. Idempotência, versão, assinatura/autenticação e validação de ordem protegem a lógica de negócio.
* **Cascata e negação de serviço:** uma dependência lenta, uma fila sem limite ou retentativas sincronizadas podem saturar vários serviços. *Timeouts*, limites de taxa e de fila, isolamento de recursos e planos de degradação evitam que o incidente se propague.
* **Exposição de APIs e contratos antigos:** rotas de depuração, versões legadas e campos internos podem permanecer publicados. Inventário de APIs, autenticação em todas as rotas, desativação planejada e testes de contrato reduzem essa superfície.


## Domain Driven Design (DDD)

* Foco no negócio, permitindo que a arquitetura seja guiada pelos requisitos e regras de negócio, e não apenas por questões técnicas.
* Clareza e alinhamento entre equipes de desenvolvimento e stakeholders, facilitando a comunicação e entendimento do sistema.
* Modelagem de domínio, permitindo que o sistema seja estruturado em torno dos conceitos e entidades do negócio, facilitando a manutenção e evolução do sistema.
* Definição de limites claros e responsabilidades entre serviços, permitindo que cada serviço seja responsável por um conjunto específico de funcionalidades e regras de negócio.
* O modelo rico é útil quando regras e invariantes pertencem claramente ao domínio. Evitar modelos anêmicos é uma preferência comum no DDD, não uma regra absoluta: CRUDs simples, consultas e DTOs podem ser deliberadamente mais simples.
* Não precisa ser exclusivo de microsserviços, podendo ser aplicado em arquiteturas monolíticas ou híbridas, desde que haja uma modelagem de domínio clara e bem definida.
* Revelar responsabilidades e integrações duplicadas. Isso não implica consolidar automaticamente serviços parecidos: dois contextos podem manter modelos semelhantes por razões legítimas e evoluir de forma independente.

### Conceitos

* Domains: Representam áreas de conhecimento ou atividades do negócio, cada uma com suas próprias regras e responsabilidades. Exemplo: Um banco tem domínios como Contas, Empréstimos e Pagamentos; Um ecommerce tem domínios como Produtos, Pedidos e Pagamentos.
* Core-Domains: Representam os domínios centrais e mais importantes do negócio, que são críticos para o sucesso da empresa. Diferenciais competitivos. Exemplo: Domínio de Pagamentos em uma empresa de e-commerce, Domínio de Contas em um banco.
* Ubiquitous Language: Linguagem comum e compartilhada entre equipes de desenvolvimento e stakeholders, permitindo uma comunicação clara e alinhada sobre o sistema. Evitar desvirtuar termos e criar uma "shadow language" da área de tecnologia. Exemplo: "Devemos criar um relatório de todos os clientes ativos no sistema". Os desenvolvedores consideraram os clientes que fizeram login nos últimos 30 dias como clientes ativos, enquanto o time de negócios considerou clientes ativos aqueles que fizeram uma compra nos últimos 30 dias.
* Bounded Contexts: Delimitam os limites de um domínio, permitindo que cada contexto tenha suas próprias regras, modelos e responsabilidades, evitando conflitos e ambiguidades entre diferentes domínios. Exemplo: Contexto de Vendas, Contexto de Estoque, Contexto de Pagamentos. Cada contexto tem sua linguagem ubíqua, modelos e regras próprias, evitando conflitos e ambiguidades entre diferentes domínios. Produto para um contexto de vendas pode ser diferente para um contexto de suporte. Evita ter um "God Object" que centraliza todas as regras e responsabilidades do sistema, dificultando a manutenção e evolução do sistema.
* Entities: Representam objetos do domínio com identidade própria, que podem ser modificados ao longo do tempo, mas mantêm sua identidade única. A identidade permite saber como o objeto evoluiu ao longo do tempo. Exemplo: Cliente, Produto, Pedido.
* Entidades anêmicas: entidades com identidade que concentram apenas dados, deixando regras de domínio em serviços externos. DTOs não são entidades do domínio; são contratos de transporte e podem ser deliberadamente estruturas de dados.
* Value Objects: representam conceitos sem identidade própria, definidos pelos seus valores e, quando necessário, pelas regras que os mantêm válidos. São intercambiáveis quando seus valores são iguais e frequentemente são imutáveis. Exemplo: Saldo, Endereço.
* Entidades anêmicas e *value objects* são conceitos diferentes: entidades anêmicas possuem identidade, mas concentram pouca ou nenhuma regra; *value objects* não possuem identidade e podem encapsular comportamento ou apenas transportar um valor simples.
* Aggregates: conjuntos de entidades e objetos de valor que mantêm invariantes dentro de uma fronteira transacional. Devem ser pequenos e coesos e são alterados por sua raiz (*aggregate root*). Um Pedido pode conter itens e endereço; normalmente referencia Cliente e Produto por identificador ou por uma cópia imutável dos dados necessários, em vez de incluir agregados inteiros.
* Repositories: abstrações para recuperar e persistir raízes de agregados. Não precisam existir para cada entidade nem ocultar todas as capacidades do banco; consultas de leitura podem usar modelos próprios quando isso simplifica o caso de uso.
* Services: Representam operações ou comportamentos do domínio que não pertencem a uma entidade ou objeto de valor específico, mas são importantes para o funcionamento do sistema. Exemplo: Serviço de Pagamento envolve manipulação de diferentes contas, possíveis taxas, comunicação com sistemas externos do governo, Serviço de Notificação.
* Factories: responsáveis por criar entidades ou objetos de valor quando a construção é complexa ou precisa garantir invariantes. Exemplo: `PedidoFactory`, `ClienteFactory`.
* Domain Events: representam fatos significativos do domínio. Dentro do mesmo contexto podem disparar efeitos locais; para integração entre serviços, precisam de contrato versionado, publicação confiável — frequentemente com o padrão *outbox* — e consumidores idempotentes. Exemplo: PedidoCriado, PagamentoRealizado, EstoqueAtualizado.
* Anti-Corruption Layer: Camada de proteção que permite que um serviço interaja com outro serviço ou sistema externo sem ser contaminado por suas regras ou modelos de dados, garantindo que a integridade e consistência do domínio sejam mantidas. Exemplo: Um serviço de pagamento que interage com um sistema de terceiros de processamento de pagamentos, mas mantém suas próprias regras e modelos de dados para garantir a consistência do domínio de pagamentos da aplicação.

### Ameaças e preocupações de segurança no DDD

* **Exposição excessiva de dados:** agregados não são contratos de API. Retornar entidades diretamente pode vazar campos internos, dados pessoais ou estados que permitem fraude. DTOs específicos por caso de uso, minimização de campos e autorização por recurso reduzem a exposição.
* **Violação de invariantes:** gravar diretamente no banco, aceitar transições de estado vindas do cliente ou dividir uma regra atômica entre contextos pode contornar regras do domínio. As mudanças devem passar por operações que validem invariantes; limites entre agregados exigem concorrência otimista, eventos e reconciliação quando necessário.
* **Limites de contexto mal definidos:** um serviço pode interpretar `cliente`, `pedido` ou permissões de maneira diferente de outro. Contratos explícitos, validação no receptor e políticas de autorização próprias de cada contexto evitam que uma premissa externa conceda acesso indevido.
* **Eventos como canal de vazamento ou fraude:** eventos podem carregar mais dados que o necessário, ser reproduzidos ou processados por consumidores não autorizados. Publique apenas os campos necessários, controle quem produz e consome, valide versão/origem e preserve idempotência.
* **Anti-corruption layer insuficiente:** ao traduzir sistemas externos, não propague cegamente identificadores, estados, permissões ou dados não confiáveis para o modelo interno. A camada deve validar, normalizar e registrar a origem das informações antes de aplicar regras de negócio.
