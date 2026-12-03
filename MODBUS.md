# MP2026 — registradores Modbus RTU usados pelo simulador

Registradores do controlador MP2026 da Sanick que o simulador usa no modo **Equipamento (USB)**.

- **Comunicação:** RS485 2 fios · Modbus RTU · padrão **57600 8N1**, **endereço 2**.
- **Papéis:** o computador (ou o indicador) é o mestre e o MP2026 é o escravo.
- **Funções:** 03 (ler registradores), 06 (escrever um registrador), 16 (escrever vários).
- **Formato:** U16, salvo indicação. U32 em big-endian, com a palavra alta primeiro.
- **Endereços:** base 0 (0x0100 = registrador 40257).

## Identificação · 0x0000

| Endereço | Nome | Acesso | Unidade / faixa | Descrição |
|---|---|---|---|---|
| 0x0000 | ID do dispositivo | R | 0x2026 | Confirma que o escravo é um MP2026 |
| 0x0001 | Versão de firmware | R | MSB.LSB | Ex.: 0x0102 = v1.2 |
| 0x0002 | Revisão de hardware | R | U16 | |
| 0x0003–0x0004 | Número de série | R | U32 | |

## Comando · 0x0100

| Endereço | Nome | Acesso | Unidade / faixa | Descrição |
|---|---|---|---|---|
| 0x0100 | Operação (O) | RW | 0–1 | 0 = desligado · 1 = ligado |
| 0x0101 | Reset da contagem (R) | W | 1 | Escrever 1 zera o valor atual (PV = 0) |
| 0x0102 | Comunicação com o sensor | W | 0–1 | 1 = abre · 0 = fecha |
| 0x0103 | Reset de alarme | W | 1 | Escrever 1 limpa o alarme, se a causa já saiu |
| 0x0104 | Tempo de watchdog | RW | ms · 0 = desligado | Se o MP2026 passar esse tempo sem receber nenhum quadro válido do mestre, ele desliga a operação (O = 0). Padrão 1000 ms |

## Estado · 0x0200

| Endereço | Nome | Acesso | Unidade / faixa | Descrição |
|---|---|---|---|---|
| 0x0200 | Palavra de estado | R | bits | bit0 pronto · bit1 vibrando · bit2 desacelerando · bit3 alarme ativo · bit4 watchdog expirou · bit5 sensor em comunicação · bit6 SP atingido · bit7 nível mínimo atingido · bit8 nível máximo atingido |
| 0x0201 | Velocidade atual | R | 0–100 % | Velocidade aplicada no momento (S ou T) |
| 0x0202 | Corrente de saída | R | mA | RMS na bobina |
| 0x0203 | Tensão de saída | R | 0,1 V | RMS |
| 0x0204 | Frequência de vibração | R | Hz | |
| 0x0205 | Temperatura do módulo | R | 0,1 °C · S16 | Dissipador / estágio de potência |
| 0x0206 | Código de alarme | R | código | Ver tabela de alarmes |
| 0x0207 | Erros de comunicação | R | contador | Quadros com CRC inválido desde a energização |
| 0x0208 | Temperatura do vibrador | R | 0,1 °C · S16 | Sensor na bobina do acionamento |
| 0x0209 | Potência do vibrador | R | W | Potência ativa entregue à bobina |

## Receita · 0x0300 (salva em memória não volátil)

| Endereço | Nome | Acesso | Unidade / faixa | Descrição |
|---|---|---|---|---|
| 0x0300 | Modo de operação (M) | RW | 0–1 | 0 = BATCH · 1 = AUTO |
| 0x0301 | Tamanho da peça (E) | RW | 0–2 | 0 = grande · 1 = pequena · 2 = especial |
| 0x0302 | Velocidade (S) | RW | 0–100 % | Velocidade principal da calha |
| 0x0303 | Desaceleração (T) | RW | 0–100 % | Velocidade usada na desaceleração |
| 0x0304 | N.Parts (U) | RW | U16 | Quanto falta para o SP quando a desaceleração começa. Ex.: SP = 100, U = 2 → desacelera em 98 |
| 0x0305 | Tempo do dumper (V) | RW | 0,1 s | Tempo de atuação do dumper |
| 0x0306 | Tempo do automático (P) | RW | U16 | Espera antes de voltar a contar no modo AUTO |
| 0x0307 | Número de amostras (N) | RW | U16 | Repetições do lote no modo BATCH |

## Processo · 0x0400

| Endereço | Nome | Acesso | Unidade / faixa | Descrição |
|---|---|---|---|---|
| 0x0400–0x0401 | PV · valor atual | R | U32 | No dosador, peso atual (g) |
| 0x0402–0x0403 | SP · valor alvo | RW | U32 | Valor alvo (g) |
| 0x0404–0x0405 | CNTBATCH | RW | U32 | Amostras contadas no lote |
| 0x0406 | Presença do recipiente | R | 0–1 | 1 = recipiente presente |
| 0x0407 | Nível do silo | R | 0,1 % (0–1000) | Entrada analógica 0–10 V: nível contínuo, 0 V = 0 % e 10 V = 100 %. Com duas chaves PNP: 0 = abaixo do mínimo · 500 = entre mínimo e máximo · 1000 = no máximo; o estado de cada chave está nos bits 7 e 8 de 0x0200 |

## Sensor de nível do silo

O MP2026 aceita dois tipos de sensor de nível, escolhidos na configuração:

- **Contínuo, 0–10 V** (laser, radar ou ultrassom com saída analógica): 0x0407 dá o nível em 0,1 %.
- **Duas chaves PNP 24 Vcc** (nível mínimo e máximo): os bits 7 e 8 de 0x0200 dão o estado de cada chave, e 0x0407 resume em 0, 500 ou 1000.

Nos dois casos, abaixo do nível mínimo o MP2026 termina a dose em andamento e bloqueia a próxima.

## Alarmes (0x0206)

| Código | Alarme | Efeito |
|---|---|---|
| 0 | Nenhum | |
| 1 | Sobrecorrente | Desliga e bloqueia |
| 2 | Sobretemperatura do módulo | Desliga e bloqueia |
| 3 | Watchdog | O = 0 |
| 4 | Subtensão | Desliga |
| 5 | Bobina aberta | Desliga e bloqueia |
| 6 | Sobretemperatura do vibrador | Desliga e bloqueia |

## Exceções Modbus

| Código | Significado |
|---|---|
| 01 | Função não suportada |
| 02 | Endereço inválido |
| 03 | Valor fora da faixa |
| 04 | Falha no escravo |

## Uso no ciclo

1. **Partida:** ler 0x0000–0x0004 (confirmar ID 0x2026) e 0x0200.
2. **Receita:** FC16 em 0x0300–0x0307 (M, E, S, T, U, V, P, N) e SP em 0x0402–0x0403.
3. **Ligar:** O = 1 (FC06 em 0x0100). O MP2026 vibra em S e passa para T quando faltar U para o SP.
4. **Durante a operação:** ler 0x0200–0x0209 e 0x0400–0x0407 em intervalo menor que o watchdog. Essas leituras também alimentam o watchdog. O simulador lê a cada 200 ms.
5. **No SP:** o MP2026 desliga a vibração, faz o double check e conta a amostra em CNTBATCH.

### Exemplo de quadro

Ligar a operação no endereço 2 (FC06, registrador 0x0100 = 1):

```
TX  02 06 01 00 00 01 49 C5
RX  02 06 01 00 00 01 49 C5   (eco)
```
