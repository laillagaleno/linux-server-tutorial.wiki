Para iniciar a implementação, precisamos da ISO do Ubuntu Server 24.04 LTS, a utilizada nesse tutorial, disponível nesse link [Acessar ISO](https://ubuntu.com/download/server). Essa ISO, será instalada no software de virtualização Oracle VM VirtualBox versão Versão 7.0. 

![Captura de tela de 2024-05-29 10-45-26](https://github.com/laillagaleno/linux-server-tutorial/assets/82004991/52b5dda3-5b41-4996-82bf-b6e6178f9ea9)

## CONFIGURAÇÃO DA MAQUINA VIRTUAL
Vamos criar nossa VM, clicando no botão 'NOVO'
![Captura de tela de 2024-05-29 10-46-02](https://github.com/laillagaleno/linux-server-tutorial/assets/82004991/bc1ead01-7804-4a9a-b5e5-f56672d3f5ee)

Em seguida, precisamos definir seu nome e a ISO Ubunto Server que baixamos, antes de apertar em "PRÓXIMO"
![Captura de tela de 2024-05-29 10-48-37](https://github.com/laillagaleno/linux-server-tutorial/assets/82004991/adfdf754-31f4-4425-967e-fef5728eaf3a)

Agora precisamos definir o acesso a maquina virtual, voce pode personalizar colocando outro nome de usuario e senha, ou deixando o padrão. Eu quis personalizar, depois podemos clicar em "PRÓXIMO"
![Captura de tela de 2024-05-29 10-49-38](https://github.com/laillagaleno/linux-server-tutorial/assets/82004991/e302d22f-6b4e-49aa-934f-fd9dd7782904)

Vamos agora definir capacidade da memoria e processamento, esse sistema não precisa de muito, então podemos deixar somente 4GB de RAM, depois podemos clicar em "PRÓXIMO"
![Captura de tela de 2024-05-29 10-51-56](https://github.com/laillagaleno/linux-server-tutorial/assets/82004991/ea751d31-c736-4ccd-9aa7-a5eb84f7889d)

Agora devemos escolher o tamanho do disco disponível para a máquina virtual. Aqui não precisamos de muito, então coloquei apenas 10GB de disco para o servidor, depois podemos clicar em "PRÓXIMO".
![Captura de tela de 2024-05-29 10-52-31](https://github.com/laillagaleno/linux-server-tutorial/assets/82004991/3cd88254-9d5d-4d61-bd5c-4429e8dd237f)

Por fim, temos um resumo de como nossa configuração ficou, de uma conferida e depois clique em "FINALIZAR" 
![Captura de tela de 2024-05-29 10-52-51](https://github.com/laillagaleno/linux-server-tutorial/assets/82004991/d4018bc1-008a-44dc-80c0-ae0a736aceb4)

## INSTALAÇÃO DO UBUNTU SERVER
Após aguardar o carregamento do processo de inicialização irá aparecer um janela para selecionar o idioma, localize a opção que deseja e clique na tecla "ENTER". Como esse tutorial esta em português, selecionei ele mesmo. 
![Captura de tela de 2024-05-29 10-54-52](https://github.com/laillagaleno/linux-server-tutorial/assets/82004991/b11b4d99-39ec-4a3b-b781-bcc594893919)

Em seguida, podemos selecionar o layout do teclado, se estiver em dúvida pode usar a opção identify keyboard que irá lhe ajudar, depois podemos ir em "CONCLUÍDO" e teclar em "ENTER".
![Captura de tela de 2024-05-29 10-55-48](https://github.com/laillagaleno/linux-server-tutorial/assets/82004991/51873b42-1be9-4fb1-9c79-0d732315a9d7)

Aqui você seleciona a versão que deseja, mantive a primeira opção Ubuntu Server
![Captura de tela de 2024-05-29 11-00-56](https://github.com/laillagaleno/linux-server-tutorial/assets/82004991/ec5f2551-ccf0-46f2-a8f2-a312679eda47)

Aqui você pode definir a interface de rede que irá utilizar, deixei do mesmo modo que o sistema apresentou
![Captura de tela de 2024-05-29 11-01-48](https://github.com/laillagaleno/linux-server-tutorial/assets/82004991/a13b4ab2-46f7-4ffa-bc74-824f5e86aeff)

As próximas etapas são: Configure o proxy, Configure Ubuntu Arquive Mirror e Guided storage configuration os quais você pode pular se essas configurações não o interessam por agora. No caso desse projeto, não precisamos nos atentar a elas
![Captura de tela de 2024-05-29 11-02-35](https://github.com/laillagalen
![Captura de tela de 2024-05-29 11-05-07](https://github.com/laillagaleno/linux-server-tutorial/assets/82004991/5d67f145-d001-4239-8626-c422a8426570)
o/linux-server-tutorial/assets/82004991/50314221-937f-4f76-bf49-d4c8b3885f0e)
![Captura de tela de 2024-05-29 11-05-44](https://github.com/laillagaleno/linux-server-tutorial/assets/82004991/4273742a-9d25-4511-a61e-6fc0a6d7990d)

Ao final será exibido um resumo de todas as configurações que selecionamos no caminho, confira se está tudo correto. Se estiver ok, é só selecionar concluído. 
![Captura de tela de 2024-05-29 11-06-18](https://github.com/laillagaleno/linux-server-tutorial/assets/82004991/7c0e3300-bcba-4e7b-b974-1349c5fa4e7d)

Irá aparecer um aviso, mas é só selecionar continue e processo de instalação vai iniciar
![Captura de tela de 2024-05-29 11-06-58](https://github.com/laillagaleno/linux-server-tutorial/assets/82004991/3cf764b1-7613-4290-bdfc-8ede089e783d)

## CRIANDO PERFIL DE ROOT DO SERVIDOR
Preencha as informações e não as esqueça, você ira precisar delas para acessar no servidor
![Captura de tela de 2024-05-29 11-08-30](https://github.com/laillagaleno/linux-server-tutorial/assets/82004991/ad32c0a2-456b-470a-b8d2-7536b71bc459)

Após preencher as informações, selecione concluído. Irá aparecer a opção de upgrade para o Ubuntu Pro, basta selecionar skip for now e seguir adiante.
![Captura de tela de 2024-05-29 11-09-56](https://github.com/laillagaleno/linux-server-tutorial/assets/82004991/430cfc17-267c-46dc-9295-d7791de517d9)

Marque a opção para instalar o SSH e prossiga.
![Captura de tela de 2024-05-29 11-10-40](https://github.com/laillagaleno/linux-server-tutorial/assets/82004991/645738b9-0e53-4bab-b3b8-48c904df5e16)


Essas instalações não são necessárias, só prossiga
![Captura de tela de 2024-05-29 11-13-16](https://github.com/laillagaleno/linux-server-tutorial/assets/82004991/98c575a4-166a-4fae-8f80-5d7da9025d19)

Aguarde a instalação. Se tudo deu certo, irá aparecer a opção reboot now nesse caso é só selecionar ela e aguardar o sistema operacional iniciar.
![Captura de tela de 2024-05-29 11-32-36](https://github.com/laillagaleno/linux-server-tutorial/assets/82004991/6e1d5167-ed89-44be-b088-61bb02409f82)

Quando carregar vai aparecer pedindo pra você entrar com o usuário e senha que você definiu.  Pronto, o servidor já está no ponto para podermos iniciar os trabalhos.

![Captura de tela de 2024-05-29 11-35-12](https://github.com/laillagaleno/linux-server-tutorial/assets/82004991/fa4cc459-0a6c-4e14-95db-fe1130230db4)

PARABÉNS se você chegou até aqui, no próximo tutoria iremos instar alguns pacotes!