# 1. Visão geral e arquitetura

## O que o projeto faz

É um sistema de telemetria para um veículo (frota de 1 carro, como prova de conceito). Ele:

1. **Lê dados do carro** pela tomada de diagnóstico OBD2: velocidade, RPM, temperatura do motor, pressão do coletor de admissão e temperatura do ar.
2. **Mostra um painel no carro**: tela OLED animada (velocímetro), LED azul de conexão, LED vermelho e buzzer de alerta acima de 60 km/h.
3. **Calcula a viagem** no próprio carro: distância percorrida, combustível gasto (estimado), velocidade máxima e número de vezes que o limite foi ultrapassado.
4. **Transmite tudo por rádio LoRa** (915 MHz), duas vezes por segundo, para uma estação fixa, sem depender de internet no carro.
5. **A estação grava os dados no Google Sheets** pelo Wi-Fi, com uma fila local para não perder nada quando a internet cai.
6. **Atualização sem fio (OTA)** nas duas placas: o carro pelo navegador (rede Wi-Fi própria) e a estação direto pelo GitHub.

## Diagrama

```
 ┌───────────────┐  Bluetooth   ┌────────┐  UART    ┌─────────────────────┐
 │ ELM327 (OBD2) │──clássico───▶│ HC-05  │─115200──▶│ Heltec V3 — CARRO   │
 │ na tomada do  │   (SPP)      │ mestre │  bps     │ OLED, LEDs, buzzer  │
 │ carro         │              └────────┘          │ cálculo da viagem   │
 └───────────────┘                                  └──────────┬──────────┘
                                                               │ LoRa 915 MHz
                                                               │ 2 pacotes/s
                                                    ┌──────────▼──────────┐
                                                    │ Heltec V3 — ESTAÇÃO │
                                                    │ OLED, fila LittleFS │
                                                    └──────────┬──────────┘
                                                               │ Wi-Fi (HTTPS POST)
                                                    ┌──────────▼──────────┐
                                                    │ Google Apps Script  │
                                                    │ → Google Sheets     │
                                                    │ abas "OBD Leituras" │
                                                    │ e "OBD Viagens"     │
                                                    └─────────────────────┘
```

## Por que cada peça

| Peça | Motivo |
|---|---|
| **ELM327 Bluetooth** | Adaptador OBD2 barato que traduz os protocolos do carro (CAN, KWP, ISO 9141) para comandos de texto (`010D` → `410D3C`). |
| **HC-05** | O ESP32-S3 da Heltec V3 **não tem Bluetooth clássico** (só BLE), e o ELM327 usado só fala Bluetooth clássico (SPP). O HC-05 configurado como **mestre** conecta no ELM e entrega os dados por serial (UART) para a Heltec. |
| **Heltec WiFi LoRa 32 V3** | ESP32-S3 + rádio LoRa SX1262 + tela OLED 128×64 na mesma placa. Uma vai no carro, outra na estação. |
| **LoRa 915 MHz** | Alcance de centenas de metros a alguns km sem internet e sem custo. A faixa de 915 MHz é a permitida no Brasil (Anatel). |
| **Google Sheets + Apps Script** | Banco de dados gratuito, fácil de consultar e de fazer gráficos; o Apps Script vira uma API (URL `/exec`) que recebe os dados. |

## Evolução do projeto (resumo)

1. **Protótipo 1 — ESP32 DevKit** (`firmware/prototipos/`): o DevKit (ESP32 clássico) tem Bluetooth clássico, então conectava direto no ELM327. Serviu para descobrir o MAC do ELM, validar a leitura da velocidade e o alerta com LEDs.
2. **Protótipo 2 — DevKit como ponte**: o DevKit lia o ELM e mandava a velocidade por fio para uma placa ESP32-S3. Funcionava, mas eram duas placas no carro.
3. **Versão final — HC-05 + Heltec V3**: o HC-05 substitui o DevKit como "ponte Bluetooth", e a Heltec faz todo o resto (tela, LoRa, cálculos).

O histórico detalhado dos problemas encontrados está em [07-historico-problemas-e-solucoes.md](07-historico-problemas-e-solucoes.md).

## Organização do repositório

| Caminho | Conteúdo |
|---|---|
| `firmware/no-veiculo/1_configurar_hc05/` | Configura o HC-05 como mestre e o pareia com o ELM327. Roda **uma vez**. |
| `firmware/no-veiculo/2_heltec_carro_hc05/` | Firmware final da placa do carro. |
| `firmware/no-veiculo/diagnostico_hc05_elm/` | Ferramenta de diagnóstico (plano B) quando o carro não lê. |
| `firmware/gateway/3_heltec_estacao_receptor/` | Firmware da estação. |
| `firmware/gateway/versao.txt` e `firmware.bin` | Versão publicada para a atualização remota da estação. |
| `db/4_google_apps_script.gs` | Código do Google Apps Script (lado da planilha). |
| `enclosure/` | Arquivos de impressão 3D da caixa e da tampa (G-code). |
| `firmware/prototipos/` | Códigos dos protótipos com ESP32 DevKit. |
| `docs/` | Esta documentação. |
| `hardware/pci/`, `node-red/`, `firmware/common/` | Pastas reservadas, ainda vazias. |
