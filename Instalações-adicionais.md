Antes de iniciar a instalação, vamos configurar o SSH. Abra o arquivo `sshd_config` com o editor de texto `nano`. No arquivo descomente a linha da porta, aqui você pode deixar a padrão 22 ou escolher uma de sua preferência. Depois disso salve o arquivo digitando ctrl+oou ctrl+x e depois y seguido de enter.

![Captura de tela de 2024-06-08 09-28-22](https://github.com/laillagaleno/linux-server-tutorial/assets/82004991/1cc35646-4e15-4270-8fba-6195d878788a)

Depois de feito isso, reinicie o serviço com o seguinte comando `/etc/init.d/ssh restart`. 

## Instale Ferramentas Úteis
Agora vamos instalar algumas ferramentas, rode o comando: `apt install links net-tools iptraf iptraf-ng` 

![Captura de tela de 2024-06-08 10-26-17](https://github.com/laillagaleno/linux-server-tutorial/assets/82004991/0c45f153-14e1-4254-86fa-f769b9b90c71)