
###### Listar todos os compartilhamentos
```
# No CMD
net share
# para um PC remoto na rede
net view \\NomeDoComputador

# No powershell
Get-SmbShare

# Via GUI
Windows + r -> compmgmt.msc


```
`

###### Procurando arquivos
```
# No powershell
Get-ChildItem -Path "C:\Caminho\Da\Pasta" - Recurse -Filter "*.pdf" ou "nome_do_arquivo.extensao"

```

###### Gerais
```
# No Powershell

# Mostra quem é o DC responsável pelas roles FSMO do domínio
netdom query fsmo

# Lista DCs do domínio
Get-ADDomainController -Filter * | Select-Object Name, HostName, IPv4Address, Site

# Consultar registros SRV do DNS (Controladores de Domínio):
nslookup -type=srv _ldap._tcp.dc._msdcs.SEUDOMINIO.LOCAL

# Mostra quem é o DC da sua sessão atual
echo %LOGONSERVER%

# Lista todas as funções e recursos instalados (Windows Server Manager)
Get-WindowsFeature | Where-Object Installed | Select-Object Name, DisplayName

# Lista todos os serviços instalados no servidor
Get-Service -ComputerName "NOME_DO_SERVIDOR"
 

```