---
tags:
  - Conceitos
---
É o processo de conceder acesso à usuários externos por meio de IDPs (Identity Providers) externos aos seus recursos internos.

## Identity Federation
Permite usuários de um external IDP acessarem a AWS sem criar usuários IAM.

- Usuários do AD podem acessar a console sem criar credenciais novas
- Usuários web ou móveis pode enviar imagens e documentos à buckets do S3

### IDPs
- SAML 2.0 - Active Directory
- OIDC - Azure Entra ID, Okta, Google Workspace
- Custom Identity Broker
- Amazon Cognito - Web Identity Federation
- IAM Identity Center

### Federação via SAML 2.0
SAML - Security Assertion Markup Language

É um padrão aberto usado por múltiplos IDPs 
Na AWS usa a API do STS: ***AssumeRoleWithSAML***
![[Pasted image 20261201172651.png|702]]



