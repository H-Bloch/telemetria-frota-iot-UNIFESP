# Caixa impressa em 3D

| Arquivo | Peça | Dados |
|---|---|---|
| `caixa.gcode` | Corpo da caixa | ~120 × 77 mm de base, 28,25 mm de altura, 188 camadas, ~35,7 g de ABS, ~4 h 54 min |
| `tampa.gcode` | Tampa | ~105 × 77 mm, 0,8 mm de espessura, 5 camadas |

Fatiado no PrusaSlicer 2.9.7: ABS, bico 0,4 mm, 245/240 °C, mesa 100 °C, camada 0,15 mm (1ª 0,2 mm),
3 perímetros, 20 % de preenchimento em grade, sem suporte, mesa 220 × 220 mm.

O G-code é específico da impressora usada (o início faz auto nivelamento `G29` e purga em X −8).
Para outra impressora, fatie de novo a partir do modelo 3D.

ABS foi escolhido porque o interior do carro passa de 60 °C ao sol, temperatura em que o PLA deforma.
Imprima com a impressora fechada para evitar empenamento.

Mais detalhes no capítulo 2 da documentação (`docs/02-hardware-e-montagem.md`).
