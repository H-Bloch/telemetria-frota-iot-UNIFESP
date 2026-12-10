# 8. Solução de problemas

## LED do HC-05

| LED | Significado | O que fazer |
|---|---|---|
| Pisca **rápido** (várias vezes/s) | Ligado, **não conectado** ao ELM | ELM na tomada e ignição ligada? Celular com Bluetooth desligado? Rode o configurador de novo. |
| Pisca **devagar** (1 vez a cada 2 s) | Está no **modo AT** | Tire e recoloque o VCC **sem** segurar o botão. |
| **2 piscadas** a cada 2 s | **Conectado** ao ELM | Normal. |
| Apagado ou fraco | Sem energia | VCC no 5V, GND, carregador de 2 A. |

## Placa do carro

| Sintoma no Serial Monitor | Causa provável | Solução |
|---|---|---|
| `ATI -> ATI`, `0100 -> 0100` (o próprio comando volta) | Fiação errada: o que sai volta | Confira a ordem dos pinos do HC-05 (EN, VCC, GND, TXD, RXD, STATE), TXD→7, RXD→2, e se 2 e 7 não se encostam. |
| `ATI -> (nada)` sempre | HC-05 não conectado ao ELM ou serial errada | Veja o LED do HC-05. Confira o `AT+UART=115200` no configurador. |
| `prefixo ... -> 0/6` em todos | Idem | Idem. |
| `?` em quase tudo, mesmo com o prefixo escolhido | HC-05 picotando muito | Rode o configurador e confira `UART:115200,0,0`. |
| `0100 -> NODATA` ou `UNABLETOCONNECT` | ELM ok, ECU não respondeu | Motor ligado (não só a ignição)? Aguarde: a busca de protocolo tenta de novo. |
| `0100 -> (nada)` | ELM travado na busca | Tire e recoloque o ELM da tomada. |
| Lê, mas cai para "LIGUE O CARRO" sozinho | 10 falhas seguidas | Bluetooth caindo: verifique a alimentação e a distância do HC-05 até o ELM. |
| Velocidade atrasada | — | Confira `INTERVALO_LEITURA_MS` (100) e `CICLOS_POR_EXTRA` (3). |

Ferramenta de diagnóstico: grave `firmware/no-veiculo/diagnostico_hc05_elm`. Ela procura o ELM em 115200, 38400 e 9600, mostra a resposta **crua** de cada comando (com `\r` e `>`), faz `ATI` 10 vezes para medir a estabilidade, pergunta `0100` e `010D` e termina num terminal livre (digite comandos para o ELM no Serial Monitor, com "Carriage return").

## Estação

| Sintoma | Causa provável | Solução |
|---|---|---|
| `[WiFi] conectando em ...` repetindo | Rede 5 GHz, senha errada ou hotspot desligado | Use 2,4 GHz ("Ampliar compatibilidade" no Pixel), confira nome e senha. |
| `[ERRO] Sem Wi-Fi salvo` | Primeira gravação com os campos vazios | Preencha `WIFI_SSID` e `URL_SCRIPT` e grave pela USB. |
| `[Sheets] ... HTTP 401/403` | Implantação sem acesso "Qualquer pessoa" | Refaça a implantação do Apps Script. |
| `[Sheets] ... HTTP 302 OK` mas nada na planilha | `CHAVE` diferente | Deixe igual nos dois lados. Abra a URL `/exec` no navegador para ver se o script está no ar. |
| Tela "SEM SINAL" com o carro ligado | Carro fora do alcance ou parâmetros LoRa diferentes | Confira antenas e se os `LORA_*` são iguais nas duas placas. |
| Perda alta no `# recebidos=... perdidos=...` | Alcance no limite ou muito tráfego | Aproxime as placas; se precisar, volte `LORA_INTERVALO_MS` para 1000 no carro. |
| `[OTA] nao consegui ler o versao.txt` | Repositório privado ou URL errada | Repositório público e URLs `raw.githubusercontent.com` corretas. |
| `[OTA] vN ja foi instalada mas a placa continua...` | `.bin` publicado com `FW_VERSAO` errado | Recompile com o número certo e publique de novo. |
| Tela preta, mas o Serial Monitor funciona | Tela sem alimentação ou flat solto | Aperte RST e veja se aparece a tela de abertura. Verifique o cabinho da tela. Grave um teste simples de OLED. |
| Reinicia sozinha (`rst:0x1 POWERON` repetido) | Alimentação fraca | Troque o cabo USB e a fonte. |
