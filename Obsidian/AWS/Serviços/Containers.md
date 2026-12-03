---
tags:
  - Computação
---
Um contêiner é uma unidade padronizada que empacota seu código e suas dependências.
Ele executa de maneira confiável em qualquer plataforma, porque ele cria seu próprio ambiente independente.

Com eles, os workloads podem ser transportados de um lugar para outro, como ambientes de desenvolvimento para produção ou de on-premises para nuvem.

Um exemplo de plataforma de conteinerização é o Docker.
É um runtime popular que simplifica o gerenciamento de toda a pilha do SO necessária para o isolamento de contêineres, incluindo redes e armazenamento.

## VMs x Containers
Os contêiners compartilham o mesmo sistema operacional e kernel do host em que estão.

Cada VM tem um SO próprio, o que resulta em desperdício de recursos.
![[Pasted image 20261126111258.png|752]]

Um contêiner é mais leve, são inicializados mais rápido (quase instantaneamente), oferecem mais velocidade.
Já as VMs fornecem toda a força de um sistema operacional e mais recursos, como instalação de pacotes, kernel dedicado e muito mais.

# ECS - Elastic Container Service
É um serviço de orquestração de contêineres completo que ajuda você a criar contêineres.

Quando as instâncias de contêiner do Amazon ECS estão em funcionamento, você pode realizar ações que incluem, mas não estão limitadas ao seguinte:
- Iniciar e interromper contêineres.
- Obter o estado do cluster.
- Aumentar e reduzir a escala horizontalmente.
- Programar o posicionamento de contêineres no cluster.
- Atribuir permissões.
- Cumprir os requisitos de disponibilidade.

Os contêineres são configurados em uma definição de tarefa que você usa para executar uma tarefa individual ou uma tarefa dentro de um serviço.

Você tem a opção de executar suas tarefas e serviços em uma infraestrutura sem servidor gerenciada por outro serviço da AWS chamado AWS Fargate.

Como alternativa, para obter mais controle sobre a infraestrutura, você pode executar as tarefas e os serviços em um cluster de instâncias do EC2 que você gerencia.

![[Pasted image 20261126111616.png]]

Se você optar por ter mais controle executando e gerenciando os contêineres em um cluster de instâncias do Amazon EC2, também precisará instalar o agente de contêiner do Amazon ECS nas instâncias do EC2.

Observe que uma instância do EC2 com o agente de contêiner instalado geralmente é chamada de instância de contêiner.

Este agente de contêiner é de código aberto e responsável por se comunicar com o serviço do Amazon ECS sobre detalhes de gerenciamento do cluster.

Você pode executar o agente em AMIs Linux e Windows. Uma AMI otimizada para ECS também está disponível com o agente pré-instalado.

![[Pasted image 20261126112516.png]]

# EKS - Elastic Kubernetes Service
Kubernetes é uma plataforma portátil, extensível e de código aberto para gerenciar workloads e serviços em contêineres.

Ao reunir o desenvolvimento de software e as operações por design, o Kubernetes criou um ecossistema em rápido crescimento, muito popular e bem-estabelecido no mercado.

O Amazon EKS é um serviço gerenciado que você pode usar para executar o Kubernetes na AWS sem precisar instalar, operar e manter seu próprio plano ou nós de controle do Kubernetes.
O Amazon EKS é semelhante ao Amazon ECS, mas com as seguintes diferenças:

- No Amazon ECS, a máquina que executa os contêineres é uma instância do EC2 que tem um agente ECS instalado e configurado para executar e gerenciar os contêineres.
	- Essa instância é chamada de instância de contêiner.
	- No Amazon EKS, a máquina que executa os contêineres é chamada de nó de processamento ou nó do Kubernetes. 
    
- Um contêiner do ECS é chamado de tarefa. Um contêiner do EKS é chamado de pod.
    
- O Amazon ECS é executado com tecnologia nativa da AWS.
- O Amazon EKS é executado no Kubernetes.