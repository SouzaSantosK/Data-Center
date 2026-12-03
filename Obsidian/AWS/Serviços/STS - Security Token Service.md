---
tags:
  - Gerenciamento_e_Governanca
---
É um serviço global, que oferece **credenciais temporárias de privilégios limitados** para usuários do IAM ou federados.

- Possui endpoints de serviço globais ou regionais.
- Habilita RBAC (Role-Based Access Control) através de *AssumeRole*
- Habilita **cross-account access**, e **identity federation**.

#### STS APIs
##### AssumeRole
Retorna um conjunto de credenciais temporárias para acessar recursos da AWS.
![[Pasted image 20261201124910.png|594]]


##### AssumeRoleWithSAML
Retorna um conjunto de credenciais temporárias para usuários autenticados via SAML

##### AssumeRoleWithWebIdentity
Retorna um conjunto de credenciais temporárias para usuários autenticados via mobile ou provedor de identidade web
- OAuth 2.0
- OIDC
- ...

##### GetFederationToken
Retorna um conjunto de credenciais (composta por um access key ID, secret access key e security token) para um usuário em uma proxy application.

##### GetSessionToken
Retorna um conjunto de credenciais para usuários IAM com MFA habilitado.

#### Session duration
Você pode definir quanto tempo as credencias STS devem permanecer válidas.

A duração do token STS vai de:
- 900s **(15 minutos)**
- 129.600s **(36 horas)**

Por padrão, a AWS configura como **12 horas**.

Para contas Root ou "account access keys":
A duração só pode ser definida entre:
- **15 minutos**
- **1 hora**

Por padrão, a AWS configura como **1 hora**.

#### Acesso Cross-Account
![[Pasted image 20261201125113.png|462]]

