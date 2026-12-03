---
aliases:
  - Data Center
capa: "[[capa-aws.webp]]"
---
# Categorias
![[Categorias.base]]

---

# Serviços
![[Serviços.base]]


## Sub-serviços
![[Sub-serviços.base]]

---

# Conceitos
![[Conceitos.base]]


# Geral

#### ARN - Amazon Resource Name
Identifica exclusivamente um recurso na AWS
É obrigatório quando você precisa especificar um recurso de maneira inequívoca em toda a AWS.
- Política IAM
- Banco RDS
- Bucket S3
- ...

![[Pasted image 20261201174352.png|969]]
OBS: IAM é global, por isso não tem Region; S3 precisa ser criado com um Resource-ID unicamente exclusivo, então a AWS consegue descobrir de onde é o bucket sem precisar informar Region, Account-ID e Resource-type
###### Partition
- aws - AWS Regions
- aws-cn - China Regions
- aws-us-gov - AWS GovCloud (US) Regions

###### Service
- ec2
- s3
- rds




