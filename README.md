<p><img src="logo_sanick.png" alt="Sanick equipamentos de precisão" width="180"></p>

# Simulador do dosador Rotoline

Simulador de operação do dosador gravimétrico Rotoline com calha vibratória Sanick e controlador MP2026: modelo 3D, receita, ciclo de dosagem e registro dos quadros Modbus RTU.

**Acesso:** [sanickequipamentos.github.io/dosador](https://sanickequipamentos.github.io/dosador/). A página pede senha. O conteúdo do simulador fica criptografado (AES-256-GCM, chave derivada da senha por PBKDF2) e só é montado no navegador depois da senha correta.

## Modos de uso

- **Simulação** (padrão): o ciclo roda só no navegador, com vazão estimada e quadros Modbus mostrados no registro. Nada é enviado para fora.
- **Equipamento (USB)**: conecta ao MP2026 real por um conversor USB-RS485 (Modbus RTU, padrão endereço 2, 57600 8N1). Funciona no **Chrome ou Edge do computador** (Web Serial); não funciona no Firefox, no Safari nem no celular.
  1. Ligue o conversor no computador e nos bornes A/B do MP2026.
  2. Escolha **Equipamento (USB)**, confira endereço e baud rate e clique em **Conectar**. O navegador pede para escolher a porta.
  3. O simulador confere a identificação (0x2026), lê a receita gravada e passa a ler estado e processo a cada 200 ms.
  4. **Enviar receita** grava 0x0300–0x0307 e o SP; **Ligar** pede confirmação antes de escrever O = 1.
  - Ao desconectar ou fechar a página, o watchdog do MP2026 (0x0104, padrão 1000 ms) desliga a operação.

Os registradores usados estão em [MODBUS.md](MODBUS.md).

## Base dos valores

- Vazões estimadas da calha LINEAR2026 150 × 60 × 510 mm a 56 Hz, com pó polímero, a partir de ensaio em bancada escalado pela área da seção. A curva definitiva será medida na calha final.
- Abaixo de 10 % de velocidade não há dado; o simulador reduz a vazão linearmente até zero.

Sanick Equipamentos de Precisão · Chapecó (SC) · [www.sanick.com.br](https://www.sanick.com.br)
