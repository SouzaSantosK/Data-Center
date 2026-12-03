---
tags:
  - Gerenciamento_e_Governanca
---
É um serviço GLOBAL web que ajuda a controlar o acesso aos serviços e recursos da AWS.

É gratuito e a primeira camade de segurança da AWS.

Permite:
- Criar e gerenciar usuários e grupos
- Definir **roles** com credenciais temporárias
- Atribuir **políticas** para gerenciar permissões

Ao criar uma conta da AWS, ela começa com um **root user**.
Esse usuário tem acesso total, mas a **boa-prática é bloquear seu acesso imediatamente** e criar usuários IAM com o menor privilégio possível necessário.

## Conceitos
### Users
São indivíduos (usuários da organização) que precisam de acesso.
Cada usuário tem a sua própria credencia.

---

### Policy/Policies
É/São objetos do IAM, que quando associado à uma Identidade ou recurso, define suas permissões.

São **documentos JSON** que definem **qual ações são permitidas ou negadas** em **quais recursos** os usuários **possuem certas condições.**

#### Tipos
Elas podem ser de dois tipos:
##### 1. Managed
- Reutilizáveis
- Gerenciadas pela **AWS** ou pelo **Cliente**
	- As políticas **gerenciadas pela AWS não podem ser editadas.**

##### 2. Inline
- Embutida diretamente à um único usuário, grupo ou role.
- Não é reutilizável
- Manual
- Se o recurso for deletado, a política vai junto

#### Classificação
As políticas dependendo de onde são vinculadas se enquadram em duas classificações:
![[Pasted image 20261201173735.png|667]]
##### Identity-based
Vinculadas à usuários, roles e grupos

##### Resource-based
Vinculadas à recursos

#### Componentes
Elas possuem os seguintes componentes básicos:
##### Effect
Permitir ou negar.

##### Action
O que o usuário ou serviço pode fazer
Ex: S3:CreateBucket

##### Resources
Ao que a ação se aplica
Ex: "\*" -> significa "tudo".

##### Condition
Opcional, adiciona lógica.
Ex: permite apenas para um range específico de IPs.

#### Inheritance - Herança
![[Pasted image 20261130115532.png|332]]

---

### Groups
Coleção de usuários, que permite associar políticas para gerenciar os usuários mais facilmente.

---

### Roles (Funções/Papéis)
É uma identidade IAM com permissões, usadas para garantir permissões aos serviços da AWS ou à usuários externos.
Elas não possuem *long-term (longo-prazo)* credentials.

---

#### Casos de uso
##### Acesso cross-account
Permite usuários ou serviços em uma conta AWS acessar recursos em outra.

##### Acesso de Serviços AWS
Garante aos serviços da AWS permissões para agir em seu nome.

##### Acesso de usuários Federados
Habilita federação de identidade com provedores de identidade externo.
Ex: Active Directory

##### Acesso temporário para aplicações
Fornece credenciais de *short-term (curta-duração)* à apps e usuários.

##### Aplicação do acesso de privilégio mínimo
Atribuir funções apenas para tarefas específicas.

---

## Credenciais
![[Pasted image 20261130173820.png|668]]

### Credenciais do Console
Criada no momento da criação do usuário IAM

### MFA - Multi-Factor Authentication
 Exige dois tipos de autenticação:
 - Credenciais (user ID + senha)
 - Código de segurança

Os tipos de dispositivos MFA suportados pela AWS são:
- App - Google Authenticator, Microsoft Authenticator, etc
- FIDO U2F Security Keys
- Hardware MFA devices

---

## Access Analyzer
Recurso que ajuda a **identificar recursos** que podem ser **acessados publicamente** ou através de **contas AWS externas.**

Ele **funciona globalmente**, mas **precisa ser ativado em cada região AWS** em que for usado.

Ele responde perguntas como:
- Tem algum bucket S3 acessível publicamente?
- Tem alguma role assumida por uma conta externa?
- Tem alguma chave KMS compartilhada fora da minha organização?

Usa **Automated Reasoning** para avaliar políticas de recursos.
Analisa:
- Roles IAM
- S3 buckets
- KMS Keys
- SMS - Secrets Manager Secrets
- SQS Queues
- Políticas lambda baseadas em recurso

### Zone of Trust
O IAM Analyzer usa os conceitos de **dentro e fora da Zona de Confiança** para **detectar quaisquer políticas que permitam acesso externo aos itens dentro da sua zona de confiança.**

É um conjunto de identidades, contas ou serviços em que você confia por padrão.
Basicamente sempre serão usuários, roles, contas, ... dos quais você é dono:
- Usuários do IAM
- Funções do IAM
- Instâncias EC2
- Contas AWS

#### Outside Zone of Trust
Terceiros (Auditores, Consultorias, Contas de Parceiros)


![[Pasted image 20261130175059.png|396]]

### Acesso externo
O IAM AA sempre vai notificar quando uma política der acesso à:
- Outra conta AWS
- Um usuário público (tipo quando usado "\*")
- Serviço AWS fora da sua conta
- Organização AWS ou OU

### Acesso não utilizado
Identifica roles IAM, usuários, permissões, chaves de acesso, roles vinculadas à serviços que **não foram usadas nos últimos 90 dias.**
- Possível configurar entre **1 e 365 dias**

### Recursos principais
#### Credentials Report
É um recurso que permite baixar um arquivo CSV que inclui um resumo de:
- se MFA está habilitada
- última senha usada (idade)
- chaves de acesso ativas/inativas
- Idade e quantas vezes as chaves de acesso foram utilizadas

#### Policy Generator
Analisa logs do CloudTrail para recomendar políticas IAM que seguem os **princípios do privilégio mínimo.**

**Funcionamento:**
1. Começa com uma política de permissão e role mais abrangente
2. inspeciona os logs do CloudTrail
3. Gera uma política customizada com apenas as permissões necessárias


# Identity Center
É um serviço de **gerenciamento de acesso** e um **SSO (Single Sign-On) Cloud-Native** da AWS.
Permite criar usuários diretamente no IAM Identity Center ou trazê-los de um IDP existente.
Ele define **políticas IAM pré-configuradas** para roles.

Construído em cima do AWS IAM para facilitar o acesso a:
- Múltiplas contas AWS
- Aplicações AWS
- Serviços de Nuvem como Salesforce e Office 365
- Aplicações personalizadas que suportem SAML

Substitui o antigo AWS SSO service, tudo agora faz parte do IAM Identity Center
![[Pasted image 20261202150519.png]]

Útil para administradores gerenciarem:
- múltiplas contas e aplicações da empresa
- de maneira centralizada o acesso dos usuários
- uma única credencial entre aplicações

Ele não cobra taxa adicional e é gratuito para uma única conta de uso pessoal / demonstração / aprendizado.


Comparativo contra IAM Roles + STS
![[Pasted image 20261202164045.png|826]]

## Conceitos
### Tags
É um **par chave-valor que classifica e filtra recursos da AWS.**
Elas não dão permissão por si só
Podem ser anexadas a qualquer recurso ou principal:
- EC2, S3, usuário, role, grupo, ...

### ABAC - Attribute Based Access Control
É possível **passar atributos**, chamados de **Session Tags**, do seu IDP (Azure AD, Entra ID, Okta) para a AWS.

Políticas do IAM podem usar essas tags para controlar o acesso dinamicamente.
![[Pasted image 20261202164903.png|683]]![[Pasted image 20261202164915.png|654]]

Assim, você não precisa definir as permissões por usuário, você só precisa garantir que cada usuário ou grupo esteja com sua tag específica e as suas políticas filtrarão as permissões com base nessas tags.

## Boas práticas de Segurança
- Use o IAM IC para atribuir conjuntos de permissões e funções entre contas AWS de **um único lugar.**
- Escolha **apenas um método de federação:**
	- Se o IAM IC corresponde às suas necessidades, use apenas exclusivamente.
- Crie **conjuntos de permissões modulares e específicos para cada role** (ex: "DevOpsAdmin", "BillingViewOnly") e atribua eles apenas ao grupo necessário.
- Sempre **atribua permissões via grupos**, não indivíduos.
- **Integre ele com seus provedores de identidade atuais** para logins via SSO e ciclo de vida de gerenciamento mais tranquilos






