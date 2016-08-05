**1.:** Para que possamos realizar a instalação do Nginx iremos efetuar o download do pacote pré-compilado através do comando pkg:

root@master:~ # pkg install nginx

**2.:** Após instalarmos o servidor web Nginx iremos habilitar o serviço para ser inicializado automaticamente através do comando sysrc:

root@master:~ # sysrc nginx_enable=”YES”

**OBS:** Ao digitar o comando acima será setado no arquivo rc.conf que fica armazenado no diretório /etc a variável nginx_enable=”YES”.

**3.:** Depois de instalado o nginx e colocado o serviço para inicializar automaticamente no arquivo rc.conf , iremos inicializar o serviço manualmente através do comando service start:

root@master:~ # service nginx start

**4.:** Para testarmos iremos abrir o navegador e digitar o endereço ip do servidor web, deverá aparecer a mensagem **“Welcome to nginx!”**.