**Configuração CARP FreeBSD 10.3**

**Configuração em ambos os servidores (master/backup):**

**1.:** Primeiramente deveremos ativar o suporte em tempo de inicialização para CARP, adicionando uma entrada para o módulo do kernel carp.ko em /boot/loader.conf:
carp_load=”YES”

**2.:** Após ativarmos o suporte em tempo de inicialização deveremos carregar o módulo CARP:
root@master:~ # kldload carp

**3.:** Depois de inicializado o serviço, confirmaremos se ele esta ativo através do comando kldstat:

root@master:~ # kldstat
Id	Refs	Address	Size		Name
1	3	0xc0400000	140bd98	kernel
2	1	0xc180c000	ba74	carp.ko

**Configuração Servidor Master:**

**4.:** Agora começaremos a configuração da interface de rede, onde iremos adicionar um ip virtual do qual será compartilhado com os dois servidores, para isso iremos editar o arquivo rc.conf, no servidor master faremos a seguinte configuração:

root@master:~ # ee /etc/rc.conf
ifconfig_em0_alias0=”vhid 1 pass testpass alias 192.168.0.105/24”

Após salvar as alterações no arquivo rc.conf, reinicialize o computador através do comando reboot.

**Configuração Servidor Backup:**

**6.:** Realizado a configuração no servidor primário iremos efetuar a mesma configuração no servior de backup, editando o arquivo rc.conf:

root@slave:~ # ee /etc/rc.conf
ifconfig_em0_alias0=”vhid 1 advskew 100 pass testpass alias 192.168.0.105/24”

Após salvar as alterações no arquivo rc.conf, reinicialize o computador através do comando reboot. 