

# AIcodingassistant

AIcodingassistant es una aplicación Flutter de código abierto que utiliza el modelo ChatGPT 3.5-turbo de OpenAI para ayudar a los desarrolladores. La aplicación está diseñada como una app web, pero puede editarse fácilmente para convertirse en una app móvil o de escritorio. Cuenta con un diseño elegante de una sola página, animaciones fluidas y un fondo de color degradado en movimiento constante.

## Características

La aplicación AIcodingassistant cuenta con las siguientes características:

- Asistencia en código con IA utilizando el modelo ChatGPT 3.5-turbo de OpenAI
- Botón para cambiar entre modo oscuro/claro en la esquina superior derecha
- Animaciones de transición fluidas
- Fondo con colores degradados en movimiento constante

## Uso

Al abrir la aplicación, se mostrará una sola página con un cuadro de entrada en el centro de la pantalla. Los usuarios pueden ingresar fragmentos de código o preguntas relacionadas con la programación en este cuadro. En la esquina superior derecha de la página, hay un botón para cambiar entre el modo oscuro y el modo claro.

En el centro inferior de la página, hay un botón etiquetado como "AI." Al hacer clic en este botón, cambiará su etiqueta a "X" y enviará una solicitud a la API para obtener asistencia para el código o la pregunta ingresada. Una vez enviada la solicitud, el cuadro de entrada se reemplazará por un cuadro de salida que mostrará la respuesta de la IA.

    1 - Clona este repositorio usando el comando `git clone https://github.com/akintunca/aicodingassistant`
    2 - Ingresa al repositorio clonado usando `cd aicodingassistant`
    3 - Instala los paquetes requeridos usando `flutter pub get`
    4 - Agrega tu propia clave API de OpenAI al siguiente archivo `...\lib\gpt-3.5-turbo\api_key.dart`
    5 - Ejecuta la aplicación usando `flutter run`

## Tecnologías Utilizadas

La aplicación AIcodingassistant utiliza las siguientes tecnologías:

- Framework Flutter
- API del modelo ChatGPT 3.5-turbo de OpenAI
- Paquete GetX para la gestión de estado
- Paquete Http para realizar solicitudes HTTP
- Paquete Shared_preference para almacenar preferencias de usuario
- Paquete Shimmer para animaciones de carga
- Paquete url_launcher para redirigir a un enlace

## Capturas de Pantalla

![screenshot1](https://github.com/akintunca/aicodingassistant/blob/master/preview/screenshot1.png)

![screenshot2](https://github.com/akintunca/aicodingassistant/blob/master/preview/screenshot2.png)

![screenshot3](https://github.com/akintunca/aicodingassistant/blob/master/preview/screenshot3.png)

![screenshot4](https://github.com/akintunca/aicodingassistant/blob/master/preview/screenshot4.png)

## Video de Demostración

[![AIcodingassistant](https://i9.ytimg.com/vi_webp/0CvcN3GK2N8/mq2.webp?sqp=CMTuy6EG-oaymwEmCMACELQB8quKqQMa8AEB-AH-CYAC0AWKAgwIABABGHIgRShnMA8=&rs=AOn4CLCbUhsb7WD3DkJ-bGRwXVXnOCYPDA)](https://youtu.be/0CvcN3GK2N8 "AIcodingassistant")

## Contribuir

¡Las contribuciones son siempre bienvenidas! Si tienes alguna sugerencia o encuentras un error, por favor envía un issue o un pull request.

## Licencia

Este proyecto está licenciado bajo la Licencia MIT - consulta el archivo LICENSE para más detalles.
