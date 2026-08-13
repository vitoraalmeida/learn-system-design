# Cache

Técnica de otimização de desempenho que armazena dados em memória para acesso rápido, evitando a necessidade de recalcular ou buscar informações repetidamente. 

O banco de dados numa arquitetura distribuída é um dos maiores gargalos, se não o maior, e o cache é uma das formas de reduzir esse gargalo.

Se eu tenho um dado que é fruto de um processo muito custoso e que não muda com frequência, posso armazená-lo em cache para que, na próxima vez que eu precisar desse dado, ele seja recuperado rapidamente da memória, em vez de ser recalculado ou buscado por queries complexas novamente.

Também é uma forma de deixar os dados próximos do consumidor, reduzindo a latência e melhorando a experiência do usuário. Ao invés de uma consulta do usuário ter de passar por toda a cadeia de serviços, processamento, e dados, que podem estar inclusive distribuídos em diferentes regiões, podemos posicionar um cache numa posição geográfica próxima do usuário, de forma que a consulta seja respondida rapidamente.

```mermaid
graph TD
    A[Usuário] --> B[Cache]
    B --> C[Serviço]
    C --> D[Banco de Dados]
``` 

Redis, Memcached e outros exemplos de databases em memória não são caches, mas podem ser utilizados como tal. 

Só deve ser armazenado em cache os dados que podem ser recalculados ou buscados novamente a partir da fonte original.

## Consistência e Time-to-Live (TTL)

Em uma estratégia de cache, a consistência é fraca, eventual e é preciso garantir o alinhamento entre cache e fonte de dados. 

É preciso ter estratégias para fazer a invalidação de um dado, sendo comum utilizar o conceito de Time-to-Live (TTL), que define um tempo de vida para os dados armazenados em cache. Após esse tempo expirar, os dados são considerados inválidos e devem ser removidos ou atualizados a partir da fonte original.

E se mais de uma instância do cache estiver sendo utilizada, é preciso garantir que todas as instâncias estejam alinhadas, ou seja, que todas tenham os mesmos dados válidos.

Se um dado original que gerou o cache for removido ou atualizado, é preciso invalidar o cache para que ele não sirva dados desatualizados, ou comunicar os serviços que consomem o cache para que eles atualizem os dados.

Procedimentos de invalidação de cache bem implementados evitam também que a capacidade maxima do cache seja atingida, evitando a necessidade de políticas de evicção. 

## Políticas de Evicção

Evicção é o processo de remoção de dados do cache quando ele atinge sua capacidade máxima. Existem várias políticas de evicção que podem ser aplicadas, dependendo do caso de uso:

- **Least Recently Used (LRU)**: Remove o dado que foi menos recentemente utilizado. Deve ser usado em casos em que os dados mais recentemente acessados têm maior probabilidade de serem acessados novamente, como em caches de páginas web.
- **Least Frequently Used (LFU)**: Remove o dado que foi menos frequentemente utilizado. Deve ser usado em casos em que os dados mais frequentemente acessados têm maior probabilidade de serem acessados novamente, como em caches de resultados de consultas a banco de dados.
- **First In First Out (FIFO)**: Remove o dado que foi adicionado primeiro ao cache. Deve ser usado em casos em que os dados mais antigos têm menor probabilidade de serem acessados novamente, como em caches de logs.
- **Random Replacement (RR)**: Remove um dado aleatório do cache. Deve ser usado em casos em que não há um padrão de acesso aos dados.

Processos de evicção são custosos e devem ser evitados sempre que possível, pois ofendem muito a performance do cache.

## Métricas de Cache

Algumas métricas são úteis para avaliarmos se nossa estratégia de cache está funcionando bem, como o cache hit, cache miss e hit rate.

Cache hit é quando um dado solicitado pelo usuário é encontrado no cache, enquanto cache miss é quando o dado não é encontrado no cache e precisa ser buscado na fonte original. Já o hit rate é a proporção de cache hits em relação ao total de solicitações.

Total de requisições = Cache Hits + Cache Misses
Hit Rate = Cache Hits / Total de requisições

Uma alta taxa de cache hit indica que a estratégia de cache está funcionando bem, enquanto uma alta taxa de cache miss indica um sistema ineficiente. 

## Implementações de Cache

### Cache em memória

Cache em memória é armazenado diretamente na memória RAM do servidor onde a aplicação está rodando. É extremamente rápido, mas limitado pela quantidade de memória disponível no servidor. 

Se a aplicação estiver rodando em múltiplas instâncias, cada instância terá seu próprio cache em memória, o que pode levar a inconsistências entre os caches, requerendo invalidação manual, podendo causar leaks de memória e problemas de performance.

Normalmente usa estruturas de dados comuns como hashmaps, listas e árvores para armazenar os dados em memória.

Melhor em casos de uso onde a aplicação é monolítica ou quando a consistência entre caches não é crítica.

### Cache distribuído

Permite distribuir o cache entre múltiplas instâncias de uma aplicação, garantindo que todas as instâncias tenham acesso aos mesmos dados em cache, com tolerância a falhas de instâncias individuais e escalabilidade horizontal.

A desvantagem em relação ao cache em memória é que ele é mais lento, pois envolve comunicação entre instâncias (via rede), mas é mais escalável e consistente.

Os provedores dão suporte a políticas de expiração e evicção nativas.

Podem servir dados estáticos, como imagens, vídeos e arquivos, ou dados dinâmicos, como resultados de consultas a banco de dados.

Exemplos: Redis, Memcached, Hazelcast, Apache Ignite.

## Posicionando o cache na arquitetura

### Cache-Aside

Cache-Aside é uma estratégia em que a aplicação é responsável por ler e gravar dados no cache, além de acessar a fonte de dados original. Usa lazily loading, ou seja, os dados são carregados no cache apenas quando são solicitados pela primeira vez. 

O fluxo típico é:

```mermaid
graph TD
    A[Aplicação] --> B[Cache]
    B --> C{Dado no cache?}
    C -- Sim --> D[Retorna dado do cache]
    C -- Não --> E[Busca dado na fonte original]
    E --> F[Grava dado no cache]
    F --> D
```

A criação do cache pela primeira vez tem um certo custo, mas depois disso, o cache é utilizado para acelerar as leituras subsequentes.

O desafio de consistência é maior, pois a aplicação precisa garantir que o cache esteja atualizado com a fonte de dados original, invalidando ou atualizando o cache quando os dados originais mudam.

### Write-Through

Write-Through é uma estratégia em que a aplicação grava os dados no cache e na fonte de dados original ao mesmo tempo. Isso garante que o cache esteja sempre consistente com a fonte de dados, mas pode introduzir uma latência adicional nas operações de gravação.

Ideal quando leituras precisam ser rápidas desde o início, como em sistemas de recomendação, onde a consistência é mais importante que a performance. Aplicações de recomendação precisam mais de consistência que de performance, pois a recomendação precisa ser precisa e atualizada, mesmo que isso signifique um pouco mais de latência.

O desafio de consistência é menor, pois o cache é atualizado junto com a fonte de dados original, mas a latência das operações de gravação pode ser maior.

É conveniente combinar com o cache-aside, pois o cache-aside é mais eficiente para leituras, enquanto o write-through é mais eficiente para gravações.

Fluxo combinado de cache-aside e write-through:

```mermaid
graph TD
    A[Aplicação] --> B[Cache]
    B --> C{Dado no cache?}
    C -- Sim --> D[Retorna dado do cache]
    C -- Não --> E[Busca dado na fonte original]
    E --> F[Grava dado no cache]
    F --> G[Grava dado na fonte original]
    G --> D
```

### Write-Behind

Write-Behind é uma estratégia em que a aplicação grava os dados no cache e, posteriormente, escreve os dados na fonte de dados original de forma assíncrona. Isso permite que as operações de gravação sejam rápidas, mas pode introduzir inconsistências temporárias entre o cache e a fonte de dados original.

O desafio de consistência é maior, pois o cache pode conter dados que ainda não foram gravados na fonte de dados original. É importante ter mecanismos para lidar com falhas na escrita assíncrona e garantir que os dados eventualmente sejam consistentes.

Um fluxo possível usando filas assíncronas para escrita na fonte de dados original é:

```mermaid
graph TD
    A[Aplicação] --> B[Cache]
    B --> C[Grava dado no cache]
    C --> D[Envia dado para fila de escrita assíncrona]
    D --> E[Fila de escrita assíncrona]
    E --> F[Processa fila e grava na fonte de dados original]
```

## CDNs

CDNs caches são redes de distribuição de conteúdo que armazenam cópias de dados em múltiplos servidores distribuídos geograficamente. Isso permite que os usuários acessem o conteúdo a partir do servidor mais próximo, reduzindo a latência e melhorando a experiência do usuário.

## Preocupações de segurança

### Acesso e proteção dos dados

* Redis, Memcached e outros serviços de cache não devem ficar diretamente expostos à internet. O acesso deve ser limitado por isolamento de rede, autenticação forte, TLS quando suportado e regras de firewall ou *security groups*.
* Aplicações, pessoas e rotinas administrativas devem usar identidades distintas e seguir o princípio do menor privilégio. Comandos administrativos, alteração de configuração, limpeza global e acesso a todas as chaves devem ficar restritos.
* Credenciais não devem ser armazenadas no código-fonte, em imagens de contêiner ou em arquivos versionados. Devem ser mantidas em um gerenciador de segredos, possuir rotação e, de preferência, ser temporárias.
* Dados sensíveis devem ser minimizados no cache. Quando seu armazenamento for necessário, devem ser aplicados os mesmos requisitos de classificação, criptografia, retenção e controle de acesso usados na fonte original.
* A expiração de uma chave não garante a remoção imediata de todas as cópias do dado. Réplicas, snapshots, persistência em disco, backups, caches locais e CDNs também precisam participar dos processos de retenção e exclusão.
* Dados serializados recuperados do cache não devem ser desserializados por mecanismos capazes de instanciar tipos ou executar código arbitrário. Formato, tipo e tamanho devem ser validados antes do processamento.

### Chaves, isolamento e cache poisoning

* Chaves que contêm tokens, e-mails ou outros dados sensíveis podem vazar por logs, métricas e ferramentas de observabilidade. É preferível utilizar identificadores opacos ou hashes apropriados e evitar informações sensíveis no nome da chave.
* Em sistemas multi-tenant, a chave deve incluir o tenant e todos os elementos que definem o contexto de autorização. Uma chave incompleta pode misturar dados de clientes, usuários, idiomas, regiões ou níveis de permissão diferentes.
* **Cache poisoning** ocorre quando uma entrada controlada ou influenciada por um atacante é armazenada e posteriormente entregue a outros usuários. Dados, cabeçalhos e parâmetros usados para formar a chave ou o valor devem ser validados, e somente respostas apropriadas devem ser armazenadas.
* A autorização deve ser aplicada antes de preencher o cache e também na entrega da resposta. Um resultado privado não se torna público por estar armazenado em cache, e identificadores difíceis de adivinhar não substituem a verificação de permissão.
* Entradas fornecidas pelo usuário não devem ser usadas diretamente como chaves, TTLs, nomes de comandos ou argumentos administrativos. Prefixos controlados pela aplicação, limites de tamanho e listas de valores permitidos reduzem colisões, injeção de comandos e consumo abusivo de memória.

### Consistência, TTL e sessões

* Dados de autenticação e autorização desatualizados podem manter ativa uma sessão revogada, uma permissão antiga ou um token bloqueado. Esses dados precisam de TTL curto, invalidação explícita e garantias de consistência compatíveis com o impacto da leitura desatualizada.
* Sessões armazenadas em cache precisam de expiração, renovação e revogação coerentes. IDs de sessão devem possuir alta entropia e ser substituídos após autenticação ou mudança de privilégio para prevenir fixação de sessão.
* A invalidação deve alcançar caches locais, distribuídos e geograficamente replicados. Uma atualização parcial pode manter dados confidenciais ou decisões de autorização disponíveis em uma instância antiga.
* TTL não deve ser tratado como único mecanismo de correção para dados críticos. Se uma alteração de senha, permissão ou privacidade precisar ter efeito imediato, a aplicação deve invalidar a entrada ou consultar uma fonte com garantia mais forte.
* Consistência eventual e operações do tipo “verificar e depois alterar” podem causar condições de corrida e **TOCTOU** (*time-of-check to time-of-use*). Contadores, idempotência, limites e transições de estado devem utilizar operações atômicas, transações ou *compare-and-set* quando disponíveis.

### Disponibilidade e abuso de recursos

* **Hot keys** podem concentrar requisições em um nó e ser exploradas para negação de serviço. Replicação, particionamento adequado, limites por cliente e monitoramento da distribuição de acessos ajudam a reduzir o risco.
* Um atacante pode gerar grande quantidade de chaves ou valores volumosos para esgotar memória, conexões ou largura de banda. Devem existir limites para tamanho, cardinalidade, TTL, taxa de operações e quantidade de conexões.
* Muitos *cache misses* simultâneos para a mesma chave podem causar **cache stampede** e sobrecarregar a fonte original. Locks com tempo limitado, *request coalescing*, renovação antecipada e TTL com variação aleatória ajudam a evitar esse efeito.
* Chaves inexistentes solicitadas repetidamente podem causar **cache penetration**, fazendo todas as requisições chegarem à fonte de dados. Validação de entrada, limitação de taxa e cache de resultados negativos com TTL curto podem mitigar esse abuso.
* Evicção, reinício, falha de rede ou perda de um cache em memória não pode remover controles essenciais de forma insegura. Se sessões, *rate limits*, idempotência ou bloqueios dependem do cache, deve ser definido explicitamente se o sistema falhará de forma aberta ou fechada.
* O cache não deve ser a única cópia de dados que não podem ser reconstruídos. Persistência, replicação e backups devem ser escolhidos conforme o impacto da perda, especialmente quando estratégias de escrita assíncrona transformam temporariamente o cache na fonte mais atual.

### Estratégias de escrita e locks distribuídos

* No **write-through**, uma falha parcial pode atualizar o cache e não a fonte original, ou o inverso. A ordem das operações, as retentativas, a idempotência e a forma de reconciliação precisam ser definidas para não preservar estados incorretos.
* No **write-behind**, perda do cache, atraso da fila ou falha permanente do consumidor pode eliminar alterações ainda não persistidas. A fila deve ser durável, ter retentativas limitadas, *dead-letter queue*, monitoramento e mecanismos de reconciliação.
* Mensagens duplicadas ou fora de ordem em escritas assíncronas podem restaurar dados antigos e reverter mudanças de segurança. Versionamento, operações idempotentes e validação da ordem dos eventos ajudam a preservar o estado correto.
* Locks distribuídos exigem cuidado com expiração, renovação, partições de rede e clientes pausados. Um *fencing token* pode impedir que um antigo detentor do lock continue alterando o recurso após outro cliente adquirir o bloqueio.

### CDNs e caches HTTP

* Respostas privadas ou personalizadas não devem ser armazenadas em caches compartilhados. Cabeçalhos como `Cache-Control: private`, `no-store` e `Vary` devem ser definidos de acordo com o conteúdo, sem confiar que a CDN inferirá sua sensibilidade.
* A chave de cache da CDN deve considerar todos os componentes que alteram a resposta, como host, caminho, parâmetros permitidos, idioma e cabeçalhos relevantes. Ignorar um deles pode servir conteúdo de um usuário, domínio ou contexto para outro.
* Parâmetros e cabeçalhos desnecessários devem ser normalizados ou removidos da chave. Além de reduzir fragmentação, isso limita ataques de **web cache poisoning** e **web cache deception**.
* A origem deve aceitar requisições apenas da CDN ou de redes autorizadas quando possível. Caso contrário, um atacante pode contornar proteções, limites de taxa ou filtros aplicados somente na borda.
* A limpeza ou invalidação da CDN é uma operação privilegiada e deve possuir autenticação forte, menor privilégio e auditoria. Após incidentes ou publicação acidental de dados, a remoção deve ser verificada em todos os pontos de presença.

### Operação segura

* O software de cache, clientes e bibliotecas devem ser atualizados e configurados de forma segura. Comandos perigosos, interfaces administrativas, persistência e extensões não utilizadas devem ser desabilitados ou restritos.
* Logs e métricas devem registrar autenticações, falhas, evicções, mudanças de configuração, limpezas e padrões anômalos sem expor valores, tokens ou chaves sensíveis.
* Alertas devem considerar aumento de *miss rate*, cardinalidade, consumo de memória, conexões, latência, evicções e tráfego por chave ou cliente. Mudanças abruptas podem indicar abuso, falha de invalidação ou tentativa de indisponibilizar a fonte original.
* Procedimentos de falha, restauração e limpeza do cache devem ser testados. A recuperação não pode reintroduzir sessões revogadas, permissões antigas ou dados que deveriam ter sido eliminados.
