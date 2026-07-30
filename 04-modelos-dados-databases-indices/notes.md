# Databases

Forma de organizar dados de forma estruturada, possibilitando seu armazenamento, gerenciamento e disponibilidade através de um padrão estabelecido.

Camada intermediária entre o cliente, o dados e o disco onde o dado está persistido. O usuário do dado não precisa lidar diretamente com a manipulação dos dados no arquivo do disco.

Em sistema distribuídos, níveis de consistência, disponibilidade, tolerância a particionamentos, performance e etc precisam ser planejados com cuidado ainda maior que em sistemas monolíticos.

## Tipos de bancos de dados

O tipo escolhido para uma solução tem que ser decidido olhando para as features que serão implementadas, os requisitos e o custo.

### Bancos Relacionais

Modelo de Codd (Artigo - 1970)

Baseado em Tabelas, Tuplas (linhas) e Colunas

Entidades do mundo real modeladas conforme as características de interesse para o problema que se quer resolver, de forma que se inter-relacionam.

A sua forma é baseada em schemas declarativos que definem estrutura, componentes, tipos de cada cada, chaves identificadoras, relacionamentos entre entidades.

Implementam ACID (Atomicidade, Consistência, Isolamento, Durabilidade), buscando consistência forte, integridade referencial forte, cenários transacionais e foco em integridade e durabilidade. Trade-off: melhor para dados estruturados e transações críticas, mas menos escaláveis horizontalmente.

![alt text](bancos-relacionais.png)

Exemplos de sistemas de gerenciamento de bancos de dados **focados** (outros modelos podem ser suportados, porém mais trabalhoso e custoso de implementar) no modelo relacional:
* MySQL
* MariaDB
* PostgreSQL
* Oracle
* SQLServer

### Bancos Não-Relacionais

Esquemas flexíveis, permitindo evolução sem migrações custosas

Dados semi-estruturados e não estruturados

Consistência eventual (relaxam ACID em favor de disponibilidade)

Diversos formatos de dados: Documentos (ex.: JSON), chave-valor, grafos, colunares

Otimizados para escalabilidade horizontal por sharding e replicação

Garantias reduzidas de atomicidade transacional, adequados para dados não críticos ou de leitura

Exemplos de sistemas de gerenciamento de bancos de dados **focados** (outros modelos podem ser suportados, porém mais trabalhoso e custoso de implementar) no modelo não-relacional:
* MongoDB
* Cassandra
* ElasticSearch
* DynamoDB
* Redis
* Memcached

### Modelos NewSQL

Tentativa de resolver o trade-off ACID + Escalabilidade Horizontal
Sharding e Replicação
Alto acoplamento no protocolo de consenso (ex.: RAFT/Paxos)

Exemplos:
* CockroachDB
* Google Cloud Spanner
* MemSQL
* Altibase


### Modelos em memória

Uso de RAM otimizando para velocidade (disco é muito mais lento, porém mais barato)
Latência em tempo de nanosegundos
Modelo tipicamente key-value, não estruturado
Volatilidade: perda de dados em falhas (mitigado com persistência eventual em disco)
Escalabilidade horizontal via hash consistente e replicação
Ideais para cache, sessions, counters e workloads read-intensive
Dados precisam ser reconstituíveis a partir do banco persistente em caso de falha

Exemplos: Redis, Memcached

### Bancos Time-Series (TSDB)

Append-only: dados novos são apenas inseridos, nunca modificados
Indexados pelo timestamp preciso de inserção (ordenação natural)
Otimizados para alta volumetria de escrita (ingestão massiva)
Expurgo automático (retention policy): descarta dados antigos automaticamente
Compressão temporal: agregam valores por períodos (1min, 1h, 1d)
Usos: métricas de sistema, logs agregados, séries de preços, dados de sensores IoT

Exemplos:
* Timescale
* Prometheus
* InfluxDB
* Graphite

## Níveis de consistência

A escolha do nível de consistência do dado é uma das mais importantes decisões de arquitetura de um sistema distribuído. A consistência forte garante que todos os nós vejam o mesmo dado ao mesmo tempo, enquanto a consistência eventual permite que diferentes nós possam ter visões diferentes do dado por um período de tempo. Essa escolha tanto impacta a experiência do usuário (performance, confiabilidade transacional, disponibilidade) quanto a complexidade do sistema, e deve ser feita com base nos requisitos de negócio e nas características do sistema.

Em sistemas bancários, por exemplo, a consistência forte é crucial para garantir que transações financeiras sejam processadas corretamente. Já em sistemas de redes sociais, a consistência eventual pode ser aceitável, permitindo maior escalabilidade e disponibilidade.

**Normalmente**, o nível de confiabilidade impacta na performance do sistema, pois a consistência forte exige mais comunicação entre os nós para garantir que todos tenham a mesma visão do dado, enquanto a consistência eventual permite maior paralelismo e menos overhead de comunicação. Podemos escolher níveis aceitáveis de consistência para diferentes partes do sistema, dependendo das necessidades específicas de cada operação ou serviço, ou do estado atual do sistema (por exemplo, durante picos de carga ou falhas de rede a consistência pode ser relaxada para manter a disponibilidade).

### Consistência Forte

Também chamada de consistência linearizável (sequencial), garante que todas as leituras retornem o valor mais recente escrito, independentemente de qual nó do sistema distribuído esteja respondendo à solicitação. Isso significa que, após uma operação de escrita ser confirmada, qualquer leitura subsequente refletirá essa escrita. Quanto maior o nível de consistência, maior garantia que cada nó do sistema tenha a mesma visão do dado, independente to tempo necessário para propagar a informação entre os nós. 

Essa abordagem é essencial em sistemas onde a precisão e a integridade dos dados são críticas, como em transações financeiras ou sistemas de controle industrial.

Estado consistente -> estado consistente

É preferível falhar uma escrita a permitir que leituras retornem dados inconsistentes.

No modelo CAP, seriam consistentes e disponíveis, mas não tolerantes a particionamento (CA). Em sistemas distribuídos, a consistência forte pode ser alcançada através de protocolos de consenso, como Paxos ou Raft, que coordenam as operações entre os nós para garantir que todos concordem sobre o estado atual do sistema.

Exemplos:
* MySQL
* MariaDB
* PostgreSQL
* Sql Server
* Oracle
* Cassandra (com consistência configurável - Quorum ALL)
* ScyllaDB (com consistência configurável - Quorum ALL)
* DynamoDB (com consistência configurável - Consistency true)

Quorum ALL é uma configuração de consistência em sistemas distribuídos que exige que todas as réplicas de um dado específico concordem sobre a operação antes que ela seja considerada bem-sucedida. Isso garante que qualquer leitura subsequente retornará o valor mais recente, mas pode impactar a disponibilidade e a latência do sistema, especialmente em cenários de falha de nós ou partições de rede. Mesmos bancos NoSQL podem ser configurados para operar com consistência forte, com custo de performance e disponibilidade.

### Consistência Eventual

Também conhecido como Replicação Assíncrona, em que a confirmação é feita em um ou mais nós, mas não necessariamente em todos os nós do cluster. Isso significa que, após uma operação de escrita ser confirmada, pode levar algum tempo para que todas as réplicas do dado sejam atualizadas. Durante esse período, leituras subsequentes podem retornar valores desatualizados.

Pode permitir alta disponibilidade, pois mesmo que alguns nós estejam indisponíveis, o sistema ainda pode aceitar operações de escrita e leitura em outros nós. No entanto, isso também significa que há um risco de leituras inconsistentes, onde diferentes nós podem retornar valores diferentes para a mesma chave.

Possui tolerância a particionamento.

Estratégias de resolução de conflitos (last-write-wins, vector clocks, CRDTs)

Alto Throughput, baixa latência.

Exemplos:
* ScyllaDB (com consistência configurável - Quorum ONE)
* Cassandra (com consistência configurável - Quorum ONE)
* DynamoDB (com consistência configurável - Consistency false)
* CouchDB
* MongoDB (com consistência configurável - Read Preference Secondary)
* ElasticSearch

## Modelos de dados

### Modelos orientados a tuplas (linhas e colunas)

Organizam os dados em tabelas formadas por linhas e colunas. Cada linha, também chamada de tupla, representa um registro; cada coluna representa um atributo com nome e tipo definidos. São a base dos bancos relacionais e normalmente utilizam SQL para definição, consulta e manipulação dos dados.

Possuem schema explícito, que define tabelas, tipos, restrições e relacionamentos. Chaves primárias identificam registros, enquanto chaves estrangeiras conectam tabelas e ajudam a garantir a integridade referencial. Por meio de joins, é possível combinar entidades relacionadas sem armazenar repetidamente todas as suas informações.

Os dados costumam ser normalizados para reduzir duplicação e anomalias de atualização. Entretanto, consultas que combinam muitas tabelas podem se tornar complexas e custosas. Em cenários de leitura intensiva, alguma desnormalização pode diminuir a quantidade de joins, em troca de maior duplicação e complexidade nas escritas.

Em bancos com armazenamento orientado a linhas, os valores de um registro são mantidos próximos fisicamente. Isso favorece operações que leem ou alteram várias colunas de poucas linhas, como buscar um usuário, atualizar um pedido ou processar uma transação. Consultas analíticas que leem poucas colunas de milhões de registros tendem a ser mais eficientes em armazenamento colunar.

Índices permitem localizar registros sem percorrer toda a tabela e são importantes para filtros, ordenações e joins. Em contrapartida, ocupam espaço e aumentam o custo de inserções e atualizações. Sua escolha deve acompanhar os padrões reais de consulta da aplicação.

Esse modelo é especialmente adequado a operações transacionais e regras de negócio que exigem consistência. Bancos relacionais normalmente oferecem transações ACID, permitindo que alterações em múltiplas tabelas sejam tratadas como uma única operação.

Vantagens:
* Schema explícito e validação dos dados
* Relacionamentos e consultas complexas por meio de joins
* Transações e integridade referencial
* Linguagem de consulta padronizada e ecossistema maduro

Trade-offs:
* Alterações de schema podem exigir migrações
* Muitos joins podem aumentar a latência e o custo das consultas
* Escalabilidade horizontal costuma exigir particionamento e maior complexidade operacional
* Não é a melhor organização física para análises sobre poucas colunas e grandes volumes de linhas

Casos de uso comuns: sistemas financeiros, pedidos e pagamentos, cadastros, estoques, ERPs e aplicações com relacionamentos bem definidos.

Exemplos:
* PostgreSQL
* MySQL
* MariaDB
* Oracle
* SQL Server

### Colunares

Armazenam juntos os valores de uma mesma coluna, em vez de manter todos os campos de uma linha próximos fisicamente. Assim, uma consulta pode ler apenas as colunas necessárias, evitando carregar dados que não serão utilizados.

Esse modelo favorece cargas analíticas (**OLAP**), que normalmente percorrem muitas linhas, selecionam poucas colunas e realizam agregações como soma, média, contagem e agrupamento. Por exemplo, calcular o total de vendas por região exige apenas as colunas de valor e região, mesmo que a tabela possua dezenas de outros campos.

Valores de uma mesma coluna costumam ter o mesmo tipo e frequentemente se repetem. Isso permite alta compressão e reduz o volume lido do disco e transferido para a memória. Muitos bancos colunares também processam valores em lotes, utilizando execução vetorizada para aproveitar melhor a CPU.

Os dados geralmente são inseridos em lotes ou por operações de append. Atualizações pontuais, exclusões frequentes e transações sobre registros individuais tendem a ser menos eficientes que em bancos orientados a linhas. Por esse motivo, é comum manter as operações transacionais em um banco OLTP e enviar seus dados para um banco colunar por ETL, ELT ou CDC.

A modelagem costuma ser orientada às consultas analíticas. Estruturas desnormalizadas, como tabelas fato e dimensão, podem reduzir joins e acelerar relatórios. A ordenação, o particionamento e a distribuição dos dados devem considerar os filtros mais frequentes para diminuir a quantidade de blocos examinados.

Bancos colunares não são equivalentes a bancos de **coluna larga**. Os colunares organizam fisicamente os valores por coluna para otimizar análises; bancos de coluna larga distribuem dados por chaves de partição e famílias de colunas, sendo projetados para alta escala operacional.

Vantagens:
* Leitura eficiente de poucas colunas em grandes volumes de dados
* Alta compressão e menor uso de I/O
* Bom desempenho em agregações e consultas analíticas
* Escalabilidade para data warehouses e grandes históricos

Trade-offs:
* Atualizações e exclusões pontuais podem ser custosas
* Menos adequado para transações frequentes sobre registros individuais
* Inserções unitárias podem ter desempenho inferior ao de cargas em lote
* A escolha inadequada de partições ou ordenação pode causar varreduras extensas

Casos de uso comuns: data warehouses, Business Intelligence, relatórios, análise de eventos, métricas e exploração de grandes volumes históricos.

Exemplos:
* ClickHouse
* Amazon Redshift
* Google BigQuery
* Snowflake
* Apache Druid


### Coluna Larga

Organizam os dados em linhas identificadas por uma chave e em famílias de colunas. Cada linha pode possuir um conjunto diferente de colunas, permitindo armazenar registros esparsos e semi-estruturados sem reservar espaço para campos ausentes.

A chave de partição determina em qual nó os dados serão armazenados. Dentro de uma partição, colunas de agrupamento podem definir a ordenação dos registros e permitir leituras eficientes por intervalo. Por exemplo, eventos podem ser particionados por dispositivo e ordenados pelo horário em que ocorreram.

A modelagem é orientada aos padrões de consulta: primeiro são definidas as leituras necessárias e depois as tabelas que conseguem atendê-las diretamente. Como joins e agregações complexas geralmente não são o foco, é comum duplicar dados em diferentes tabelas para responder a consultas distintas.

Esses bancos são projetados para distribuir grandes volumes de dados entre vários nós, oferecendo alta disponibilidade e elevado throughput de leitura e escrita. Muitos permitem configurar o nível de consistência por operação, escolhendo quantas réplicas devem responder antes que uma leitura ou escrita seja confirmada.

A escolha da chave de partição é uma decisão central. Chaves com baixa cardinalidade ou tráfego concentrado podem criar *hot partitions*, enquanto partições muito grandes dificultam sua distribuição e manutenção. Consultas que não informam a chave normalmente exigem varreduras custosas ou não são permitidas.

Apesar do nome, bancos de coluna larga não são bancos colunares analíticos. Eles usam famílias de colunas para organizar e distribuir registros por chave, enquanto bancos colunares armazenam valores da mesma coluna juntos para acelerar consultas OLAP.

Vantagens:
* Escalabilidade horizontal e alta disponibilidade
* Alto throughput para grandes volumes de leitura e escrita
* Estrutura flexível para dados esparsos
* Consultas previsíveis e eficientes quando incluem a chave de partição

Trade-offs:
* Modelagem fortemente dependente dos padrões de consulta
* Duplicação de dados e maior complexidade nas atualizações
* Suporte limitado a joins, agregações e consultas ad hoc
* Chaves mal escolhidas podem causar partições grandes ou sobrecarregadas

Casos de uso comuns: séries de eventos, telemetria, histórico de atividades, feeds, mensagens, dados de IoT e aplicações com grande volume distribuído de escritas.

Exemplos:
* Apache Cassandra
* ScyllaDB
* Apache HBase
* Google Cloud Bigtable

### Relação entre modelos de linhas, colunas e coluna larga

Os três modelos utilizam os conceitos de linhas e colunas, mas os organizam com objetivos diferentes. Modelos orientados a linhas e colunares descrevem principalmente como os valores são armazenados fisicamente; coluna larga descreve uma forma de modelar e distribuir linhas flexíveis por chave.

Considere os mesmos dados representados logicamente em uma tabela:

| id | nome | cidade | total |
|---|---|---|---:|
| 1 | Ana | Salvador | 100 |
| 2 | João | Recife | 200 |

Em um armazenamento **orientado a linhas**, os valores de cada registro ficam próximos:

```text
[1, Ana, Salvador, 100]
[2, João, Recife, 200]
```

Em um armazenamento **colunar**, os valores da mesma coluna ficam próximos:

```text
id:     [1, 2]
nome:   [Ana, João]
cidade: [Salvador, Recife]
total:  [100, 200]
```

Em um banco de **coluna larga**, cada linha é localizada por uma chave e pode possuir diferentes famílias e conjuntos de colunas:

```text
cliente:1
  perfil:nome   = Ana
  perfil:cidade = Salvador
  vendas:total  = 100

cliente:2
  perfil:nome      = João
  perfil:cidade    = Recife
  vendas:total     = 200
  contato:telefone = 9999-9999
```

O termo “larga” significa que uma linha pode conter muitas colunas, inclusive colunas ausentes em outras linhas. Não significa que os valores sejam armazenados fisicamente por coluna como em um banco colunar analítico.

| Modelo | Organização principal | Melhor para | Exemplos |
|---|---|---|---|
| Orientado a linhas | Campos de um registro ficam próximos | Transações e acesso a registros individuais | PostgreSQL, MySQL |
| Colunar | Valores de uma coluna ficam próximos | Agregações e análises sobre muitas linhas | ClickHouse, BigQuery |
| Coluna larga | Linhas flexíveis distribuídas por chave e famílias de colunas | Grandes volumes de leitura e escrita distribuídas | Cassandra, HBase |

Resumindo: o modelo orientado a linhas agrupa por **registro**, o colunar agrupa por **atributo**, e o de coluna larga distribui **linhas flexíveis por chave**.

### Documentos

Organizam os dados em documentos autocontidos, normalmente representados em formatos como JSON, BSON ou XML. Cada documento possui um identificador único e reúne os atributos de uma entidade ou de um agregado de negócio, inclusive objetos e listas aninhadas.

Documentos da mesma coleção podem possuir campos diferentes. Essa flexibilidade facilita a evolução do modelo e o armazenamento de dados semi-estruturados, mas não elimina a necessidade de schema: estrutura, tipos e campos obrigatórios ainda devem ser validados pelo banco ou pela aplicação para evitar dados inconsistentes.

O documento deve ser modelado de acordo com os principais padrões de acesso. Informações que são consultadas e modificadas juntas podem ser armazenadas no mesmo documento (**embedding**), reduzindo joins e permitindo recuperar um agregado em uma única leitura. Por exemplo, um pedido pode conter seus itens e os endereços utilizados na compra.

Quando um dado é compartilhado por muitos documentos, cresce sem limite ou possui ciclo de vida independente, é preferível guardar apenas sua referência (**referencing**). Isso reduz duplicação e documentos excessivamente grandes, mas exige consultas adicionais, joins quando suportados ou composição na aplicação.

Em geral, inserções e atualizações sobre um único documento são atômicas. Transações envolvendo vários documentos podem existir, dependendo do banco, porém costumam aumentar latência, contenção e complexidade; se forem frequentes, podem indicar que os limites dos agregados foram definidos incorretamente ou que outro modelo de dados é mais adequado.

Os campos internos podem ser indexados, inclusive propriedades aninhadas e elementos de arrays. Índices aceleram leituras, mas consomem armazenamento e aumentam o custo das escritas. Consultas em campos sem índice podem exigir a varredura completa da coleção.

Em sistemas distribuídos, a chave de partição ou de **sharding** deve ser escolhida considerando a distribuição dos dados e das requisições. Uma chave com baixa cardinalidade ou valores concentrados pode criar *hot partitions*; consultas que não incluem a chave de partição podem precisar acessar vários nós.

Vantagens:
* Modelo próximo aos objetos usados pela aplicação
* Schema flexível e evolução incremental
* Boa localidade de dados para leitura de agregados completos
* Escalabilidade horizontal por particionamento e replicação

Trade-offs:
* Duplicação e risco de inconsistência ao desnormalizar dados
* Relacionamentos muitos-para-muitos e joins complexos são menos naturais
* Atualizações em massa de dados duplicados podem ser custosas
* Documentos muito grandes ou arrays sem limite prejudicam leitura, escrita e distribuição

Casos de uso comuns: catálogos de produtos com atributos variáveis, perfis de usuários, gerenciamento de conteúdo, carrinhos de compra, pedidos e configurações.

Exemplos:
* MongoDB
* CouchDB
* Amazon DocumentDB
* Azure Cosmos DB

### LSM-Trees



### Chave-valor

Organizam os dados como um conjunto de pares formados por uma chave única e um valor associado. A chave funciona como o endereço do dado: a aplicação a informa para inserir (`put`), recuperar (`get`) ou remover (`delete`) um valor, sem precisar percorrer todos os registros.

O valor pode ser um texto, número, objeto serializado ou conjunto de bytes. Em implementações mais simples, o banco o trata como uma estrutura opaca e não conhece seus campos internos. Portanto, para consultar um usuário pelo e-mail, por exemplo, é necessário criar uma chave específica para esse acesso ou manter um índice em outro local; não é possível assumir que o banco pesquisará dentro do valor.

A modelagem é orientada aos padrões de acesso. Chaves como `usuario:123`, `sessao:token` ou `produto:456:estoque` expressam o tipo e a identidade do dado e evitam colisões. Chaves compostas também podem representar relações e diferentes formas de consulta, mas a duplicação criada por esses acessos deve ser mantida consistente pela aplicação.

A busca por uma chave costuma ter baixa latência e custo próximo de constante, pois pode ser implementada com uma tabela hash. Em sistemas distribuídos, um hash da chave normalmente determina a partição responsável pelo dado, facilitando a distribuição entre os nós. Algumas implementações mantêm as chaves ordenadas e permitem consultas por prefixo ou intervalo, mas isso não é uma característica garantida pelo modelo.

Uma chave com tráfego muito maior que as demais pode se tornar uma **hot key** e sobrecarregar uma única partição, mesmo que o volume total esteja bem distribuído. Isso pode ser mitigado com cache local, replicação de leitura ou divisão do valor em várias chaves, desde que a aplicação consiga combinar os resultados e aceitar a complexidade adicional.

Operações sobre uma única chave geralmente são atômicas. Alguns bancos também oferecem incrementos, comparação e troca (**compare-and-set**), expiração por **TTL** e operações sobre estruturas como listas ou conjuntos. Essas funcionalidades são úteis para contadores, locks, idempotência e cache, mas variam entre produtos e não devem ser consideradas propriedades universais do modelo chave-valor.

Persistência, consistência e durabilidade dependem da implementação. Um banco em memória pode priorizar latência e aceitar perda de dados, enquanto um serviço distribuído persistente pode replicar os valores em disco e oferecer consistência configurável. Por isso, o fato de dois bancos usarem o mesmo modelo não significa que possuam as mesmas garantias.

Vantagens:
* Modelo simples e operações previsíveis
* Leituras e escritas por chave com baixa latência
* Particionamento natural e boa escalabilidade horizontal
* Adequado para grandes volumes quando os padrões de acesso são conhecidos

Trade-offs:
* Consultas sem a chave exigem índices auxiliares ou varreduras custosas
* Pouco suporte a filtros, joins, agregações e consultas ad hoc
* A aplicação assume maior responsabilidade pela modelagem e consistência de dados duplicados
* Hot keys e chaves mal distribuídas podem concentrar carga em uma partição
* Transações envolvendo várias chaves podem ser limitadas ou mais caras

Casos de uso comuns: cache, sessões de usuário, tokens, preferências e configurações, contadores, rate limiting, registros de idempotência e consultas simples por identificador.

Exemplos:
* Redis
* Memcached
* Amazon DynamoDB
* Riak KV
* Aerospike


## Indexação

Normalmente, consultas feitas necessitam percorrer todas as linhas de uma base para encontrar a/as linha/s que serão retornadas/modificadas/adicionadas. Isso é custoso e lento, principalmente em bases grandes. Para otimizar esse processo, são criados índices que permitem localizar rapidamente os registros desejados.

### Page Size

Pages são blocos de dados que armazenam registros de uma tabela ou índice. O tamanho da página influencia a quantidade de dados lidos ou escritos em cada operação de I/O, afetando a performance do banco. 

Páginas menores podem reduzir o desperdício de espaço e melhorar a granularidade das operações, mas podem aumentar o número de operações de I/O necessárias para ler ou escrever grandes volumes de dados, pois um maior número de páginas precisa ser aberto, lido e fechado. 

Páginas maiores podem aumentar a eficiência em leituras sequenciais, pois mais dados relacionados estão disponíveis em uma única operação de I/O, mas podem desperdiçar espaço se os registros forem pequenos ou esparsos. Quando uma consulta é simples demais, pode gerar um custo maior ter que abrir uma página grande para ler apenas um registro, por exemplo, então é mais indicado para consultas que retornam muitos registros, como relatórios e análises.

Nem todo banco implementa o conceito de páginas, mas a maioria dos bancos relacionais e alguns bancos NoSQL utilizam esse conceito para otimizar o acesso aos dados. O tamanho da página pode ser configurado em alguns bancos, enquanto em outros é fixo. A escolha do tamanho da página deve considerar o padrão de acesso aos dados, o tamanho médio dos registros e a quantidade de memória disponível para cache.

### Indexação colunar

Diferente do page size, que é um conceito físico de armazenamento, a indexação colunar é uma técnica de organização lógica dos dados que permite acelerar consultas analíticas. Em bancos colunares, os valores de uma mesma coluna são armazenados juntos, o que facilita a leitura de grandes volumes de dados e a aplicação de filtros e agregações.

Possui compressão eficiente, pois valores repetidos podem ser representados de forma compacta, reduzindo o espaço ocupado e o tempo de leitura. Além disso, a indexação colunar permite varreduras rápidas, pois apenas as colunas relevantes para a consulta são lidas, evitando o carregamento de dados desnecessários.

### Indexação por B-Tree

Usa uma estrutura de árvore balanceada para organizar os dados de forma hierárquica. Cada nó da árvore contém chaves e ponteiros para os registros ou para outros nós, permitindo buscas rápidas e eficientes. A B-Tree é especialmente útil para consultas que envolvem intervalos de valores, como "encontre todos os registros com idade entre 20 e 30 anos".

Se eu quero fazer uma seleção de um usuário com ID determinado, sem B-Tree, o banco teria que percorrer todas as linhas da tabela para encontrar o registro correspondente. Com a B-Tree, podemos ir direto num bloco que contenha os IDs num range que contenha o ID desejado, e então percorrer apenas os registros dentro desse bloco, reduzindo significativamente o tempo de busca.

Normalmente são os bancos relacionais que utilizam B-Trees para indexação, mas alguns bancos NoSQL também podem implementar essa estrutura para otimizar consultas.

### Indexação por Hash

As buscas são feitas de forma direta, utilizando uma função de hash que mapeia a chave de busca para um endereço específico onde o registro está armazenado. Isso permite acesso rápido e eficiente, especialmente para consultas de igualdade, como "encontre o usuário com ID 123".


```text
Chave de busca: "usuario:123"
Função de hash: hash("usuario:123") -> 0x1A2B
Endereço de armazenamento: 0x1A2B -> Registro do usuário com ID 123
```

O tempo de busca é constante, pois a função de hash calcula diretamente o local do registro, sem necessidade de percorrer uma estrutura hierárquica. No entanto, a indexação por hash não é adequada para consultas que envolvem intervalos de valores ou ordenação, pois os registros não estão organizados de forma sequencial.

Colisões podem ocorrer quando diferentes chaves de busca produzem o mesmo valor de hash. Para lidar com colisões, técnicas como encadeamento (listas ligadas) ou endereçamento aberto (procurar o próximo espaço disponível) são utilizadas. A escolha da função de hash e do método de resolução de colisões é crucial para manter a eficiência da indexação.

Um bucket é uma unidade de armazenamento que agrupa registros com base no valor de hash da chave. Cada bucket contém uma lista de registros que compartilham o mesmo valor de hash, permitindo que a busca seja feita rapidamente dentro desse grupo. A distribuição uniforme dos registros entre os buckets é importante para evitar sobrecarga em alguns buckets e garantir desempenho consistente.

visualização de buckets:

```text
Bucket 0x1A2B: [Registro do usuário com ID 123, Registro do usuário com ID 456]
Bucket 0x3C4D: [Registro do usuário com ID 789, Registro do usuário com ID 101]

Busca: hash("usuario:123") -> Bucket 0x1A2B -> Busca linear -> Registro do usuário com ID 123
```

### Índices invertidos

Permitem buscas rápidas em campos de texto, como títulos, descrições ou conteúdo de documentos. Em vez de armazenar os dados na ordem em que foram inseridos, o índice invertido cria uma lista de termos e aponta para os documentos ou registros que contêm cada termo.

É o padrão usado em full-text search, onde o usuário pode procurar por palavras-chave em grandes volumes de texto. O índice invertido permite localizar rapidamente todos os documentos que contêm um determinado termo, mesmo que o termo apareça em diferentes posições ou contextos.

Os casos de uso indicados são sistemas de busca, análise de logs, recomendação de conteúdo e qualquer aplicação que exija pesquisa eficiente em campos textuais. Bancos de dados NoSQL, como Elasticsearch e Solr, utilizam índices invertidos para fornecer funcionalidades avançadas de busca e filtragem.

Exemplo de índice invertido:

```text
Termo: "banco"
Documentos: [doc1, doc3, doc5]
Termo: "dados"
Documentos: [doc2, doc3, doc4]
Termo: "indexação"
Documentos: [doc1, doc4, doc5]
```

Há casos em que é possível pesquisar termos por similaridade, utilizando técnicas como stemming, lematização e n-grams, que permitem encontrar variações de palavras ou expressões relacionadas. Isso aumenta a relevância dos resultados e melhora a experiência do usuário em sistemas de busca e recuperação de informações.


## Pontos relevantes a segurança da informação e appsec

### Acesso ao banco e proteção dos dados

* O banco não deve ficar diretamente exposto à internet. O acesso deve ser limitado por rede, autenticação forte e, quando aplicável, TLS mútuo.
* Aplicações, pessoas, rotinas de migração e pipelines de dados devem usar identidades distintas e seguir o princípio do menor privilégio. Uma credencial de leitura não deve alterar schemas, e uma aplicação não deve possuir privilégios administrativos.
* Credenciais não devem ser armazenadas no código-fonte, em imagens de contêiner ou em arquivos versionados. Devem ser mantidas em um gerenciador de segredos, possuir rotação e, de preferência, ser temporárias.
* Dados sensíveis devem ser classificados e minimizados. Senhas precisam ser armazenadas com funções próprias para derivação de senha, como Argon2id, scrypt ou bcrypt, e não apenas criptografadas ou submetidas a hashes rápidos.
* Criptografia em trânsito e em repouso reduz a exposição causada por interceptação, furto de disco, snapshots ou backups. As chaves devem ser gerenciadas separadamente dos dados e possuir políticas de acesso, rotação e recuperação.
* Autorização deve ser aplicada no servidor a cada operação. Em sistemas multi-tenant, confiar somente em um `tenant_id` enviado pelo cliente pode causar acesso indevido entre clientes (**Broken Object Level Authorization**); filtros obrigatórios, políticas de *row-level security* e testes de isolamento ajudam a evitar esse problema.
* Logs de auditoria devem registrar acessos e alterações relevantes sem armazenar senhas, tokens, dados pessoais desnecessários ou consultas completas contendo informações sensíveis. Os próprios logs precisam de controle de acesso e proteção contra alteração.

### Consultas, schemas e modelos de dados

* Consultas construídas por concatenação permitem **SQL Injection**. Devem ser usados parâmetros preparados, validação de entradas e contas com privilégios restritos. ORMs reduzem parte do risco, mas consultas nativas, ordenações e nomes de campos montados dinamicamente ainda exigem validação por lista de valores permitidos.
* Bancos de documentos e mecanismos de busca também estão sujeitos a **NoSQL/Query Injection**. Objetos recebidos do cliente não devem ser repassados diretamente como filtros, pois operadores como `$ne`, `$where`, scripts ou partes de uma DSL podem alterar a semântica da consulta e contornar autenticação ou autorização.
* Schema flexível não significa ausência de validação. Campos desconhecidos, tipos inesperados, documentos muito profundos e arrays sem limite podem provocar corrupção lógica, *mass assignment*, consumo excessivo de memória ou documentos grandes usados para negação de serviço.
* Restrições de banco, como tipos, `NOT NULL`, chaves estrangeiras e unicidade, complementam a validação da aplicação e protegem a integridade mesmo diante de falhas, concorrência ou diferentes serviços escrevendo na mesma base.
* Dados serializados não devem ser desserializados com mecanismos que permitam instanciar tipos ou executar código arbitrário. O formato e o tamanho do valor precisam ser validados antes do processamento.
* Dados duplicados por desnormalização podem permanecer desatualizados. Se um atributo usado para autorização ou privacidade for copiado para vários documentos ou tabelas, uma revogação incompleta pode manter acessos indevidos.

### Consistência e sistemas distribuídos

* Consistência eventual pode fazer uma réplica aceitar temporariamente uma sessão revogada, uma permissão antiga, um limite já consumido ou um token marcado como inválido. Dados de autenticação, autorização, saldo, estoque crítico, idempotência e *rate limiting* precisam de garantias compatíveis com o impacto de uma leitura desatualizada.
* Operações do tipo “verificar e depois alterar” são vulneráveis a condições de corrida e **TOCTOU** (*time-of-check to time-of-use*). Transações, restrições de unicidade, operações atômicas, *compare-and-set* ou controle de versão devem ser usados conforme o caso.
* Retentativas decorrentes de falhas de rede podem executar a mesma operação mais de uma vez. Operações sensíveis devem ser idempotentes e associadas a uma chave de idempotência validada no mesmo limite transacional da alteração.
* Partições de rede e cenários de *split-brain* podem gerar escritas conflitantes. Estratégias como **last-write-wins** podem descartar uma alteração legítima ou restaurar um estado menos seguro se dependerem de relógios dessincronizados. A resolução de conflitos deve preservar invariantes de segurança, e não apenas escolher o evento mais recente.
* Protocolos de replicação e consenso também precisam de autenticação, criptografia e controle de associação ao cluster. Um nó não autorizado pode ler dados, inserir eventos, participar de eleições ou comprometer a integridade das réplicas.

### Particionamento, disponibilidade e abuso de recursos

* Chaves previsíveis podem facilitar enumeração de registros se a autorização estiver incorreta. Identificadores difíceis de adivinhar ajudam, mas não substituem a verificação de permissão sobre cada objeto.
* **Hot keys**, **hot partitions** e chaves de partição escolhidas pelo usuário podem ser exploradas para concentrar carga em um único nó e causar negação de serviço. A distribuição das chaves, limites por cliente e métricas por partição devem ser monitorados.
* Consultas sem limite, filtros sem índice, ordenações custosas, agregações amplas e acesso a múltiplos shards podem causar **application-level DoS**. Devem existir paginação com limite máximo, *timeouts*, cotas, limites de complexidade e cancelamento de consultas.
* O esgotamento do *pool* de conexões também pode indisponibilizar a aplicação. É necessário limitar conexões, encerrar transações rapidamente e aplicar *timeouts* de aquisição, execução e ociosidade.
* A alta disponibilidade não garante recuperação contra exclusão acidental, ransomware ou corrupção lógica, pois a replicação pode propagar o problema. Backups versionados, isolados e periodicamente testados são necessários para recuperação.

### Cache e bancos chave-valor

* Redis, Memcached e serviços semelhantes não devem ser tratados como redes confiáveis por padrão nem expostos publicamente. Devem possuir autenticação, isolamento de rede, TLS quando suportado e comandos administrativos restritos.
* Chaves que contêm tokens, e-mails ou outros dados sensíveis podem vazar por logs, métricas e ferramentas de observabilidade. É preferível usar identificadores opacos ou hashes apropriados e evitar dados sensíveis no nome da chave.
* Sessões armazenadas em cache precisam de TTL, renovação e revogação coerentes. IDs de sessão devem ter alta entropia e ser substituídos após autenticação ou mudança de privilégio para prevenir fixação de sessão.
* **Cache poisoning** pode ocorrer quando dados de usuários ou contextos diferentes compartilham uma chave incompleta. A chave deve considerar todos os fatores que alteram a resposta, como tenant, usuário, idioma e permissão, sem permitir que conteúdo privado seja servido a outro contexto.
* Evicção, reinício ou perda de um banco em memória não pode remover controles essenciais de forma insegura. Se idempotência, bloqueios ou *rate limits* dependem do cache, a aplicação deve definir explicitamente o comportamento em caso de falha.
* Locks distribuídos exigem cuidado com expiração, renovação e clientes pausados. Um *fencing token* pode impedir que um antigo detentor do lock continue escrevendo depois que outro cliente adquiriu o recurso.

### Índices e mecanismos de busca

* Índices aceleram consultas, mas criam cópias adicionais dos dados. Índices, réplicas de leitura e arquivos temporários precisam dos mesmos controles de acesso, retenção e criptografia da fonte original.
* Indexar campos sensíveis aumenta sua superfície de exposição. Mesmo quando o documento original é removido, o dado pode permanecer em índices, caches, segmentos antigos, snapshots ou réplicas até os processos de expurgo terminarem.
* Índices de busca não devem permitir que um usuário descubra documentos aos quais não tem acesso. O filtro de autorização deve fazer parte da própria consulta; filtrar resultados apenas depois da busca pode vazar contagens, trechos, sugestões ou existência de termos.
* APIs de busca devem restringir campos, operadores, expressões regulares, scripts e profundidade da consulta. Regex maliciosas, consultas muito amplas ou DSLs livres podem consumir CPU e memória e resultar em negação de serviço.
* Índices sobre dados de baixa cardinalidade ou atributos sensíveis podem facilitar inferências por tempo de resposta, contagens ou combinações de filtros. Respostas e métricas expostas ao cliente devem evitar revelar informações agregadas não autorizadas.

### Bancos analíticos, séries temporais e pipelines

* ETL, ELT e CDC ampliam o número de cópias e serviços com acesso aos dados. Cada destino deve preservar classificação, autorização, criptografia, retenção e requisitos de exclusão da origem.
* Data warehouses concentram grandes volumes históricos e permitem cruzamentos capazes de reidentificar pessoas mesmo após a remoção de identificadores diretos. Acesso por finalidade, mascaramento, pseudonimização e limitação de exportações reduzem esse risco.
* Logs, métricas e séries temporais frequentemente recebem conteúdo controlado pelo usuário. Além de evitar segredos e dados pessoais, é necessário prevenir **log injection**, neutralizando quebras de linha ou campos que possam forjar eventos e alertas.
* Políticas de retenção e TTL precisam considerar requisitos legais, investigações e privacidade. Expirar o dado principal não garante sua remoção de backups, réplicas, índices e sistemas derivados.

### Operação segura

* SGBDs, drivers e extensões devem ser atualizados e configurados de forma segura. Funcionalidades não utilizadas, procedimentos perigosos, execução de comandos externos e extensões de origem desconhecida devem ser desabilitados ou restritos.
* Migrações de schema e dados são operações privilegiadas. Devem passar por revisão, possuir trilha de auditoria, ser executadas por identidade específica e evitar exposição acidental ao criar novas tabelas, colunas ou réplicas.
* Monitoramento deve detectar falhas repetidas de autenticação, elevação de privilégio, exportações volumosas, consultas anômalas, mudanças de configuração e crescimento inesperado de custo ou latência.
* Backups e procedimentos de restauração precisam ser testados. Também devem ser verificados o RPO, o RTO e a capacidade de restaurar um estado íntegro sem reintroduzir credenciais comprometidas ou dados que deveriam ter sido eliminados.
