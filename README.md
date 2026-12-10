# Telemetria de Frota IoT — UNIFESP

Velocímetro OBD2 com alerta de velocidade, cálculo da viagem e telemetria por LoRa, com registro em Google Sheets.

```
ELM327 (OBD2) ──BT clássico──> HC-05 ──UART──> Heltec V3 (carro) ──LoRa 915 MHz──> Heltec V3 (estação) ──Wi-Fi──> Google Sheets
                                                 │ OLED animado                       │ OLED animado
                                                 │ LED azul / LED vermelho / buzzer   │ fila local (LittleFS)
                                                 │ distância e consumo da viagem      │ atualização pelo GitHub
```

## Documentação

Leia na ordem para entender e reproduzir o projeto:

| Capítulo | Conteúdo |
|---|---|
| [1. Visão geral e arquitetura](docs/01-visao-geral-e-arquitetura.md) | O que o sistema faz, por que cada peça, evolução do projeto e organização dos arquivos |
| [2. Hardware e montagem](docs/02-hardware-e-montagem.md) | Lista de materiais, ligações, caixa impressa em 3D, instalação no carro |
| [3. Instalação passo a passo](docs/03-instalacao-passo-a-passo.md) | Arduino IDE, HC-05, placa do carro, planilha, estação e teste completo |
| [4. Firmware do carro](docs/04-firmware-do-carro.md) | Conversa com o ELM327, PIDs, cálculo de distância e consumo, OTA pelo navegador |
| [5. Firmware da estação](docs/05-firmware-da-estacao.md) | Recepção LoRa, fila local, envio para a planilha, telas, OTA pelo GitHub |
| [6. Protocolos e dados](docs/06-protocolo-e-dados.md) | Pacote LoRa, JSON enviado, colunas da planilha, comandos AT |
| [7. Histórico de problemas e soluções](docs/07-historico-problemas-e-solucoes.md) | O que deu errado no caminho e como foi resolvido |
| [8. Solução de problemas](docs/08-solucao-de-problemas.md) | Tabelas de sintoma → causa → solução |
| [9. Situação e próximos passos](docs/09-situacao-e-proximos-passos.md) | O que foi testado, o que falta e sugestões |

## Estrutura

| Pasta | Conteúdo |
|---|---|
| `firmware/no-veiculo/1_configurar_hc05` | Configura o HC-05 como mestre e o pareia com o ELM327. Roda **uma vez** na Heltec do carro. |
| `firmware/no-veiculo/2_heltec_carro_hc05` | Firmware final da Heltec do carro: lê o OBD pelo HC-05, tela, LEDs, buzzer, transmissão LoRa e atualização pelo navegador (OTA). |
| `firmware/no-veiculo/diagnostico_hc05_elm` | Diagnóstico (plano B) quando o carro não é lido: mostra as respostas cruas do ELM. |
| `firmware/gateway/3_heltec_estacao_receptor` | Firmware da estação: recebe por LoRa, guarda numa fila local e envia para o Google Sheets pelo Wi-Fi. Inclui OTA pelo GitHub. |
| `firmware/gateway/versao.txt` | Número da versão publicada para o OTA da estação. |
| `db/4_google_apps_script.gs` | Apps Script que recebe os dados e cria as abas `OBD Leituras` e `OBD Viagens`. |
| `enclosure/` | G-code da caixa e da tampa impressas em 3D (ABS). |
| `firmware/prototipos/` | Versões anteriores com o ESP32 DevKit (scanner Bluetooth, velocímetro com LEDs e ponte serial). |
| `docs/` | Documentação completa. |
| `hardware/pci`, `node-red`, `firmware/common` | Reservadas para trabalhos futuros. |

## Resumo rápido

- **Placa**: Heltec WiFi LoRa 32(V3) no Arduino IDE (núcleo esp32 3.3.x). Bibliotecas **U8g2** e **RadioLib**. Serial Monitor em 115200.
- **Ligação do carro**: HC-05 VCC→5V, GND→GND, TXD→7, RXD→2; buzzer no 4; LED vermelho (330 Ω) no 5; LED azul (100 Ω) no 6.
- **Ordem**: configurar o HC-05 → gravar o carro → criar a planilha → gravar a estação (com Wi-Fi 2,4 GHz e URL `/exec`).
- **Sempre com a antena LoRa conectada.**

## Situação

- ✔ Leitura de velocidade testada no carro (ELM327 → HC-05 → Heltec), com LoRa entre as duas Heltec.
- ✔ Envio estação → Wi-Fi → Google Sheets testado com a linha de teste.
- ⏳ Falta testar no carro a versão final da inicialização do ELM, os dados reais de uma viagem chegando na planilha, o OTA e a calibração do consumo. Detalhes no [capítulo 9](docs/09-situacao-e-proximos-passos.md).
