# 6. Protocolos e formato dos dados

## 6.1 Pacote LoRa (carro → estação)

Texto ASCII, campos separados por vírgula, enviado a cada 0,5 s:

```
OBD,<viagem>,<seq>,<estado>,<vel>,<temp>,<rpm>,<dist_m>,<comb_ml>,<vmax>,<ultrap>
```

| Campo | Tipo | Significado |
|---|---|---|
| `OBD` | texto fixo | Identifica o pacote do projeto |
| `viagem` | hex 4 dígitos | ID sorteado quando a placa do carro liga (ex. `3FA2`) |
| `seq` | inteiro | Número do pacote, começa em 0 e sobe 1 a cada envio (para contar perdas) |
| `estado` | 0–3 | 0 iniciando, 1 procurando ELM, 2 carro não responde, 3 lendo |
| `vel` | km/h | Velocidade atual |
| `temp` | °C | Temperatura do motor (−99 = ainda não lida) |
| `rpm` | rpm | Rotação do motor |
| `dist_m` | metros | Distância acumulada na viagem |
| `comb_ml` | mililitros | Combustível acumulado na viagem (estimado) |
| `vmax` | km/h | Velocidade máxima da viagem |
| `ultrap` | inteiro | Quantas vezes passou de 60 km/h |

Exemplo: `OBD,3FA2,812,3,62,88,2450,5310,412,71,2`

Os valores são **acumulados** (distância, combustível, máxima). Por isso perder um pacote não perde informação: o próximo já traz o total atualizado.

Rádio: 915 MHz, BW 125 kHz, SF9, CR 4/7, sync word `0x12`, 17 dBm.

## 6.2 Envio estação → Apps Script

POST HTTPS para a URL `/exec`, corpo JSON:

```json
{
  "chave": "obd2-lora-2026",
  "linhas": [
    {"tipo":"leitura","epoch":1764200000,"viagem":"3FA2","estado":3,"vel":62,"temp":88,
     "rpm":2450,"dist_km":5.310,"comb_l":0.412,"kml":12.89,"vmax":71,"ultrap":2,"rssi":-87},
    {"tipo":"viagem","viagem":"3FA2","inicio":1764199400,"epoch":1764200000,"dist_km":5.310,
     "comb_l":0.412,"kml":12.89,"vmax":71,"ultrap":2,"temp_max":91,"duracao_min":10.0,
     "encerrada":false}
  ]
}
```

- `epoch`: segundos desde 1970 (UTC). 0 = relógio da estação ainda não sincronizado.
- `temp` / `temp_max`: `null` quando não lida.
- Resposta do script: `{"ok":true,"n":2}` ou `{"ok":false,"erro":"..."}`.

## 6.3 Planilha

### Aba "OBD Leituras" (uma linha a cada 10 s)

| Coluna | Origem |
|---|---|
| Data/hora | `epoch` (fuso America/Sao_Paulo) |
| Viagem | `viagem` |
| Estado | Iniciando / Procurando ELM327 / Carro desligado / Lendo |
| Velocidade (km/h) | `vel` |
| Temp. motor (°C) | `temp` |
| RPM | `rpm` |
| Distância (km) | `dist_km` |
| Combustível (L) | `comb_l` |
| Consumo médio (km/L) | `kml` |
| Vel. máxima (km/h) | `vmax` |
| Ultrapassagens do limite | `ultrap` |
| Sinal LoRa (dBm) | `rssi` |

### Aba "OBD Viagens" (uma linha por viagem)

| Coluna | Origem |
|---|---|
| Viagem | `viagem` (a linha é **atualizada** enquanto a viagem acontece) |
| Início | `inicio` |
| Última atualização | `epoch` |
| Situação | Em andamento / Encerrada |
| Distância (km), Combustível (L), Consumo médio (km/L) | totais |
| Vel. máxima (km/h), Ultrapassagens do limite | totais |
| Temp. máx. motor (°C) | `temp_max` |
| Duração (min) | `duracao_min` |

O Apps Script só mexe nessas duas abas; outras abas da planilha (gráficos, análises) ficam intactas.

## 6.4 Comandos AT usados

### HC-05 (modo AT, configurador)

| Comando | Função |
|---|---|
| `AT+VERSION?` | Versão do firmware (identifica HC-05 verdadeiro ou clone BLE) |
| `AT+ROLE=1` | Mestre (ele inicia a conexão) |
| `AT+CMODE=0` | Conecta só no endereço do `BIND` |
| `AT+PSWD="1234"` | Senha do ELM (no firmware 2.0 é `AT+PSWD=1234`) |
| `AT+BIND=0010,CC,4F3603` | MAC do ELM327 |
| `AT+UART=115200,0,0` | Velocidade da serial no modo normal |
| `AT+INIT`, `AT+PAIR=...,20`, `AT+LINK=...` | Inicializa, pareia e conecta (`ERROR:(17)` no INIT = já iniciado) |

### ELM327

| Comando | Função |
|---|---|
| `ATI` | Identificação (`ELM327 v2.1`) |
| `ATRV` | Tensão da bateria |
| `ATZ` | Reset |
| `ATE0` / `ATL0` / `ATS0` / `ATH0` | Sem eco / sem quebra de linha / sem espaços / sem cabeçalhos |
| `ATSTFF` | Tempo máximo de espera da ECU |
| `ATSP0` | Protocolo automático |
| `ATDPN` | Mostra o número do protocolo em uso |
| `01xx` | Pede o PID `xx` do modo 01 (dados atuais) |
