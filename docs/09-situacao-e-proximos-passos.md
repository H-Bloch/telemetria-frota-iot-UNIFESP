# 9. Situação na entrega e próximos passos

## O que foi testado e funciona

- ✔ Leitura da velocidade no carro (Gol G5 1.6) pelo caminho ELM327 → HC-05 → Heltec, com painel (tela, LEDs, buzzer).
- ✔ Comunicação LoRa entre as duas Heltec.
- ✔ Envio estação → Wi-Fi → Google Sheets (linha de teste chegando na planilha).
- ✔ Configuração e pareamento do HC-05 verdadeiro (firmware 3.0-20170601).

## O que ainda precisa ser confirmado

- ⏳ A versão final da inicialização do ELM (prefixo escolhido **antes** da configuração, capítulo 7.7) foi escrita a partir do log do último teste, mas **ainda não foi testada no carro**.
- ⏳ Dados reais de uma viagem completa chegando na planilha e o fechamento da viagem.
- ⏳ Atualização sem fio (OTA) nas duas placas.
- ⏳ Calibração do consumo (`EFIC_VOLUMETRICA`) comparando com um abastecimento real.
- ⏳ Teste de alcance do LoRa em campo.

## Próximos passos sugeridos

1. **Testar a versão final no carro** e anotar o log da inicialização (o `ATDPN` mostra o protocolo do carro).
2. **Guardar o prefixo na memória**: hoje o teste de prefixo roda a cada inicialização (1 a 2 s). Dá para salvar o que funcionou e só conferir com 2 comandos.
3. **PCI** (`hardware/pci/`): trocar a protoboard por uma placa soldada, que aguenta a vibração do carro.
4. **Alimentação**: um regulador próprio (12 V → 5 V) ligado na tomada OBD2 (pino 16 tem 12 V) em vez do carregador do acendedor.
5. **Painel de visualização** (`node-red/`): gráficos em tempo real a partir da planilha ou recebendo os dados direto da estação.
6. **Mais veículos**: o ID da viagem já separa viagens; para uma frota, incluir um ID fixo do veículo no pacote LoRa e uma coluna na planilha.
7. **Segurança**: a `CHAVE` vai em texto no POST (protegido pelo HTTPS). Para produção, gerar uma chave por estação e não publicar o código com o Wi-Fi preenchido.
