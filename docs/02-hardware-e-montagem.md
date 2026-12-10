# 2. Hardware e montagem

## Lista de materiais

| Qtd | Item | Observação |
|---|---|---|
| 1 | Adaptador **ELM327 Bluetooth clássico** (clone v2.1) | O usado tem MAC `00:10:CC:4F:36:03` e PIN `1234`. Outro ELM terá outro MAC (veja "Trocar o ELM327" abaixo). |
| 1 | Módulo **HC-05** (placa ZS-040, com botão) | Precisa ser o HC-05 **verdadeiro** (firmware `2.0-20100601` ou `3.0-20170601`). Veja o aviso abaixo. |
| 2 | **Heltec WiFi LoRa 32 V3** (ESP32-S3 + SX1262 + OLED 0,96") | Uma no carro, uma na estação. **Sempre com a antena LoRa conectada.** |
| 1 | LED azul + resistor de **100 Ω** | Conexão com o carro. |
| 1 | LED vermelho + resistor de **330 Ω** | Acima do limite de velocidade. |
| 1 | Buzzer **ativo** 5 V/3,3 V | Alerta sonoro. |
| — | Protoboard ou placa perfurada, jumpers | |
| 2 | Cabo USB-C (dados) + fonte | No carro: carregador de acendedor de **2 A**, cabo curto. |
| 1 | Caixa + tampa impressas em 3D | Arquivos em `enclosure/`. |

### Aviso: HC-05 falso (BLE)

Existem clones vendidos como "HC-05" com firmware `hc05V2.3_le`. Eles são **BLE** (Bluetooth Low Energy), não abrem conexão SPP com o ELM327 e recusam o comando de senha (`AT+PSWD` responde `FAIL`). Para reconhecer:

- **Verdadeiro**: dois chips na plaquinha verde (CSR BC417 + memória flash). `AT+VERSION?` responde `2.0-20100601` ou `3.0-20170601`.
- **Falso**: um chip só, com o espaço da flash vazio. `AT+VERSION?` responde `hc05V2.3_le`.

## Ligação da placa do carro

```
         HC-05 (ZS-040)                     Heltec V3 (carro)
   ┌──────────────────────┐            ┌───────────────────────┐
   │ EN     (não ligar)   │            │                       │
   │ VCC  ────────────────┼────────────┤ 5V                    │
   │ GND  ────────────────┼────────────┤ GND                   │
   │ TXD  ────────────────┼────────────┤ 7   (RX da Heltec)    │
   │ RXD  ────────────────┼────────────┤ 2   (TX da Heltec)    │
   │ STATE  (não ligar)   │            │                       │
   └──────────────────────┘            │ 4 ── (+) buzzer (−) ── GND
                                       │ 5 ── 330 Ω ── LED vermelho ── GND
                                       │ 6 ── 100 Ω ── LED azul ─────── GND
                                       └───────────────────────┘
```

| Heltec | Liga em |
|---|---|
| 5V | VCC do HC-05 |
| GND | GND do HC-05, catodos (perna curta) dos LEDs e − do buzzer |
| 7 | TXD do HC-05 |
| 2 | RXD do HC-05 |
| 4 | + do buzzer |
| 5 | resistor de 330 Ω → LED vermelho |
| 6 | resistor de 100 Ω → LED azul |

Cuidados:

- A ordem dos pinos do HC-05 ZS-040 é **EN, VCC, GND, TXD, RXD, STATE** (impressa no verso). Confira antes de ligar.
- **TXD de um vai no RX do outro.** Se os fios 2 e 7 se encostarem, tudo que a Heltec envia volta igual (`ATI -> ATI`) e o carro nunca é lido.
- O pino **5V** só tem tensão quando a Heltec é alimentada pela USB.
- Não use os pinos **17, 18, 21 e 36** (tela) nem **8 a 14** (rádio LoRa).

## Estação

A estação usa só a Heltec, a antena LoRa e um cabo USB (computador, carregador ou powerbank). Ela precisa estar ao alcance de uma rede Wi-Fi **2,4 GHz**.

## Caixa impressa em 3D

Os arquivos estão em `enclosure/`:

| Arquivo | Peça | Dados do fatiamento |
|---|---|---|
| `caixa.gcode` | Caixa (corpo) | ~120 × 77 mm de base, 28,25 mm de altura; 188 camadas; ~35,7 g de filamento; **~4 h 54 min** |
| `tampa.gcode` | Tampa | ~105 × 77 mm, 0,8 mm de espessura; 5 camadas |

Parâmetros comuns (PrusaSlicer 2.9.7):

- Material **ABS**, bico 0,4 mm, filamento 1,75 mm
- Bico 245 °C na 1ª camada e 240 °C nas demais; mesa 100 °C
- Camada 0,15 mm (1ª camada 0,2 mm), 3 perímetros, 6 camadas sólidas em cima e 5 embaixo
- Preenchimento 20 % (grade), sem suporte
- Mesa de 220 × 220 mm; o G-code inicial faz auto nivelamento (`G29`) e uma purga em X −8 — foi gerado para a impressora usada no projeto. **Em outra impressora, fatie de novo a partir do modelo**, porque o G-code é específico da máquina.

ABS é recomendado porque o interior do carro passa de 60 °C ao sol, temperatura em que o PLA deforma. Imprima com a impressora fechada para o ABS não empenar.

## Montagem no carro

1. Ligue o ELM327 na tomada OBD2 (no Gol G5, embaixo do painel, do lado do motorista).
2. Coloque a placa do carro na caixa, com a tela visível e a antena para fora ou encostada na tampa.
3. Alimente pela USB num carregador de 2 A no acendedor.
4. Ligue a ignição. O LED do HC-05 deve passar a dar **2 piscadas a cada 2 s** (conectado ao ELM).
