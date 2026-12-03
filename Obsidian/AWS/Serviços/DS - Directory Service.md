---
tags:
  - Gerenciamento_e_Governanca
---
Basicamente são bancos de dados centralizados e organizados hierarquicamente que permitem gerenciar identidades e acessos.
- Fornece autenticação (quem é você?)
- Autorização (o que você pode fazer?)

O DS usado na AWS é o **Microsoft Active Directory.**

Ele permite acessar aplicações que podem exigir acesso domain-joined:
Ex:
- Gerenciar quem pode acessar instâncias EC2 Windows
- Integrar RDS - SQL Server
- Habilitar o Amazon WorkSpaces - Windows

###### Autenticando na AWS usando AD
![[Pasted image 20261202122305.png|702]]


A AWS oferece 3 opções:
![[Pasted image 20261202125146.png|800]]


# 1. Managed Microsoft AD
É um **AD totalmente gerenciado pela AWS**, hospedado em múltiplas AZs
Suporta:
- Group Policy, LDAP e Kerberos
- Trust relationship com AD on-premises
- Instâncias EC2 podem ingressar no domínio sem problemas
- Autenticação de usuários para serviços da AWS

A AWS cuida dos patches, replicação, HA e monitoramente.
Você cuida dos usuários, grupos e políticas, assim como no on-prem.


# 2. AD Connector
![[Pasted image 20261202123605.png]]

É um proxy lightweigh para que os serviços da AWS se autentiquem pelo seu **AD on-premises.**
Não armazena dados de diretório na AWS.
As requisições de autenticação são feitas pelo proxy ao AD on-prem via **VPN ou Direct Connect.**

Útil caso:
- você já tem um AD funcional
- quer evitar duplicação de diretórios
- autenticar nos serviços AWS usando AD on-prem

## Integração e confiança
![[Pasted image 20261202125434.png]]

A AWS fornece 3 opções de confiança:
### 1. One-Way Trust
A AWS confia no AD on-prem (mas não vice-versa)

### 2. Two-Way Trust
Acesso híbrido total entre a AWS e o on-prem

### 3. Forest Trust
Organizações separadas podem compartilhar recursos entre si.

Ex:
![[Pasted image 20261202125719.png]]
Nesse cenário Domain A confia em B, mas B não confia em A.
Então os usuários em B podem acessar os recursos em A, mas os usuários de A não podem fazer nada em B.



# 3. Simple AD
Baseado em Samba e de baixo-custo (cost-effective).

Suporta recursos básicos do AD:
- **Users, groups, Computer joins**
- Group policies básicas e **autenticação baseada em Kerberos.**

Tem 2 tamanhos:
- Small:
	- 2000 objetos / 500 usuários
- Large:
	- 20000 objetos / 5000 usuários

Ele NÃO SUPORTA
- Trust Relationship
- Organizational Units
- Custom Schema Extensions

Útil para:
- Desenvolver/testar workloads
- Ambientes de pequena-escala que não exigem todos os recursos do AD




