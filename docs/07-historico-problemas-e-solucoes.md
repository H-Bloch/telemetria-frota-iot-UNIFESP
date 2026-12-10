# 7. Histórico: problemas encontrados e como foram resolvidos

Este capítulo registra o que deu errado durante o desenvolvimento e por quê. Ele serve para quem continuar o projeto não repetir os mesmos caminhos.

## 7.1 ESP32-S3 não tem Bluetooth clássico

**Problema**: a ideia inicial era a Heltec V3 conectar direto no ELM327. O ESP32-S3 só tem **BLE**, e o ELM327 usado só fala **Bluetooth clássico (SPP)**. A biblioteca `BluetoothSerial` nem compila para o S3.

**Caminho**:
1. Protótipo com **ESP32 DevKit** (ESP32 clássico, que tem Bluetooth clássico) conectando direto no ELM (`firmware/prototipos/devkit_obd_leds`).
2. DevKit como **ponte**: lia o ELM e mandava a velocidade por fio para o S3 (`devkit_obd_ponte_serial`).
3. **Solução final**: módulo **HC-05** em modo mestre fazendo a ponte Bluetooth ↔ serial. Mais barato, menor e uma placa a menos no carro.

## 7.2 Descobrir o ELM327

O ELM aparece como "OBDII" e aceita PIN `1234`. O MAC (`00:10:CC:4F:36:03`) foi descoberto com o `firmware/prototipos/scanner_bt`. É importante deixar o Bluetooth do celular **desligado**: o ELM só aceita uma conexão por vez.

## 7.3 HC-05 "picotando" comandos

**Sintoma**: o ELM respondia `?` (não entendi) a comandos certos, ou respostas chegavam trocadas (a resposta de um comando aparecendo no seguinte).

**Causas e soluções**:
- A 9600 bps o HC-05 quebrava o comando em pedaços pelo Bluetooth. Subir a serial para **115200** (`AT+UART=115200,0,0`) fez o comando ir num pacote só.
- Mesmo assim o **primeiro caractere** às vezes chega estragado. Solução: um **prefixo** antes do comando (um `\r` ou espaços, que o ELM ignora), escolhido automaticamente por teste (`escolherPrefixo()`, capítulo 4).
- Respostas atrasadas: a função de envio descarta um `>` que chega sozinho (prompt de comando anterior) e o teste de prefixo alterna `ATI`/`ATRV` para detectar troca.

## 7.4 HC-05 falso (firmware `hc05V2.3_le`)

**Sintoma**: com um HC-05 de reposição, o `AT+PSWD` dava `FAIL` em todos os formatos, o `AT+UART` mudava a velocidade na hora (os comandos seguintes ficavam sem resposta) e ele nunca conectava no ELM.

**Causa**: era um clone **BLE** vendido como HC-05. Não tem SPP, então não há como conectar no ELM327 clássico. Visualmente: um chip só e o espaço da memória flash vazio.

**Solução**: trocar por um HC-05 verdadeiro (firmware `3.0-20170601`), que configurou e pareou de primeira. O configurador ficou mais robusto: testa 10 formatos de senha, deixa o `AT+UART` por último e acompanha a troca de velocidade.

## 7.5 Particularidades do firmware 3.0-20170601

- O modo AT completo é a **38400 bps**, entrando com o botão segurado ao ligar.
- A senha precisa de aspas: `AT+PSWD="1234"`.
- Ao mudar o `ROLE` ele **sai do modo AT**. Por isso o configurador pula o ROLE se já for mestre e pede para rodar de novo se mudou.
- `AT+INIT` → `ERROR:(17)` quer dizer "já iniciado" (não é erro).
- `AT+LINK` sem resposta normalmente quer dizer que **conectou** (ele sai do modo AT).

## 7.6 Eco dos comandos (fiação)

**Sintoma**: a tela mostrava "LIGUE O CARRO" com o carro andando. No Serial Monitor, todo comando voltava igual: `ATZ -> ATZ`, `0100 -> 0100`, mesmo depois do `ATE0`.

**Causa**: o HC-05 estava **ligado errado** — o que a Heltec enviava voltava para ela mesma, sem passar pelo ELM.

**Como reconhecer**: se depois do `ATE0` (que desliga o eco do ELM) os comandos continuam voltando, quem está devolvendo não é o ELM. Confira a ordem dos pinos do HC-05 e se os fios dos pinos 2 e 7 não se encostam.

## 7.7 Ordem da inicialização

**Sintoma**: com a fiação certa, o `ATI` respondia `??` e toda a configuração (`ATE0`, `ATL0`...) voltava `?`. Só com o prefixo "enter antes" as respostas vinham limpas (6/6).

**Causa**: a versão anterior configurava o ELM **antes** de escolher o prefixo, então a configuração inteira chegava estragada.

**Solução**: escolher o prefixo **primeiro** e só depois configurar. O teste de prefixo passou a ignorar o eco do comando. Também foi removida a gravação do protocolo na memória, que tinha guardado um valor errado (7) e fazia o `0100` não responder.

## 7.8 Atraso na velocidade

**Sintoma**: o velocímetro atrasava, principalmente nas frenagens, e a estação parecia perder dados.

**Causas e soluções**:
- Um **filtro de saltos** descartava mudanças de mais de 25 km/h até a leitura seguinte confirmar. Nas frenagens isso segurava o valor antigo. O filtro foi removido.
- Um PID extra era lido em **todo** ciclo, dobrando o tempo entre leituras de velocidade. Passou a ser 1 extra a cada 3 ciclos.
- O intervalo mínimo entre leituras caiu de 200 ms para **100 ms**.
- O LoRa passou de 1 para **2 pacotes por segundo**.

## 7.9 Atualização remota da estação

- O repositório era **privado** e o `raw.githubusercontent.com` respondia 404. O repositório foi tornado **público**.
- Para poder publicar o código sem senhas, o Wi-Fi e a URL ficam **salvos na memória** da placa na primeira gravação.
- Foi incluída uma proteção para não ficar reiniciando em loop se o `.bin` publicado estiver com o `FW_VERSAO` errado.

## 7.10 Consumo sem sensor MAF

O Gol G5 1.6 não informa fluxo de ar (PID `0110`). O consumo passou a ser **estimado** por speed-density (pressão do coletor, rotação e temperatura do ar), com um fator de calibração (`EFIC_VOLUMETRICA`). Veja o capítulo 4.

## 7.11 Wi-Fi da estação

O ESP32 só conecta em **2,4 GHz**. O hotspot do Pixel 9 vem em 5 GHz; é preciso ativar **"Ampliar compatibilidade"**. Redes com página de login (convidados) não funcionam.
