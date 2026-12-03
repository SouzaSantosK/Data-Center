![[Serviços.base]]


# Tipos
Na AWS eles podem ser de 3 tipos:
![[Pasted image 20261126123649.png]]

## 1. Blocks - Blocos
Divide os dados em blocos de tamanho fixo e é ideal para **Sistemas Operacionais** e **Bancos de Dados** que exigem acesso de baixa latência e atualizações frequentes, pois permite a manipulação direta de blocos individuais.

### Armazenamento de instâncias EC2
Fornece **armazenamento temporário** em nível de bloco para uma instância.
Esse armazenamento está localizado em **discos que estão conectados fisicamente ao computador host.**
Isso vincula o ciclo de vida dos dados ao ciclo de vida da instância do EC2.

**Se você excluir a instância**, **o armazenamento de instâncias também será excluído.**
Devido a isso, o armazenamento de instâncias é considerado armazenamento temporário.

Ele é útil para:
- hospedar aplicações que replicam dados para outros instâncias EC2, como **clusters do Hadoop.**
- workloads que **exigem resiliência de dados e alto desempenho.**
- Armazenamento temporário de informações que são alteradas com frequência, como **buffers**, **caches**, **dados transitórios**, etc.

### EBS - Elastic Block Store
É um armazenamento em nível de bloco que você pode anexar a uma instância do Amazon EC2.
Esse tipo de armazenamento acoplável é chamado de volume do EBS.

Eles agem semelhante a um HDD externo em diversas maneiras:
- **Separável:** É possível separar um volume do EBS de uma instância do EC2 e anexá-lo a outra instância do EC2 na mesma Zona de Disponibilidade para acessar os dados contidos.

- **Distinto:** Os volumes EBS são separados da instância. Isso significa que, se ocorrer um acidente e o computador desligar, seus dados estarão na unidade externa.

- **Limitado por tamanho:** você está limitado ao tamanho da unidade externa, porque ela tem um limite fixo de quão dimensionável pode ser.
	- Ex: se você tem uma unidade externa de 2 TB, isso significa que só podemos armazenar 2 TB nele.
	
- **Conexão 1 para 1:** a maioria dos volumes do EBS só pode ser conectada a um computador por vez.
	- A maioria dos volumes do EBS tem um relacionamento individual com as instâncias do EC2, portanto, eles não podem ser compartilhados ou anexados a várias instâncias ao mesmo tempo.

#### Volumes do EBS
##### SSD
Usadas para workloads transacionais com operações frequentes de leitura/gravação com pequeno tamanho de E/S.
![[Pasted image 20261126143908.png|433]]
##### HDD
Usadas para grandes workloads de streaming que precisam de alto desempenho de throughput.
![[Pasted image 20261126143921.png|439]]

#### Snapshots
São backups incrementais que salvam somente os blocos no volume que foram alterados após o snapshot mais recente.
Exemplo: se você tiver 10 GB de dados em um volume e somente 2 GB de dados tiverem sido modificados desde o último snapshot, somente esses 2 GB que foram alterados serão gravados no Amazon S3.


## 2. Files
Exemplificado pelo EFS, organiza os dados em uma estrutura hierárquica de pastas familiar à maioria dos usuários, fornecendo acesso compartilhado a arquivos em várias instâncias ou aplicações, tornando-o particularmente adequado para **sistemas de gerenciamento de conteúdo**, **serviços na web** e **ambientes de desenvolvimento nos quais o acesso tradicional ao sistema de arquivos é necessário.**


#### EFS - Elastic File System
Um sistema de arquivos **elástico** e **totalmente gerenciado** que se **dimensiona automaticamente** à medida que os arquivos são adicionados e removidos.

É dimensionável para uso com outros serviços AWS e recursos on-premises.

**Utiliza o protocolo Linux NFS - Network File System.**

##### Vantagens

- **Replica automaticamente os dados em várias AZs em uma região** para alta disponibilidade.
- **Pode ser acessado por várias instâncias EC2 simultaneamente.**
    - Perfeito para aplicações distribuidas.
- **Escala automaticamente** para petabytes à medida que são adicionados ou removidas arquivos sem interromper as aplicações.
    - Diferente do EBS que precisa ser ajustado manualmente. Muito mais econômico.

##### Classes de Armazenamento

###### EFS Standard e EFS Standard-Infrequent Access

As classes de armazenamento EFS Standard e EFS Standard-Infrequent Access (Standard-IA) oferecem resiliência Multi-AZ e os mais altos níveis de durabilidade e disponibilidade. Eles têm um custo mais alto associado a eles devido à maior disponibilidade e durabilidade.

###### EFS One Zone e EFS One Zone-IA

O EFS One Zone e o EFS One Zone-Infrequent Access (EFS One Zone-IA) oferecem economia adicional ao salvar seus dados em uma única Zona de Disponibilidade. Usando apenas uma Zona de Disponibilidade, você pode reduzir seus custos de armazenamento em comparação com as classes de armazenamento EFS padrão.

###### EFS Archive

A classe de armazenamento EFS Archive é econômica para dados que são acessados apenas algumas vezes por ano ou menos e que não precisam das latências inferiores a um milissegundo do EFS Standard. O EFS Archive oferece um preço de armazenamento até 50% menor em comparação com o EFS Infrequent Access, proporcionando uma experiência mais econômica para dados frios e raramente acessados.

Você pode otimizar ainda mais os custos de armazenamento do Amazon EFS movendo automaticamente os dados entre as classes de armazenamento com base nos padrões de uso. Você pode criar políticas de ciclo de vida que determinam quando e como os arquivos fazem a transição entre diferentes níveis de armazenamento. Essas políticas automatizadas ajudam a garantir que seus dados residam na classe de armazenamento mais econômica, sem intervenção manual.

###### Ciclo de vida de dados do EFS

- Transição para IA
    - Essa política instrui o gerenciamento do ciclo de vida quando mover arquivos para o armazenamento de acesso ocasional, que é econômico para dados acessados apenas algumas vezes a cada trimestre. Por padrão, os arquivos que não são acessados no armazenamento padrão por 30 dias são transferidos para o IA.

- Transição para Archive
    - Essa política orienta o gerenciamento do ciclo de vida quando mover arquivos para a classe de armazenamento Archive, que é econômica para dados que são acessados apenas algumas vezes por ano ou menos. Por padrão, os arquivos que não são acessados no armazenamento padrão por 90 dias são transferidos para o Arquivamento.

- Transição para o padrão
    - Essa política instrui o gerenciamento do ciclo de vida a fazer a transição dos arquivos do IA ou do Archive para o armazenamento Standard quando os arquivos são acessados no armazenamento IA ou no Archive. Por padrão, os arquivos não são movidos de volta para o armazenamento padrão e permanecem na classe de armazenamento IA ou Archive quando são acessados.

#### FSx - File System x


## 3. Object
Como o S3, trata os dados como objetos discretos com metadados e identificadores exclusivos, tornando-os perfeitos para **dados não estruturados** de grande escala, como **arquivos de mídia**, **backups** e **conteúdo estático da web**, oferecendo excelente escalabilidade e durabilidade.

### S3 - Simples Storage Service

