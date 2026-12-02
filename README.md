# Captura de equipamento — LeandroJumper

Versões publicadas da captura de equipamento. Os programas baixam as atualizações daqui pelo botão **Procurar atualização**.

- **CapturaEquipamento.exe**: o programa que fica no computador onde está ligado o equipamento de bancada (fonte, multímetro ou câmera térmica). Com o programa do fabricante aberto, ele grava a conversa USB entre os dois para a LeandroJumper levar esse equipamento para a plataforma.
  - Só grava o aparelho escolhido pela equipe, e só enquanto a gravação está ligada (o ícone perto do relógio fica vermelho).
  - Teclado e mouse nunca são gravados.
  - Não manda nada para o aparelho e não mexe no programa do fabricante.
  - Usa o USBPcap (o capturador do Wireshark), que vai dentro do programa. Na instalação o Windows pede administrador uma vez, e pode ser preciso reiniciar o computador.
  - Para desligar: botão direito no ícone → Desligar.
- **CapturaServidor.exe**: o programa da LeandroJumper que recebe as gravações.
- `servidor.json`: o endereço atual do servidor, atualizado sozinho.

Baixe na seção **Releases**, à direita.

## Componentes de terceiros

- [USBPcap](https://github.com/desowin/usbpcap) 1.5.4.0, instalador oficial sem alterações: driver sob BSD-2-Clause, USBPcapCMD sob GPL-2.0 (código-fonte no link).
- [cloudflared](https://github.com/cloudflare/cloudflared), sob Apache-2.0, dentro do servidor.
