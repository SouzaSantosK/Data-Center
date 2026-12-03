---
tags:
  - Computação
capa: AWS/Serviços/Imagens/ec2.png
resumo: É um serviço não gerenciado que permite alugar servidores virtuais na nuvem.
---
É um serviço da web que fornece capacidade computacional segura e redimensionável na nuvem, podendo provisionar servidores virtuais chamados instâncias do EC2.

Nos bastidores, a AWS opera e gerencia as máquinas host e a camada do hipervisor.
A AWS também instala o sistema operacional da máquina virtual, chamado de sistema operacional convidado.

Ele tem suporte para workloads como web hosting, aplicativos, banco de dados, e qualquer coisa na qual um servidor seja compatível.

## Características Importantes

### Tags
São rotulos simples que consistem em uma chave e um valor opcional definidos por você.
São usadas para filtrar os recursos, rastrear custos, gerenciar controle de acesso, automatizar tarefas e manter a organização.
Ex: Time-responsavel: "Desenvolvimento"

### AMI - Amazon Machine Image
Fornece as informações necessárias para iniciar uma instância, que é um servidor virtual na nuvem.
Você pode executar várias instâncias em uma única AMI quando precisa de várias instâncias com a mesma configuração.
Você pode usar AMIs diferentes para executar instâncias quando precisa de instâncias com configurações diferentes.

Uma AMI inclui:
- Um modelo para o volume-raiz de uma instância (ex: SO, servidor de aplicações e aplicações)
- Permissões de execução que controlam quais contas da AWS podem usar a AMI para executar instâncias.
- Um mapeamento de dispositivos de blocos que especifica quais volumes devem ser anexados à instância quando ela for executada.

#### Como obter uma AMI
1. Pré-criadas e oferecidas pela AWS
2. AWS Marketplace
3. Crie suas próprias manualmente usando o EC2 Image Builder

### Nomenclatura dos tipos de instâncias
Há mais de 400 tipos de instâncias do EC2 disponíveis para executar as aplicações migradas para a nuvem.
Cada tipo de instância vem em tamanhos diferentes, com diferentes alocações de CPUs virtuais (vCPUs) e memória.

O tipo completo de uma instância consiste, em ordem:
1. nome de família
2. número de geração
3. quaisquer propriedades adicionais
4. tamanho.

![[Pasted image 20261126090644.png]]

1. c -> família otimizada para computação
2. a geração aumenta à medida que a AWS atualiza o hardware nos data centers
3. g significa Graviton2, um processador baseado em ARM desenvolvido pela AWS.
4. Indica o tamanhão da instância, incluindo CPU, memória, armazenamento e desempenho de rede.

#### Famílias de instâncias EC2
![[Pasted image 20261126094751.png]]

São divididas em:
##### General Purpose
- Equilíbrio entre computação, memória e redes
- Workloads diversos
- Aplicativos web

##### Compute Optimized
- aplicações associadas à computação
- processadores de alto desempenho
- transcodificação de mídia
- modelagem científica
- Machine learning

##### Memory Optimized
- Entrega rápida de grandes conjuntos de dados na memória
- Servidores de banco de dados
- caches da web
- Análise de dados

##### Accelerated Compute
- Alto processamento gráfico
- Vinculada à GPU
- Machine learning
- Computação de alto desempenho (HPC)
- Veículos autônomos


##### Storage Optimized
- Alta leitura/gravação sequencial
- Conjuntos de dados grandes
- Bancos de dados NoSQL
- Amazon OpenSearch Service

##### HPC - High Performance Computing
- Com propósito específico
- Workloads de computação de alto desempenho (HPC) com uso intensivo de computação
- Workloads em grande escala

### AWS Compute Optimizer
Usa machine learning para analisar a configuração atual e dos dados de uso do Amazon CloudWatch.
Você recebe recomendações de computação com base em sua configuração e uso.

As recomendações podem ser integradas em diferentes serviços.
Por exemplo, elas podem ser exportadas para o Amazon Simple Storage Service (Amazon S3), no qual são integradas ao AWS Cost Explorer e ao Systems Manager.

![[Pasted image 20261126095725.png|571]]

### Pares de chaves
É um conjunto de credenciais de segurança usados para comprovar sua identidade ao se conectar a uma instância.

Consiste em uma chave privada e uma pública.
O Amazon EC2 armazena a chave pública e você a privada.
Com ela, você acessa a instância de maneira segura, sem precisar de uma senha.
**Qualquer um com a chave privada pode se conectar às instâncias.**


### Tenancy - Locação
Se refere à forma como as instâncias do EC2 são distribuídas no hardware físico subjacente, com três opções principais:
![[Pasted image 20261126101308.png]]

#### Shared
Por padrão, as instâncias do EC2 têm locação compartilhada, ou seja, várias contas da AWS podem compartilhar o mesmo hardware físico.
![[Pasted image 20261126100151.png|291]]![[Pasted image 20261126100654.png|238]]

#### Dedicated Instance
São instâncias EC2 fisicamente isoladas no nível do hardware de host de instâncias que não são dedicadas e de instâncias que pertencem a outras contas da AWS.
![[Pasted image 20261126100309.png|288]]![[Pasted image 20261126100705.png|256]]

Aqui, a AWS garante que o hardware físico seja dedicado à sua conta AWS.
- Nenhum outro cliente AWS poderá executar instâncias naquele mesmo hardware físico.
- Você não escolhe em qual Host físico sua instância será executada.
- Você não tem acesso às informações físicas do servidor, como quantidade de sockets e núcleos.

#### Dedicated Host
Ao executar instâncias em um host dedicado, as instâncias são executadas em um servidor físico com capacidade de instância do EC2 totalmente dedicada ao seu uso. Você recebe um servidor isolado com configurações que pode controlar. 

Com hosts dedicados, você tem a opção de permitir que a AWS selecione automaticamente um servidor para colocar sua instância. Também é possível selecionar manualmente um servidor dedicado para colocar sua instância.

**O hardware é dedicado à sua conta, mas a AWS continua controlando a distribuição das instâncias.**

![[Pasted image 20261126101151.png|305]]![[Pasted image 20261126100716.png]]

OBS: A principal diferença entre Dedicated Instance e Dedicated Host é que **você ganha visibilidade e controle sobre o Host físico.**

### Placement Groups - Grupos de Posicionamento
O serviço do Amazon EC2 tenta distribuir todas as instâncias em hardware de base para minimizar falhas correlacionadas.

Você pode usar grupos de posicionamento para **influenciar o quão perto ou longe** um conjunto de instâncias interdependentes deverão estar umas das outras.

![[Pasted image 20261126104706.png]]

#### Cluster
Recomendados para aplicações que exigem:
- baixa latência de rede
- alto throughput de rede

Útil quando a maioria do tráfego de rede estiver entre as instâncias no seu grupo.
Os workloads de HPC podem exigir esse nível de conectividade na VPC.

#### Spread - Distribuído
Recomendados para aplicações com poucas instâncias críticas que devem ser mantidas separadas umas das outras.

Os serviços que exigem o máximo de tempo de atividade, como um sistema de prontuário médico de saúde, são mais tolerantes a falhas em uma distribuição.

#### Partition - Partição
Podem ser usados para implantar grandes workloads distribuídos e replicados.
Evite falhas de hardware ao mesmo tempo para vários componentes usando partições.

### User Data
Ao criar as instâncias do EC2, você tem a opção de passar dados do usuário para a instância. Os dados do usuário podem automatizar a conclusão da execução da instância.

![[Pasted image 20261126105656.png]]

Exemplo: eles podem aplicar patch e atualizar a AMI da instância, buscar e instalar chaves de licença de software ou instalar software adicional.
Os dados do usuário são implementados como um script shell ou diretiva **cloud-init** que é executada com privilégios-raiz ou de administrador após o início das instâncias, mas antes de se tornarem acessíveis na rede.

O campo de dados do usuário é executado pelo **cloud-init** no Linux e pelo serviço **EC2Launch** no Windows.
