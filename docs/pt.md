# IKEA BILRESA – Mapeamento para Amazon Alexa

[English / README](../README.md)

Em 29 de dezembro de 2026 foi testado um controle remoto IKEA BILRESA com roda de rolagem, emparelhado com Alexa via Matter. Alexa apresentou dez entradas numeradas; nove foram identificadas por testes físicos.

| Grupo selecionado (LED) | Pressão central | Sentido horário (cima) | Sentido anti-horário (baixo) |
| --- | ---: | ---: | ---: |
| 1 | 7 | 5 | 6 |
| 2 | 9 | 1 | 4 |
| 3 | 3 | 10 | 2 |

Os números correspondem aos nomes ordinais atribuídos pela Alexa, não aos IDs de endpoints Matter. Nenhuma função foi identificada para a oitava entrada. Não a exclua com base neste guia.

## Configurar rotinas Alexa

Emparelhe o controle via Matter seguindo as instruções IKEA. Selecione um grupo e confira o LED. No aplicativo Alexa, abra Mais → Rotinas → + e escolha a entrada de casa inteligente numerada como acionador. Se disponível, selecione um evento de botão com pressão simples. Use temporariamente uma ação inofensiva, como a Alexa falar o número. Pressione o centro uma vez ou gire a roda apenas um passo. Aguarde e repita para confirmar. Renomeie as entradas e atribua a ação desejada.

Exemplo confirmado na interface italiana: 3º controle → «Pulsante Sinistra» (botão esquerdo) → «Pressione singola» (pressão simples), correspondente ao centro do grupo 3. Os rótulos exatos dos outros oito submenus não foram anotados. Pressão longa, dupla e ajuste contínuo não foram testados.

Foi testado apenas um controle e uma configuração Alexa. A ordem pode variar com a instalação, novo emparelhamento, firmware ou versão do aplicativo (não registrados). Valide seu próprio mapeamento. Projeto independente, sem vínculo com IKEA ou Amazon. Informe divergências nas issues sem códigos de emparelhamento, números de série ou dados pessoais.

[GitHub Issues](https://github.com/51m00/ikea-bilresa-alexa-mapping/issues) · [IKEA manual](https://www.ikea.com/it/it/manuals/bilresa-telecomando-bianco-smart-rotella-di-scorrimento__AA-2668729-2-2.pdf) · [Amazon Alexa routines](https://digprjsurvey.amazon.com/csad/help/node/G2PYLKJN3XVZ55EQ)
