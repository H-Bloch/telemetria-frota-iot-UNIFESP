# 5. Como funciona o firmware da estação

Arquivo: `firmware/gateway/3_heltec_estacao_receptor/3_heltec_estacao_receptor.ino`

## Estrutura

| Onde roda | O que faz |
|---|---|
| **Interrupção do rádio** | Avisa que chegou um pacote LoRa. |
| **`loop()`** (núcleo 1) | Trata o pacote, desenha a tela (~25 quadros/s), lê o botão PRG e o Serial Monitor, coloca linhas na fila. |
| **Tarefa `tarefaUpload`** (núcleo 0) | Conecta no Wi-Fi, acerta o relógio (NTP), envia a fila para a planilha e procura atualização no GitHub. |

Assim a tela e a recepção LoRa continuam funcionando mesmo quando o envio pela internet demora.

## Recepção dos pacotes

Cada pacote `OBD,...` (formato no capítulo 6) é validado e guardado. A estação também:

- **Detecta viagem nova**: se o número da viagem mudou (o carro foi religado), fecha a anterior e abre outra.
- **Conta pacotes perdidos** pelo número de sequência (`seq`). A cada 30 s o Serial Monitor mostra:
  `# recebidos=1234 perdidos=12 perda=1.0% | fila=3 | wifi=ok`
- Guarda o sinal (RSSI e SNR) de cada pacote.
- **Encerra a viagem** depois de 60 s sem receber pacotes.

## Fila local (LittleFS)

Tudo que vai para a planilha passa por um arquivo na memória flash da própria placa:

1. Cada linha (JSON) é **acrescentada no arquivo** assim que é gerada.
2. A tarefa de envio lê até **20 linhas**, manda num POST só e, se a planilha confirmar, **apaga essas linhas** do arquivo.
3. Sem Wi-Fi, as linhas se acumulam e são enviadas quando a rede volta. A fila **sobrevive a desligar a placa**.
4. Limite de 400 kB: com a fila cheia, as leituras novas são descartadas, mas as linhas de viagem (essenciais) continuam entrando.

O que entra na fila:

| Linha | Quando |
|---|---|
| `leitura` | A cada **10 s** durante a viagem (velocidade, temperatura, RPM, distância, consumo, sinal) |
| `viagem` | A cada **60 s** e ao **encerrar** a viagem (resumo) |

## Envio para o Google Sheets

- POST HTTPS para a URL `/exec` do Apps Script, com a `CHAVE` no corpo.
- O Google responde **HTTP 302** (redirecionamento) quando o script recebeu; a estação considera 302 e 200 como sucesso.
- Data e hora vêm da internet (NTP, fuso de Brasília). Enquanto o relógio não sincroniza, o horário vai como 0 e a planilha usa a hora de chegada.
- Se a rede tem página de login (rede de convidados), o envio falha; use o hotspot do celular.

## Telas

| Situação | Tela |
|---|---|
| Sem pacote há mais de 5 s | "SEM SINAL" |
| Carro iniciando / procurando ELM / desligado | Igual à tela do carro |
| Carro lendo | Velocímetro por 6 s, depois a **tela de viagem** por 4 s, alternando. Acima do limite fica só no velocímetro com alerta. |
| Atualizando | "ATUALIZANDO", `v1 -> v2` e porcentagem |

A **tela de viagem** mostra: velocidade atual, distância (km), combustível gasto (L), consumo médio (km/L) e **consumo instantâneo**. O instantâneo é calculado pela diferença de distância e combustível nos últimos ~5 s: em km/L com o carro andando (≥ 5 km/h), ou em L/h parado.

No canto da tela aparecem o ícone do Wi-Fi e o número de linhas esperando envio. Um pontinho pisca a cada pacote recebido.

## Botão PRG e Serial Monitor

| Ação | Efeito |
|---|---|
| Toque rápido no PRG ou `t` | Coloca uma linha de **teste** (viagem `TEST`) na fila |
| Segurar PRG 3 s ou `u` | Procura atualização no GitHub **agora** |

## Wi-Fi e URL salvos na memória

Na gravação por USB, se `WIFI_SSID`, `WIFI_SENHA` e `URL_SCRIPT` estiverem preenchidos, a placa grava esses valores na memória (Preferences). Se estiverem vazios (`""`), ela usa os que já estavam salvos. Assim é possível publicar o código num repositório público sem as senhas e a placa continua funcionando.

## Atualização remota pelo GitHub (OTA)

A cada **5 min** (ou ao segurar o PRG por 3 s), com Wi-Fi:

1. Baixa `firmware/gateway/versao.txt` do repositório (`raw.githubusercontent.com`).
2. Se o número for **maior** que o `FW_VERSAO` da placa, baixa `firmware/gateway/firmware.bin`, grava e reinicia.
3. Proteção: se já tentou instalar aquela versão e continuou na antiga (por exemplo, o `.bin` publicado foi compilado com o `FW_VERSAO` errado), não fica reiniciando em loop.

**Para publicar uma versão nova:**

1. Aumente o `FW_VERSAO` no código (ex.: 2 → 3).
2. *Sketch → Exportar binário compilado*.
3. Copie `3_heltec_estacao_receptor.ino.bin` para `firmware/gateway/firmware.bin`.
4. Escreva o mesmo número (3) no `firmware/gateway/versao.txt`.
5. Faça commit e push. Em até 5 min a estação se atualiza.

O repositório precisa ser **público**, senão o `raw.githubusercontent.com` responde 404.

## Configurações no topo do arquivo

| Constante | Valor | Para que serve |
|---|---|---|
| `WIFI_SSID`, `WIFI_SENHA`, `URL_SCRIPT` | — | Rede e planilha (salvos na memória) |
| `CHAVE` | `obd2-lora-2026` | Senha compartilhada com o Apps Script |
| `INTERVALO_LEITURA_MS` | 10000 | Uma linha de leitura a cada 10 s |
| `INTERVALO_VIAGEM_MS` | 60000 | Atualiza o resumo da viagem a cada 60 s |
| `FIM_VIAGEM_MS` | 60000 | Sem pacote por 60 s = viagem encerrada |
| `MAX_FILA_BYTES`, `LINHAS_POR_ENVIO` | 400000, 20 | Fila local |
| `FW_VERSAO`, `URL_VERSAO`, `URL_FIRMWARE`, `INTERVALO_OTA_MS` | — | Atualização pelo GitHub |
| `LORA_*` | — | Rádio (igual no carro) |
| `LIMITE_KMH`, `TIMEOUT_LORA_MS` | 60, 5000 | Alerta e "sem sinal" |
