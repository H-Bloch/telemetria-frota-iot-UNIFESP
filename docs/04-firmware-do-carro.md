# 4. Como funciona o firmware do carro

Arquivo: `firmware/no-veiculo/2_heltec_carro_hc05/2_heltec_carro_hc05.ino`

## Estrutura

O ESP32-S3 tem dois núcleos. O código usa isso para a tela nunca travar enquanto espera o carro responder:

| Onde roda | O que faz |
|---|---|
| **Tarefa `tarefaOBD`** (núcleo 0) | Conversa com o ELM327 pelo HC-05, lê os PIDs e integra a viagem. Pode ficar bloqueada esperando resposta. |
| **`loop()`** (núcleo 1) | Tela a ~25 quadros/s, LEDs, buzzer, envio LoRa a cada 0,5 s e botão PRG. |

As duas partes trocam dados por variáveis `volatile` (`velObd`, `rpmObd`, `estadoObd`...).

## Estados

| Nº | Estado | Tela | LED azul |
|---|---|---|---|
| 0 | Iniciando | "CARRO INICIANDO" | apagado |
| 1 | Procurando ELM | "PROCURANDO ELM327" | apagado |
| 2 | ELM ok, carro não responde | "LIGUE O CARRO" (carrinho dormindo) | piscando |
| 3 | Lendo | velocímetro animado | aceso |

O número do estado vai no pacote LoRa, então a estação mostra a mesma situação.

## Conversa com o ELM327

O ELM327 recebe comandos de texto terminados em `\r` e responde terminando com o caractere `>` (prompt).

### Função `elmComando()`

Envia o comando de uma vez, lê até o `>` e devolve a resposta em maiúsculas, **sem espaços nem quebras de linha** (ex.: `41 0D 3C` vira `410D3C`). Se chegar um `>` sem nada antes, é o prompt atrasado de um comando anterior e é ignorado.

### Prefixo de envio

Com o HC-05 e o ELM clone usados, o **primeiro caractere** de cada comando às vezes chega estragado no ELM, e ele responde `?` (não entendi). A função `escolherPrefixo()` testa quatro formas de enviar — sem prefixo, com um `\r` antes, com 1 espaço ou com 2 espaços — mandando `ATI` e `ATRV` 6 vezes cada, e fica com a que tem mais respostas limpas. No conjunto do projeto a vencedora foi **"enter antes"** (6/6).

Isso roda **antes** da configuração, senão até o `ATE0` chegaria estragado. O teste também detecta resposta atrasada: se o `ATI` voltar com a tensão (resposta do `ATRV`), não conta ponto.

### Inicialização (duas partes)

**Parte 1 — `configurarELM()`** (precisa só do ELM, não do carro):

1. Envia um `\r` para limpar comando pela metade.
2. Escolhe o prefixo. Se nada funcionar, manda `ATZ` (reset) e tenta de novo. O `ATZ` não é enviado sempre porque alguns clones derrubam o Bluetooth ao reiniciar.
3. Configura: `ATE0` (sem eco), `ATL0` (sem quebra de linha), `ATS0` (sem espaços), `ATH0` (sem cabeçalhos), `ATSTFF` (tempo máximo de espera da ECU) e `ATSP0` (protocolo automático).

**Parte 2 — `conectarCarro()`** (precisa do carro ligado):

1. Pergunta `0100` (quais PIDs o carro tem). Na primeira vez o ELM procura o protocolo do carro, o que pode levar ~10 s; por isso a espera é de 20 s.
2. Na 3ª tentativa pergunta a velocidade direto (`010D`).
3. Se responder (`4100...` ou `410D...`), mostra o protocolo achado (`ATDPN`) e passa a ler.

Se o carro não responde, só a parte 2 é repetida; a parte 1 só é refeita se o ELM parar de responder ao `ATI` (Bluetooth caiu).

### Leitura contínua

A cada ciclo (mínimo de 100 ms):

- Lê a **velocidade** (`010D`) — em todo ciclo, para o painel responder rápido.
- A cada 3 ciclos lê **um** PID extra, em rodízio: RPM (`010C`, 2 de cada 4 vezes), pressão do coletor (`010B`) e, alternando, temperatura do motor (`0105`) ou do ar (`010F`).
- Integra distância e combustível.

| PID | Dado | Conversão |
|---|---|---|
| `0D` | Velocidade | `A` km/h |
| `0C` | RPM | `(256·A + B) / 4` |
| `0B` | Pressão absoluta do coletor (MAP) | `A` kPa |
| `05` | Temperatura do motor | `A − 40` °C |
| `0F` | Temperatura do ar admitido (IAT) | `A − 40` °C |

Se uma leitura chega com `?` (comando estragado), é repetida uma vez. Depois de **10 falhas seguidas** o estado vira "carro não responde" e a parte 2 da inicialização roda de novo.

## Cálculos da viagem

### Distância

A cada ciclo: `distância += velocidade (m/s) × tempo desde o último ciclo`. Se passaram mais de 5 s sem leitura, aquele intervalo é ignorado para não inventar distância.

### Combustível (estimado por "speed-density")

O Gol G5 1.6 **não tem sensor de fluxo de ar (MAF)**, então a vazão de ar é estimada pela pressão do coletor, rotação e temperatura do ar (lei dos gases ideais):

```
ar (g/s) = MAP(Pa) × cilindrada(m³) × (RPM / 120) × eficiência volumétrica / (287,05 × T(K)) × 1000
combustível (L/s) = ar (g/s) / relação ar-combustível / densidade (g/L)
```

- `RPM / 120`: motor 4 tempos admite a cilindrada inteira a cada 2 voltas.
- Gasolina (E27): relação 13,2 e densidade 745 g/L. Etanol: 9,0 e 789 g/L (`COMBUSTIVEL_ETANOL`).
- Com MAP abaixo de 25 kPa acima de 20 km/h considera **freio-motor** (injeção cortada) e conta zero.
- `EFIC_VOLUMETRICA` (0,80) é o ajuste fino. **Para calibrar**: encha o tanque, rode, encha de novo e compare os litros reais com o `Combustível (L)` da planilha. Ajuste na proporção (ex.: planilha marcou 10 L e entrou 11 L → 0,80 × 1,1 = 0,88).

### Velocidade máxima e ultrapassagens

A velocidade máxima é guardada durante a viagem. Uma "ultrapassagem" é contada cada vez que a velocidade passa de 60 km/h; ela só volta a contar depois de cair para 58 km/h ou menos (histerese de 2 km/h, para não contar várias vezes ao ficar oscilando em 60).

### Identificação da viagem

A cada vez que a placa liga ela sorteia um número de 16 bits (`idViagem`, mostrado em hexadecimal, ex. `3FA2`). Todos os pacotes dessa viagem levam esse número.

## Pacote LoRa

Enviado a cada **0,5 s** (o pacote leva ~0,25 s no ar em SF9). O formato está no capítulo 6.

Configuração do rádio (tem que ser igual na estação): 915 MHz, largura de banda 125 kHz, fator de espalhamento 9, taxa de código 4/7, palavra de sincronismo `0x12`, potência 17 dBm.

## Atualização sem fio (OTA) do carro

1. Com o carro **parado** (velocidade 0), segure o botão **PRG** por 3 s. A placa reinicia no modo atualização.
2. Ela cria a rede Wi-Fi **`OBD-CARRO`** (senha `obd2lora`).
3. Conecte o celular ou o PC nessa rede e abra **http://192.168.4.1** (usuário `admin`, senha `obd2lora`).
4. No Arduino IDE, gere o binário em *Sketch → Exportar binário compilado*. Envie o arquivo **`2_heltec_carro_hc05.ino.bin`** (não o `merged` nem o `bootloader`).
5. A tela mostra o progresso e a placa reinicia com a versão nova. Aumente o `FW_VERSAO` a cada versão, para conferir na tela de abertura.

Se ninguém enviar nada em 10 min, a placa volta ao modo normal sozinha.

## Configurações no topo do arquivo

| Constante | Valor | Para que serve |
|---|---|---|
| `PIN_RX_HC05` / `PIN_TX_HC05` | 7 / 2 | Pinos da serial do HC-05 |
| `BAUD_HC05` | 115200 | Igual ao `AT+UART` do configurador |
| `LIMITE_KMH` / `HISTERESE_KMH` | 60 / 2 | Alerta de velocidade |
| `INTERVALO_LEITURA_MS` | 100 | Pausa mínima entre ciclos de leitura |
| `CICLOS_POR_EXTRA` | 3 | De quantos em quantos ciclos lê um PID extra |
| `FALHAS_PARA_SEM_ECU` | 10 | Falhas seguidas até considerar o carro desligado |
| `CILINDRADA_L`, `EFIC_VOLUMETRICA`, `COMBUSTIVEL_ETANOL` | 1.6, 0.80, 0 | Cálculo do consumo |
| `LORA_*` | — | Rádio (igual na estação) |
| `LORA_INTERVALO_MS` | 500 | Intervalo entre pacotes |
| `FW_VERSAO`, `OTA_SSID`, `OTA_SENHA`, `OTA_USUARIO` | — | Atualização sem fio |
