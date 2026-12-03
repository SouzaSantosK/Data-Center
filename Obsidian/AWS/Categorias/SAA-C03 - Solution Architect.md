# Dicas

## IAM

### Identity Center
Ele costuma ser a resposta para questões que envolvem:
- Cenários como um login para múltiplas contas no AWS Organization
- AWS Organization precisa ser configurado para que ele funcione
- Ele precisa ser habilitado
- Terminologias como SSO e enterprise-scale identity federation
- Cenários que envolvam largas organizações, onboarding de usuários dinamicamente, ou acessos orientados à identidade, **ABAC usando IAM IC e session tags** serão a abordagem mais **recomendada**.

### Policy
![[Pasted image 20261201173836.png|490]]
- Grupos não são suportados como Principal em nenhuma policy AWS


## STS
IAM roles e Trust policy devem estar sempre na conta de destino.
![[Pasted image 20261201124826.png|497]]

### MFA
- **Virtual MFA** é **gratuito e fácil de configurar**
- A **boa prática** é sempre **habilitar MFA para root user
- MFA pode ser forçado em **acessos de API** via **condições de políticas do IAM**
```
"Condition": {
	"Bool": {
		"aws:MultiFactorAuthPresent": "true"
	}
}
```




---

# WAF - Well-Architected Framework
É um serviço que documenta um conjunto de perguntas fundamentais quer permitem entender como uma arquitetura específica se alinha às práticas recomendadas da nuvem.

Útil para:
- **Criar e implantar com mais rapidez:** ao reduzir a resposta de emergência e o gerenciamento de capacidade e usar automação, você pode fazer experimentos e agregar valor com maior frequência.

- **Diminuir ou mitigar riscos:** entenda onde estão os riscos em sua arquitetura e lide com eles antes que afetem seu negócio e distraiam sua equipe.

- **Tomar decisões conscientes:** garanta a tomada de decisões de arquiteturas ativas que destaquem o impacto nos resultados comerciais.

- **Conhecer as práticas recomendadas da AWS:** garanta que suas equipes conheçam as práticas recomendadas que compilamos com base na análise de centenas de arquiteturas na AWS.


O WAF é composto por 4 componentes usados para criar o framework:

### 1. 6 Pilares do WAF
*"**O**ffers **S**ome **R**eally **P**owerful **C**loud **S**olutions"*
*"SPROCS"*
São baseados em princípios de design e práticas recomendadas para ajudar na criar sistemas em nuvem que atendam às expectativas e requisitos do negócio.
![[Pasted image 20261124085944.png|669]]

#### 1. Excelência Operacional

A capacidade de executar e monitorar sistemas para agregar valor comercial e melhorar continuamente os processos e procedimentos de suporte.

- **Infraestrutura como código**: considere usar o AWS CloudFormation para automatizar implantações

- **Monitoramento e observabilidade**: implemente o AWS CloudWatch, o X-Ray e o CloudTrail

- **Integração contínua/entrega contínua**: utilize o AWS CodePipeline, o CodeBuild e o CodeDeploy

- **Runbooks e manuais**: documente os procedimentos das operações de rotina e da resposta a incidentes

#### 2. Otimização de custos

Controlar e reduzir custos por meio de provisionamento inteligente e gerenciamento de recursos.

- **Dimensionamento adequado de recursos**: use recursos do tamanho certo para o workload

- **Instâncias reservadas/Savings Plans**: comprometa-se com o uso para obter descontos significativos

- **Instâncias spot**: use para workloads não essenciais e que possam ser interrompidos

- **Monitoramento de custos**: implemente o AWS Cost Explorer e o Budgets

- **Políticas de ciclo de vida de armazenamento**: automatize a migração de dados para níveis de menor custo

#### 3. Segurança

É a capacidade de proteger informações, sistemas e ativos ao mesmo tempo que agrega valor comercial por meio de avaliações de risco e estratégias de mitigação.

- **Defesa em profundidade**: implemente vários controles de segurança em diferentes camadas.

- **Gerenciamento de identidade e acesso**: use o AWS IAM com o princípio de menor privilégio.

- **Proteção de dados**: criptografe dados em repouso e em trânsito usando o KMS e o CloudHSM.

- **Segurança de rede**: implemente grupos de segurança, NACLs, WAF e Shield.

- **Conformidade e auditoria**: utilize o AWS Config e o Security Hub.

#### 4. Eficiência de desempenho

Uso dos recursos certos para cada trabalho e o ajuste conforme as necessidades evoluírem.

- **Recursos de dimensionamento correto**: selecione os tipos de instância apropriados para o workload

- **Utilização de serviços gerenciados**: use os serviços da AWS em vez de gerenciar a infraestrutura

- **Armazenamento em cache**: implemente o ElastiCache ou o CloudFront para melhorar o desempenho

- **Otimização do armazenamento de dados**: escolha o serviço de armazenamento certo (S3, EBS, EFS)

- **Arquitetura sem servidor**: considere o AWS Lambda para workloads orientados por eventos

#### 5. Confiabilidade

É a capacidade de um workload de executar sua função pretendida de forma correta e consistente quando é esperado. Sistemas confiáveis devem:
- Recuperar-se de falhas de infraestrutura ou serviços.
- Adquirir dinamicamente recursos de computação para atender à demanda.
- Atenuar interrupções, como configurações inválidas e problemas de rede temporários.


- **Isolamento de falhas**: use várias Zonas de Disponibilidade e Regiões

- **Scaling**: implemente o auto scaling para workloads dinâmicos

- **Planejamento de recuperação**: projete para recuperação automática com perda mínima de dados

- **Testes dos procedimentos de recuperação**: realize testes regularmente de recuperação de desastres

- **Acoplamento fraco**: projete serviços para reduzir as interdependências

#### 6. Sustentabilidade

Promove o design da solução com eficiência energética e o uso de recursos ambientais consciente.

- **Utilização de recursos**: maximize a eficiência para minimizar o impacto ambiental

- **Seleção de região**: escolha regiões com fontes de energia mais sustentáveis quando possível

- **Serviços gerenciados**: maximize as economias de escala da AWS para melhorar a sustentabilidade

- **Otimização do workload**: melhore a eficiência do código para reduzir as necessidades de computação

### 2. Princípios de design
Os princípios de design são conceitos e formas de pensar que você deve considerar ao projetar um workload.

Por exemplo, em segurança, um dos pontos a considerar é a criptografia. O que precisa ser criptografado e quando isso deve ocorrer?

### 3. Lentes
As lentes fornecem uma maneira de medir de modo consistente as suas arquiteturas em relação às práticas recomendadas e identificar áreas para melhorias.

A lente do AWS Well-Architected Framework é aplicada automaticamente quando um workload é definido.

### 4. Perguntas
O Well-Architected Framework oferece um conjunto de perguntas que se baseiam nos princípios de design dos seis pilares.

As perguntas abrem uma conversa que fornece informações e ajuda para resolver problemas.

---

## WAT - Well-Architected Tool
![[Pasted image 20261124091558.png|204]]

![[Pasted image 20261124092846.png]]
Serviço que ajuda a **avaliar e melhorar as workloads na nuvem** de **acordo** com **os seis pilares** principais.

Oferece análises de workload, rastreamento de marcos e lentes personalizadas para avaliações e planos de melhoria.

É **integrada ao IAM e APIs**, permitindo suporte à **colaboração em equipe** e acompanhamento contínuo do progresso.

Útil para arquitetos, engenheiros e equipes de conformidade.

Promove **análises de arquitetura consistentes**, **acionáveis e bem documentadas.**

### Recursos
O WAT fornece vários recursos para ajudar a aplicar as práticas recomendadas de arquitetura, identificar riscos e melhorar os workloads.

#### Workload
Identifica um **conjunto de componentes que proporcionam valor comercial.**
Exemplos: sites de marketing, sites de comércio eletrônico, back-ends para um aplicativo móvel e plataformas analíticas.

Os workloads variam em nível de complexidade arquitetônica.
Eles podem ser simples (como um site estático) ou complexos (como arquiteturas de microsserviços com vários armazenamentos de dados e muitos componentes).

Em um workload, são identificados elementos como proprietário da análise, ambiente, Regiões e IDs de conta.
![[Pasted image 20261124093622.png]]

#### Milestones - Marcos
Indicam mudanças importantes na arquitetura à medida que ela evolui ao longo do ciclo de vida do produto (design, teste, entrada em operação e produção).
![[Pasted image 20261124093652.png]]

#### (Lens?) Lentes
Fornecem uma maneira de medir de modo consistente as suas arquiteturas em relação às práticas recomendadas e identificar áreas para melhoria.

Além das lentes fornecidas pela AWS, que usam os pilares do Well-Architected Framework, você também pode criar e usar suas próprias lentes personalizadas ou usar uma que outras pessoas compartilharam com você.

Se uma pergunta não se aplicar a um workload específico, opte por desativá-la.
![[Pasted image 20261124093918.png|747]]

#### HRIs - High Risk Issues - Problemas de Alto Risco
São escolhas arquitetônicas e operacionais que a AWS descobriu que podem resultar em um impacto negativo significativo para uma empresa. Esses HRIs podem afetar indivíduos, ativos e operações organizacionais.
![[Pasted image 20261124094101.png]]

#### MRIs - Medium Risk Issues - Problemas de Médio Risco
São escolhas arquitetônicas e operacionais que a AWS descobriu que podem impactar negativamente a empresa, mas em menor grau do que os HRIs.
![[Pasted image 20261124094136.png]]

#### Configuração do plano de melhoria
A maioria dos workloads é exclusiva.
O AWS Well-Architected Tool oferece a oportunidade de **colocar os seis pilares em ordem de prioridade**, do mais para o menos importante, em relação a um determinado workload.
![[Pasted image 20261124094502.png|402]]

---

## Práticas recomendadas
### Planejamento

#### Requisitos Funcionais
Definem o que um produto/sistema deve fazer e quais são seus recursos e funções.

- Os **requisitos funcionais** são a principal forma pela qual um cliente comunica seus requisitos à equipe do projeto.

- Os **requisitos funcionais** ajudam a manter a equipe do projeto na direção certa.

#### Requisitos Não Funcionais
Descrevem as propriedades gerais de um sistema.

Normalmente, um cliente tem **_necessidades_** e **_desejos:_**

- Depois de ver a estimativa de custo, eles podem pedir para reduzir o escopo (geralmente, remover alguns dos **_requisitos não funcionais_** reduz o escopo).
    
    - Muitos **_requisitos não funcionais_** podem aumentar rapidamente o custo.
        
    - **_Requisitos não funcionais_** insuficientes podem levar a uma experiência ruim para o usuário.

|                 | Funcional                                        | Não funcional                                             |
| --------------- | ------------------------------------------------ | --------------------------------------------------------- |
| Objetivo        | Descrever o que o produto faz                    | Descrever como o produto funciona                         |
| Resultado final | Definir as características do produto            | Definir as propriedades do produto                        |
| Foco            | Concentrar-se nos requisitos do usuário          | Concentrar-se nas expectativas do usuário                 |
| Documentação    | Capturada no caso de uso                         | Capturada como atributo de qualidade                      |
| Essencialidade  | Obrigatória                                      | Não obrigatória, mas desejável                            |
| Tipo de origem  | Definido pelo usuário                            | Definido pelo desenvolvedor ou especialista em tecnologia |
| Testes          | Teste de componentes, API e interface do usuário | Testes de desempenho, usabilidade e segurança             |

---

# Infraestrutura global AWS

#### Regions
Consiste em várias Zonas de Disponibilidade isoladas e separadas fisicamente em uma área geográfica. Isso atinge a maior tolerância a falhas e estabilidade possíveis.
![[Pasted image 20261124111139.png]]



##### AZs - Availability Zones
Uma Zona de Disponibilidade é um ou mais data centers discretos com energia, redes e conectividade redundantes em uma Região AWS.
As Zonas de Disponibilidade são várias áreas isoladas dentro de uma determinada localização geográfica.
Ao executar uma instância, você pode selecionar uma Zona de Disponibilidade ou deixar a AWS escolher uma para você.
Se você distribuir as instâncias em várias Zonas de Disponibilidade e uma instância falhar, poderá projetar a aplicação para que uma instância em outra Zona de Disponibilidade possa processar solicitações.
![[Pasted image 20261124111151.png]]

###### Data Centers
A AWS fornece data centers em grande escala global.
Ela implementa controles, cria sistemas automatizados e realiza auditorias de terceiros para confirmar a segurança e a conformidade.

#### Local Zones
Sâo usadas para aplicações muito exigentes que exigem latência de milissegundos de um dígito para usuários finais.
Exemplos: Criação de conteúdo de mídia e entretenimento, jogos on-line e hospedagem e treinamento de machine learning.

**É como uma extensão de uma AZ só que com escopo de serviços limitado.**
Exemplo: Você pode rodar instâncias EC2 aqui com latência muito mais baixa que em uma AZ.
![[Pasted image 20261124111844.png]]

#### Edge Locations
É o ponto mais próximo de um solicitante de um serviço da AWS.
Os locais da borda estão localizados nas principais cidades do mundo.
Eles recebem solicitações e cópias de cache do conteúdo para uma entrega mais rápida.

![[Pasted image 20261124111227.png|509]]


![[Pasted image 20261124111233.png|504]]

# Networking Fundamentals
## CIDR - Classless Inter Domain Routing
**Os intervalos compatíveis com a AWS estão entre /28 e /16**
![[Pasted image 20261124125728.png]]

É um método de atribuição de endereços IP que melhora a eficiência da distribuição de endereços. Você especifica o conjunto de endereços na forma de um bloco CIDR, por exemplo, 10.0.0.0/16. Este é o bloco CIDR principal da VPC.

- Você pode atribuir **tamanhos de bloco entre /28** (16 endereços IP) e **/16** (65.536 endereços IP). A Amazon VPC tem suporte para o endereço IPv4 e IPv6 e tem diferentes limites de tamanho do bloco CIDR para cada um deles.
    
- Por padrão, **todas as VPCs e as sub-redes devem ter blocos CIDR IPv4.** Você não pode alterar este comportamento. Opcionalmente, você pode associar um bloco CIDR IPv6 à VPC.
    
- As sub-redes IPv6 da AWS sempre têm um tamanho fixo de **/64**.


## VPC - Virtual Private Cloud
É a representação do seu ambiente de rede na nuvem.
Com ela você executa os recursos da AWS em uma rede virtual definida por você.
São **implantadas em uma das regiões AWS** e podem hospedar recursos de qualquer Zona de Disponibilidade em sua região.

A VPC possui é composta pelos seguintes recursos principais:
### Subnets
Use uma sub-rede pública para recursos que devem ser conectados à internet e uma sub-rede privada para recursos que não serão conectados à internet.
Uma **sub-rede reside em uma Zona de Disponibilidade.**

A AWS reserva os primeiros quatro endereços IP e o último endereço IP em cada bloco CIDR de sub-rede.

Considere sub-redes maiores, em vez de menores (/24 e maiores), pois é menos provável que você desperdice ou fique sem IPs se distribuir o workload em sub-redes maiores.

#### Subnet pública
Está **associada a uma tabela de rotas que tem uma rota para um internet gateway**.
Isso permite acessar recursos dentro dessa subnet através da Internet pública ao atribuir endereços IP públicos.

As sub-redes públicas usam o seguinte:

- Os **gateways da internet** permitem a comunicação entre os recursos na VPC e a internet.
- As **tabelas de rotas** são um conjunto de regras que a VPC usa para rotear o tráfego da rede. Em uma sub-rede pública, elas incluem uma rota para o gateway da internet.
- Os **endereços IP públicos** podem ser acessados pela internet. 
- Os **endereços IP privados** somente podem ser acessados pela rede.
![[Pasted image 20261124170931.png]]

#### Subnet privadas

As sub-redes privadas permitem acesso indireto à internet. O tráfego permanece dentro de sua rede privada. Um endereço IP privado atribuído a uma instância do EC2 nunca será alterado, a menos que você atribua manualmente um novo endereço IP na interface de rede da instância do EC2. 

Embora você possa colocar instâncias de camada da web em uma sub-rede pública, recomendamos que você coloque instâncias de camada da web em sub-redes privadas atrás de um balanceador de carga colocado em uma sub-rede pública. O Elastic Load Balancing (ELB) é discutido posteriormente neste curso.

![[Pasted image 20261124171535.png]]


Exemplo:
O bloco CIDR 172.31.0.0/16 da VPC permite um total de 65.536 endereços IP. A AWS reserva cinco endereços IP por sub-rede, portanto, os endereços reais utilizáveis são 65.531.

Eles são divididos entre suas quatro sub-redes da seguinte forma:

- Sub-rede pública 1: 172.31.0.0/20 permite 4.096 endereços entre 172.31.0.1 e 172.31.15.254
    
- Sub-rede pública 2: 172.31.16.0/20 permite 4.096 endereços entre 172.31.16.1 e 172.31.31.254
    
- Sub-rede privada 1: 172.31.32.0/20 permite 4.096 endereços entre 172.31.32.1 e 172.31.47.254
    
- Sub-rede privada 2: 172.31.48.0/20 permite 4.096 endereços entre 172.31.48.1 e 172.31.63.254

![[Pasted image 20261124170227.png]]


### Internet Gateway
É um componente VPC escalado horizontalmente, redundante e altamente disponível que permite a comunicação entre instância na VPC e na internet.

Oferece suporte para tráfego IPv4 e IPv6

Um gateway da internet tem duas finalidades: 

1. Ele fornece um alvo na tabela de rotas para tráfego roteável pela internet
2. Protege os endereços IP em sua rede realizando a conversão de endereços de rede (NAT).

Um gateway da internet realiza a conversão de endereços de rede (NAT) mapeando endereços IP públicos e privados. Neste exemplo, o gateway da internet converte o endereço IP de origem de uma solicitação do endereço IP privado usado na rede (172.31.2.15) para o endereço IP público (54.56.9.10). O destinatário direciona a resposta para o endereço IP público. O gateway da internet recebe a resposta e converte o endereço IP público para o endereço IP privado correspondente. A VPC roteia a resposta para o solicitante.

![[Pasted image 20261124171230.png]]

### Routing Tables
Uma tabela de rotas contém um conjunto de regras (rotas) que são usadas para determinar para onde o tráfego de rede é direcionado. Quando você cria uma VPC, a tabela de rotas principal é criada automaticamente. Inicialmente, a tabela de rotas principal (e todas as tabelas de rotas em uma VPC) contém apenas uma única rota: essa é uma rota local que permite a comunicação para todos os recursos na VPC. Você não pode modificar a rota local em uma tabela de rotas. Quando você executa uma instância na VPC, a rota local incorpora automaticamente essa instância. Você pode criar outras tabelas de rotas para a VPC.

![[Pasted image 20261124171428.png]]

### Default-VPC
Cada conta da AWS vem com uma VPC-padrão que é pré-configurada para você usar imediatamente. Você não precisa criar e configurar sua própria VPC. Este diagrama é uma VPC-padrão. O bloco CIDR para a VPC-padrão é sempre uma máscara da sub-rede /16. Neste exemplo, o bloco CIDR de 172.31.0.0/16 significa que essa VPC pode fornecer até 65.536 endereços IP. Ele inclui uma sub-rede pública em cada Zona de Disponibilidade na região. Essas sub-redes usam uma máscara da sub-rede /20, fornecendo 4.096 endereços por sub-rede. Também inclui um gateway de internet. A VPC usa uma tabela de rotas principal para conectar as sub-redes ao gateway da internet.

![[Pasted image 20261124171547.png]]


## NACL - Network Access Lists
É uma camada opcional de segurança para a VPC que atua como um **firewall STATELESS (as respostas ao tráfego de entrada permitido estão sujeitas às regras de tráfego de saída (e vice-versa)** para controlar o tráfego de entrada e saída de uma ou mais sub-redes.
Cada VPC vem automaticamente com uma ACL de rede-padrão.
Ela **permite todo o tráfego** IPv4 de entrada e saída por padrão.
![[Pasted image 20261124174120.png]]

## Security Groups
Atua como um **firewall STATEFULL (o tráfego de entrada que é permitido também tem permissão de sair, e vice versa)**.

### Security Groups padrão e novos
Por padrão, um grupo de segurança inclui uma regra de saída que permite todo o tráfego de saída. Você pode remover a regra e adicionar regras de saída que permitem somente tráfego de saída específico. Se o grupo de segurança não tiver nenhuma regra de saída, nenhum tráfego de saída originário da instância será permitido. O tráfego pode ser restrito por protocolo, por porta de serviço e por endereço IP de origem (bloco CIDR ou endereço IP individual) ou grupo de segurança.

![[Pasted image 20261124174634.png]]

###



