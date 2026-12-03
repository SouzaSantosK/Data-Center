```
# Listar volumes de disco
df -hT

# Listar todos os volumes de bloco
lsblk -f

# Listar volumes lógicos (LVM)
sudo pvs
sudo vgs
sudo lvs

# Procurar por serviços específicos rodando
sudo systemctl list-unit-files | grep firebird

# Mostra informações de hardware e sistema
uname (-a | -r | -m)
cat /etc/os-release
lscpu
free -h
lsblk -f

ps aux
top




```