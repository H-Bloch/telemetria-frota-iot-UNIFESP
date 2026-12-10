# 3. Instalação passo a passo

Siga na ordem. Cada etapa diz o que você deve ver para saber que deu certo.

## 3.1 Preparar o Arduino IDE

1. Instale o **Arduino IDE 2.x**.
2. Em *Arquivo → Preferências → URLs adicionais de gerenciadores de placas*, adicione:
   `https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json`
3. Em *Ferramentas → Placa → Gerenciador de placas*, instale **esp32 (Espressif Systems)**. O projeto foi feito com a versão **3.3.x**.
4. Em *Ferramentas → Gerenciar bibliotecas*, instale:
   - **U8g2** (olikraus) — tela OLED
   - **RadioLib** (jgromes) — rádio LoRa. Os códigos funcionam com a 7.x e a 8.x.
5. Para todas as gravações deste projeto:
   - Placa: **Heltec WiFi LoRa 32(V3)**
   - Partition Scheme: deixe o padrão (ele tem espaço para OTA)
   - Serial Monitor: **115200**

Dica: a **primeira compilação** de cada placa demora vários minutos (o IDE compila o núcleo do ESP32 inteiro). As próximas são bem mais rápidas. Se a pasta do Arduino estiver dentro do OneDrive, mova para fora: a sincronização deixa a compilação muito mais lenta.

> ⚠️ Nunca ligue uma Heltec sem a **antena LoRa** conectada: transmitir sem antena pode queimar o rádio.

## 3.2 Configurar o HC-05 (uma vez só)

Código: `firmware/no-veiculo/1_configurar_hc05/1_configurar_hc05.ino`

Ele deixa o HC-05 como **mestre** (`ROLE=1`), ligado só ao MAC do ELM (`CMODE=0`, `BIND`), com a senha do ELM (`1234`) e serial a **115200** (`UART`).

1. Faça a ligação do capítulo 2 (VCC→5V, GND→GND, TXD→7, RXD→2).
2. Faça isso **no carro**, com o ELM327 na tomada e a ignição ligada (assim o pareamento já é testado). O Bluetooth do celular deve estar desligado, para o celular não "roubar" o ELM.
3. **Entrar no modo AT**: tire o fio do VCC do HC-05, **segure o botão** dele, recoloque o VCC e solte. O LED deve piscar **devagar** (1 vez a cada 2 s).
4. Grave o código e abra o Serial Monitor. Se precisar, aperte RST na Heltec.
5. O código procura o HC-05 em várias velocidades, com os fios normais e invertidos, e configura tudo. Resultado esperado:
   - `AT+VERSION?` → `2.0-20100601` ou `3.0-20170601`
   - `AT+ROLE?` → `+ROLE:1`
   - `AT+PSWD="1234"` → `OK`
   - `AT+BIND=...` → `OK`
   - `AT+PAIR=...` → `OK`
   - `AT+LINK=...` → sem resposta (é normal: ele conectou e saiu do modo AT)
6. Se o firmware for o 3.0 e o HC-05 ainda não era mestre, ele sai do modo AT ao mudar o ROLE. O código avisa: entre no modo AT de novo e aperte RST. Na segunda vez ele pula essa parte.
7. No fim, tire e recoloque o VCC **sem** segurar o botão. Com o ELM ligado, o LED deve dar **2 piscadas a cada 2 s**.

**Trocar o ELM327**: descubra o MAC do novo (app de Bluetooth do celular ou `firmware/prototipos/scanner_bt`) e mude `ELM_MAC_HC05` no configurador. O formato é `NAP,UAP,LAP`: o MAC `00:10:CC:4F:36:03` vira `0010,CC,4F3603`.

## 3.3 Gravar a placa do carro

Código: `firmware/no-veiculo/2_heltec_carro_hc05/2_heltec_carro_hc05.ino`

1. Confira as configurações no topo do arquivo, se precisar mudar algo:
   - `LIMITE_KMH` (60) — velocidade de alerta
   - `CILINDRADA_L` (1.6), `EFIC_VOLUMETRICA` (0.80), `COMBUSTIVEL_ETANOL` (0) — cálculo do consumo
2. Grave pela USB.
3. No carro, com o motor ligado, o Serial Monitor deve mostrar algo como:
   ```
   LoRa OK (915 MHz)
   Inicializando ELM327 (via HC-05)...
     prefixo enter antes  -> 6/6 respostas limpas
     ATE0   -> OK
     ...
     0100   -> 4100B83EA011
     ATDPN  -> A5  (protocolo que o ELM achou)
   ELM327 pronto, lendo velocidade.
   Vel  42 km/h | RPM 2100 | MAP  45 kPa | motor  88 C | 1.23 km | 0.110 L
   ```
4. Na tela: carrinho e velocímetro. LED azul aceso = lendo. Acima de 60 km/h: LED vermelho, buzzer e tela tremendo.

Se não ler, veja o capítulo 8 (solução de problemas).

## 3.4 Criar a planilha (Google Sheets)

Código: `db/4_google_apps_script.gs`

1. Crie uma planilha nova no Google Sheets.
2. *Extensões → Apps Script*. Apague o que tiver e cole o código.
3. Salve, escolha a função **`testar`** e clique em **Executar**. Autorize o acesso. Devem aparecer as abas **OBD Leituras** e **OBD Viagens** com uma linha `TEST`.
4. *Implantar → Nova implantação → App da Web*:
   - Executar como: **Eu**
   - Quem pode acessar: **Qualquer pessoa**
5. Copie a URL que termina em **`/exec`**. Abrir essa URL no navegador deve mostrar `{"ok":true,"msg":"Estacao OBD2 LoRa: script no ar"}`.

A constante `CHAVE` (`obd2-lora-2026`) tem que ser igual no Apps Script e na estação. Ela impede que qualquer pessoa com a URL grave dados.

Ao alterar o Apps Script depois, faça *Implantar → Gerenciar implantações → editar → Nova versão*, para a URL continuar a mesma.

## 3.5 Gravar a estação

Código: `firmware/gateway/3_heltec_estacao_receptor/3_heltec_estacao_receptor.ino`

1. No topo do arquivo, preencha:
   - `WIFI_SSID` e `WIFI_SENHA` — rede **2,4 GHz** (no hotspot do celular Pixel, ative "Ampliar compatibilidade")
   - `URL_SCRIPT` — a URL `/exec` do passo anterior
2. Grave pela USB. A placa **salva** esses valores na memória. Em gravações futuras (inclusive pelo OTA), se os campos estiverem vazios (`""`), ela continua usando os salvos.
3. Serial Monitor esperado:
   ```
   Fila local: 0 linhas esperando envio
   Firmware v2 | t ou toque no PRG = teste da planilha | u ou PRG 3 s = atualizar agora
   LoRa OK (915 MHz), aguardando o carro...
   [WiFi] conectado, IP 192.168.x.x
   ```
4. **Teste sem o carro**: toque rápido no botão **PRG** ou digite `t` no Serial Monitor. Deve aparecer `[Sheets] 1 linhas -> HTTP 302 OK` e uma linha `TEST` na planilha.
5. Com o carro ligado, cada pacote recebido aparece no Serial Monitor e o resumo `# recebidos=... perdidos=...` sai a cada 30 s.

## 3.6 Teste completo

1. Estação ligada e com Wi-Fi.
2. Carro ligado com a placa do carro.
3. Em poucos segundos a tela da estação mostra a mesma velocidade do carro, alternando com a tela de viagem.
4. Na planilha: uma linha em **OBD Leituras** a cada 10 s e a linha da viagem em **OBD Viagens**, atualizada a cada 60 s.
5. Desligue o carro: depois de 60 s sem pacotes, a viagem fica como **Encerrada**.
