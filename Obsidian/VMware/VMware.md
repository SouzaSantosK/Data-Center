## Tipos de arquivos

### de Disco Virtual
###### flat.vmdk
É o **disco rígido bruto da VM.**
É nele que ficam armazenados todos os dados reais do sistema operacional, arquivos e programas.

###### .vmdk
É o arquivo descritor do disco.
É um texto simples que contém a geometria do disco, número de setores, tipo de controlador e **aponta diretamente para o arquivo flat.vmdk

OBS: no vSphere web, o ESXi costuma esconder o flat.vmdk e mostrar um único arquivo .vmdk unificado com o tamanho total alocado.
- Observe que ao mover esse arquivo, ele move apenas o .vmdk (descritor) e depois você precisa mover o arquivo flat.vmdk também

### de Estado da VM

###### .vmx
É o arquivo principal de configuração da VM.
Ele contém toda as configurações de hardware virtual.
- RAM
- vCPU
- NICs virtuais
- Discos conectados
- etc
Sem ele, a VM desaparece do painel ESXi mesmo que o .vmdk ainda exista.

###### .vmsd
Arquivo de metadados de Snapshots.
Guarda a árvore e o histórico de snapshots da VM.
Mesmo que não tenha snapshots criados, esse arquivo sempre existe.

###### .vmxf
Arquivo complementar de configuração estendida.
Guarda informações secundárias de inventário.
Geralmente usado quando a VM faz parte de grupos/clusters no vCenter.

### de Arquivos Temporários e Trava de Segurança
###### .vmx.lck (Lock Directory)
Arquivo de trava de segurança.
Sempre que uma VM é ligada, o ESXi cria esse arquivo temporário para "trancar" a VM. 
sso impede que outro host ou processo tente ligar a mesma máquina simultaneamente, o que corromperia o disco.
OBS: **Ele desaparece automaticamente quando a VM é desligada.**

###### .vmx~
Um **backup temporário** do arquivo de configuração `.vmx`.
Criado pelo ESXi sempre que há alteração em alguma configuração da VM na interface web.
Caso ocorra uma queda de energia ou falha durante a alteração, o ESXi usa o `.vmx~` para restaurar a configuração anterior.

###### .hlog
Arquivo de logs da VM.
O `.hlog` guarda o histórico de alterações de reconfiguração de discos/snapshots do hipervisor.

###### .aux.xml
Arquivos de metadados auxiliares de I/O e migração.
O `aux.xml` armazena informações estendidas de configuração de dispositivos auxiliares.
