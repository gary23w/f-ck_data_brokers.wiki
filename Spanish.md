# Cómo solicitar que dejen de usar tus datos

[Guías en otros idiomas](https://github.com/gary23w/f-ck_data_brokers/wiki/Language-guides) · [Documentación completa en inglés](https://github.com/gary23w/f-ck_data_brokers#use-it-without-ai)

Busca primero una ficha con tus datos o un mensaje comercial que identifique a la empresa. Comprueba en su sitio oficial cómo ejercer tus derechos. Si solo necesitas una carta breve, puedes adaptar este texto.

> Solicito que dejen de utilizar mis datos para publicidad y de facilitarlos a terceros con ese fin. Pueden localizar mi ficha mediante [enlace a la ficha o correo que ya conocen]. Quiero conservar mi cuenta. Confirmen qué medidas han tomado y si la ficha sigue siendo visible para sus clientes.

## Consultar la lista desde tu equipo

1. [Descarga el proyecto](https://github.com/gary23w/f-ck_data_brokers/archive/refs/heads/main.zip) y descomprime el archivo. Abre una terminal en la carpeta que contiene `fuck_data_brokers.py`. Necesitas Python 3.8 o posterior. En algunos equipos el comando es `python3`.
2. Ejecuta `python fuck_data_brokers.py setup`. Introduce tu nombre y correo. Elige tu lugar de residencia. España y los países de América Latina tienen opciones diferentes. Si tu país no figura en la lista, **Anywhere else** utiliza la política de privacidad de cada empresa.
3. Ejecuta `python fuck_data_brokers.py brokers` y después `python fuck_data_brokers.py find "Nombre"`. Sustituye `Nombre` por la empresa que quieras consultar. Comprueba que opera donde vives. Fuera de China continental, Hong Kong, Macao y Taiwán la lista puede incluir empresas sin datos de cobertura local.
4. Para preparar el borrador de correo usa `python fuck_data_brokers.py letters --match "Nombre completo"`. Si la empresa solo ofrece un formulario, usa `python fuck_data_brokers.py forms --match "Nombre completo"`. Revisa todos los resultados antes de enviar nada. El filtro busca coincidencias parciales.

Este es un manual en español. La interfaz de la terminal y los borradores automáticos pueden estar en inglés. Los formularios se envían manualmente. Cuando envíes una solicitud con referencia, anótala con `python fuck_data_brokers.py sent REF`, sustituyendo `REF` por el código del borrador.

Guarda el justificante y distingue entre dejar de recibir publicidad, ocultar una ficha y eliminar los datos. Evita enviar documentos de identidad o códigos de acceso por correo. Si [informas de un error](https://github.com/gary23w/f-ck_data_brokers/issues), utiliza ejemplos ficticios.
