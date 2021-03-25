![CF Logo](https://cftechsol.com/wp-content/uploads/2017/12/caiofrota-logo-300x171.png)

# CF Humidifier

## Bem-Vindos

Este aparelho ajudará no monitoramento de temperatura e umidade de ambientes fechados.
Essas instruções ajudará a instalar e configurar o aparelho.

## Iniciando

Ligue o dispositivo (USB, 5v)

### Conectando o dispositivo na sua rede Wi-Fi

Quando o dispositivo iniciar pela primeira vez, ele criará um ponto de acesso chamado "ESP-DEVICE_ID" (Ex. ESP-DF02B).
A senha de acesso padrão é "12345678".

Se seu dispositivo tiver um visor, você verá as informações nele:

![Display AP](https://github.com/caiofrota/cf-arduino-humidifier/blob/main/img/display_ap.jpeg)

Uma vez conectado ao Wi-Fi, a seguinte tela aparecerá pra você:

![WIFI Portal](https://github.com/caiofrota/cf-arduino-humidifier/blob/main/img/wifi_portal.jpeg)

Clique em "Configure WiFi" e você poderá inserir as credenciais da sua rede Wi-Fi:

![WIFI Config](https://github.com/caiofrota/cf-arduino-humidifier/blob/main/img/wifi_config.jpeg)

Clique em "Save" e seu dispositivo será reiniciado, de agora em diante ele irá tentar se conectar à rede informada anteriormente. Caso não consiga, o ponto de acesso será criado novamente para configuração.

![Display TB OFfline](https://github.com/caiofrota/cf-arduino-humidifier/blob/main/img/display_tb_offline.jpeg)

Uma vez que o dispositivo esteja conecato na sua rede, você poderá acessar as configurações através do IP que aparece abaixo do nome da sua rede Wi-Fi.
Acessando o IP você poderá reconfigurar sua rede, configurar seu servidor, atualizar o firmware, reiniciar ou até apagar todas as configurações anteriormente feitas.

OBS: Se você não definir nenhuma rede, o ponto de acesso desaparecerá dentro de 30 segundos e você poderá usar o dispositivo Offline. Perceba que sempre que o dispositivo reiniciar, você terá uma nova oportunidade para configurar.

![Display Offline](https://github.com/caiofrota/cf-arduino-humidifier/blob/main/img/display_offline.jpeg)

### Conectando ao ThingsBoard

Veja que no canto superior direito há um ícone de um telefone e OFF ao lado. Isso indica que seu dispositivo não está conectado ao ThingsBoard!

![Display TB OFfline](https://github.com/caiofrota/cf-arduino-humidifier/blob/main/img/display_tb_offline.jpeg)

Acesse o IP através do navegador e você verá uma tela a tela que viu quando estava configurando o Wi-Fi. Dessa vez você clicará em "Setup" e verá algo assim:

![WIFI Setup](https://github.com/caiofrota/cf-arduino-humidifier/blob/main/img/wifi_setup.jpeg)

Coloque um nome que você identifique o dispositivo, o servidor do seu ThingsBoard e o token registrado no ThingsBoard.

- Trigger: Porcentagem que o umidificador deve começar a trabalhar ao ser atingida.
- Working Time: Tempo em segundos que o umidificador deve trabalhar constantemente.
- Delay Time: Tempo em segundos que o umidificador deve esperar até uma nova verificação e trabalhar novamente.

Então, clique em "Save" e tudo pronto!

OBS: Aguarde alguns segundos até que "OFF" desapareça e apareça "ON", se não acontecer, você provavelmente entrou com o servidor ou token errado e o dispositivo não está conseguindo se conectar ao ThingsBoard.

### Atualizando o Firmware

**LEIA: _Por favor, NÃO faça isso se você não compreende os riscos! Contate o suporte para mais informações ou orientações._**

Baixe o arquivo correspondente ao seu dispositivo, acesse o IP através do seu navegador e você verá a tela que viu quando estava configurando o Wi-Fi. Dessa vez você clicará em "Update" e verá algo como:

![WIFI Update](https://github.com/caiofrota/cf-arduino-humidifier/blob/main/img/wifi_update.jpeg)

Selecione o arquivo e clique no "Update" que aparecerá em vermelho após você selecionar o arquivo.

### Visor e Botão de Controle

Há um botão de controle que possibilita você configurar o umidificador!

Ao clicar no botão, você perceberá uma pequena mudança no valor inferior direito e você verá 3 valores seguidos por % (Porcentagem), WT e DT.

- % (Percent Sign): Gatilho de Umidade, porcentagem que o umidificador deve começar a trabalhar ao ser atingida.
- WT (Working Time): Tempo em segundos que o umidificador deve trabalhar constantemente.
- DT (Delay Time): Tempo em segundos que o umidificador deve esperar até uma nova verificação e trabalhar novamente.

Você poderá alterar esses valores rotacionando o botão pra esquerda ou pra direita uma vez que você esteja vendo o valor que deseja alterar.

#### Gatilho de umidade

![Humidity Trigger](https://github.com/caiofrota/cf-arduino-humidifier/blob/main/img/display_humidity_trg.jpeg)

#### Tempo de Trabalho

![Working Time](https://github.com/caiofrota/cf-arduino-humidifier/blob/main/img/display_working_time.jpeg)

#### Tempo de Espera

![Delay Time](https://github.com/caiofrota/cf-arduino-humidifier/blob/main/img/display_delay_time.jpeg)

### Iniciando (AP) Ponto de Acesso

Para iniciar o AP (Ponto de Acesso) você deve pressionar e segurar o botão por pelo menos 3 segundos ou até ver AP no canto inferior direito do visor.

### Redefinindo Dispositivo para as Configuções Iniciais

Para redefinir o dispositivo para as configurações iniciais você deverá pressionar e segurar o botão por pelo menos 10 segundos ou até o visor desligar.

OBS: Após isso, você deverá reconfigurá-lo conforme descrito no início deste manual.

### Painel ThingsBoard

![ThingsBoard](https://github.com/caiofrota/cf-arduino-humidifier/blob/main/img/thingsboard.jpeg)