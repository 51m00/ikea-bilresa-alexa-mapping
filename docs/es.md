# IKEA BILRESA – Mapeo para Amazon Alexa

[English / README](../README.md)

El 29 de diciembre de 2026 se probó un mando IKEA BILRESA con rueda, vinculado a Alexa mediante Matter. Alexa mostraba diez entradas numeradas de mando a distancia; nueve se identificaron mediante pruebas físicas.

| Grupo seleccionado (LED) | Pulsación central | Sentido horario (arriba) | Sentido antihorario (abajo) |
| --- | ---: | ---: | ---: |
| 1 | 7 | 5 | 6 |
| 2 | 9 | 1 | 4 |
| 3 | 3 | 10 | 2 |

Los números corresponden a los nombres ordinales que asigna Alexa, no a los identificadores de endpoints Matter. No se identificó la función de la octava entrada. No la elimines basándote en esta guía.

## Configurar rutinas de Alexa

Vincula el mando mediante Matter según las instrucciones de IKEA. Selecciona un grupo y comprueba su LED. En Alexa abre Más → Rutinas → + y selecciona la entrada numerada correspondiente como activador de hogar inteligente. Si está disponible, elige un evento de botón con pulsación simple. Usa temporalmente una acción inocua, como que Alexa diga el número. Pulsa el centro una vez o gira la rueda una sola muesca. Espera y repite para confirmar. Cambia el nombre de las entradas y asigna la acción deseada.

Ejemplo confirmado en Alexa en italiano: 3.er mando → «Pulsante Sinistra» (botón izquierdo) → «Pressione singola» (pulsación simple), correspondiente al centro del grupo 3. No se anotaron las etiquetas exactas de los otros ocho submenús. No se comprobaron las pulsaciones largas, dobles ni la regulación continua.

Se probó un solo mando y una configuración de Alexa. El orden puede variar según la instalación, una nueva vinculación, el firmware o la versión de la app (no registrados). Comprueba tu propio mapeo. Proyecto independiente, no afiliado a IKEA ni Amazon. Comunica diferencias mediante issues sin códigos de vinculación, números de serie ni datos personales.

[GitHub Issues](https://github.com/51m00/ikea-bilresa-alexa-mapping/issues) · [IKEA manual](https://www.ikea.com/it/it/manuals/bilresa-telecomando-bianco-smart-rotella-di-scorrimento__AA-2668729-2-2.pdf) · [Amazon Alexa routines](https://digprjsurvey.amazon.com/csad/help/node/G2PYLKJN3XVZ55EQ)
