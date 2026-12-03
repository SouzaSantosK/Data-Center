---
tags:
  - Computação
capa: AWS/Serviços/Imagens/
---
Com a computação sem servidor, você pode dedicar tempo ao que diferencia sua aplicação, em vez de gastar tempo para garantir disponibilidade, scaling e gerenciamento de servidores. Cada definição de tecnologia sem servidor menciona os quatro aspectos a seguir:

- Não é necessário provisionar ou gerenciar servidores.
- Ela escala conforme o uso.
- Você nunca paga por recursos ociosos.
- Disponibilidade e tolerância a falhas estão integradas.

# Fargate
É um mecanismo serverless que escala e gerencia a infraestrutura para que os desenvolvedores possam trabalhar no desenvolvimento de aplicações.

Para isso, ele aloca a quantidade certa de computação. Isso elimina a necessidade de escolher e gerenciar instâncias do EC2, capacidade de cluster e scaling.

O Fargate oferece suporte à arquitetura do Amazon ECS e do Amazon EKS e fornece isolamento de workload e segurança aprimorada desde o design.

![[Pasted image 20261126121128.png]]

# Lambda
Com ele é possível executar código sem provisionar ou gerenciar servidores.
Você pode executar o código para qualquer tipo de aplicação ou serviço de back-end.
Isso inclui processamento de dados, processamento de stream em tempo real, machine learning, WebSockets, back-ends de IoT, back-ends móveis e aplicativos web, como a aplicação Employee Directory

O Lambda executa seu código em uma infraestrutura de computação de alta disponibilidade e não requer administração do usuário.

Você faz upload do seu código-fonte em uma das linguagens compatíveis com o Lambda, e o Lambda se encarrega de todos os itens necessários para executar e escalar o código com alta disponibilidade.
- Não é necessário gerenciar servidores.
- Você obtém scaling contínuo com medição de subsegundos e desempenho consistente.
