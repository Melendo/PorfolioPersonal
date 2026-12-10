Muy buenas al que haya acabado de alguna forma por aquí.

La verdad que llevo un rato que me apetecía hacer una recapitulación de todos los diferentes homeservers que he ido teniendo a lo largo del tiempo. Las mejoras que he ido metiéndoles no han sido solo a nivel de hardware, si no que con la experiencia que he ido ganando también ha mejorado la forma en la que los he ido manteniendo y gestionado. Por ello por aquí voy a ir uno por uno desglosando como los monté y cosas interesantes que he ido aprendiendo de cada uno.

# Mi primer HomeServer
Mi primer HomeServer surgió poco después de que mis compañeros de la asociación vecina de la Facultad de Informática (LibreLab UCM) me introdujeran al pequeño nicho de los sistemas Linux. Tras una maravillosa charla sobre como montar tu propio servidor decidí aprovechar el pisapapeles de mi primer portatil, y con un USB prestado le flashe un Debian. Esto fue alrededor de 2023 si no recuerdo mal.

![portatil HP](/resources/portatilHP.webp)

Lo gracioso de este servidor es que lo instale con interfaz gráfica por que si no ¿Como lo iba a controlar?. Si soy sincero no recuerdo absolútamente ningún uso que le di más que montarlo y dejarlo preparado. Seguía siendo un pisapapeles pero ahora con un Debian muy chulo dentro. Lo único que recuerdo que era una ventaja de este servidor es que al tener la batería del portatil me funcionaba como un UPS integrado sin tener que gastarme dinero.

# De x86 a ARM
Con el grán éxito y uso que le di a mi servidor decidí dar el siguiente paso, y esta vez gastarme algo de dinero en el proceso. De ver videos de algunos creadores como NetworkChuck, me surgió la necesidad de tener una RaspBerry Pi ya que al final de cuentas en mi cabeza era un ordenador potente, con poco gasto de luz y casi sin ninguna desventaja (o eso pensaba). 

Un día bicheando en Wallapop surgió una oferta de dudosa procedencia para comprar una Raspberry pi 4. Un vendedor sin reseñas, ni foto de perfil y con dos anuncios publicados:
- Pack de 5 móviles (seguramente robados)
- Raspberry pi 4 de 8GB de ram **(por 40€!)**

Obviamente el trato era solamente en efectivo y en mitad de Carabanchell así que sin ningún miedo me tire de cabeza y al final no fue ***del todo*** una estafa. Digo del todo por que la raspberry era de 4GB de RAM pero no lo pude reclamar por que al día siguiente Wallapop le cerró la cuenta al vendedor (ninguna sorpesa ahí). Pero bueno al menos me regaló un cable USB-C para la alimentación...

![Raspberry Pi 4](/resources/raspi.webp)

Lo que yo no sabía es la de problemas y dolores de cabeza que me iba a dar este cacharro, ignorando el hecho que no sabía que ARM era una arquitectura que en nada es compatible con x86. Mi primer problema que tenía es que no conseguía encenderla y conectarme por SSH (además no tenía un adaptador microHDMI). Después de varias semanas intentando cualquier cosa me di cuenta que todo este tiempo había sido que el cable que me dío el vendedor, que estaba roto. Al final me acabé comprando uno oficial como castigo jajaja. De ahí en adelante la experiencia fue muy buena y empecé a meterle mucha caña hasta que ya se me empezo a quedar corta especialmente para mi Trabajo de Fin de Grado.

# El ordenador del hermano de mi amigo

Este fue el mayor de los saltos hasta el momento, incluyendo en la factura de la luz. Este cacharro lo rescaté de casa de un amigo el cual ya no utilizaban por que "ya era muy antiguo". Si que es verdad que no me vino completo pero juntando esto con algúnas piezas que no recuerdo de donde salieron acabé con las siguientes especificaciones:

- **Procesador:** Intel Core i5-3570K (4 núcleos, hasta 3.80 GHz)
- **Memoria RAM:** 24 GB DDR3
- **Tarjeta gráfica:** NVIDIA GeForce GTX 660 
- **Almacenamiento:**
    - SSD de 256 GB (Kingston) para el sistema operativo
    - HDD de 2 TB para almacenamiento

A este coleguí le instalé un Debian 13 y fui poco a poco llenándolo. El salto más grande en números fue el de la memoria RAM, pero donde yo más note la mejora fue pasar de la memoria de la Raspberry (tarjeta SD) a un SSD el cual iba volando. 

![Torre de mi amigo](/resources/torreMoto.webp)

Con este hardware y para el uso que le iba a poder dar la verdad que tenía de sobra. Donde más margen de mejora había era ya en el propio Sistema Operativo y la forma en la que estaba montando mis aplicaciones. Gestionar los servicios y contenedores manualmente se acabo volviendo algo tedioso.

# Mi HomeServer actual 

Finalmente llegamos al hierro que utilizo día a día para mantener mis proyectos y tonterías. La verdad que este servidor lo acabé montando por que se juntaron una serie de acontecimientos que me lo hicieron extremadamente barato (especialmente hoy en día). El primer evento fue de un conocido, al cual un día le dejo de funcionar su torre. En vez de arreglarla ya de paso se compró una completamente nueva. Como buen carroñero me llevé las sobras y juntando eso con un buen anuncio de Wallapop de una caja Phanteks guapísima a 20€ fue la señal que necesitaba. Gastándome un total de ~30€ esto son las especificaciones finales:

- **Procesador:** Intel Core i7-8700 (12 nucleos, hasta 3.20 GHz)
- **Memoria RAM:** 24GB DDR4
- **Tarjeta Gráfica:** NVIDIA Geforce GTX 1050 Ti
- **Almacenamiento:**
    - SSD de 256 GB (Kingston) para el sistema operativo
    - 2 x HDD de 2 TB para almacenamiento

Ya con este servidor y aprovechando que estoy trabajando como DevOps deicidí dar el siguiente paso e instalarle un Proxmox para gestionar mis aplicaciones de forma más profesional y controlada. Por ahora de las mejores decisiones que he podido tomar ya que todo es mucho más sencillo y visual. 

![HomeServer](/resources/homeServer.webp)

![HomeServer abierto](/resources/homeServerAbierto.webp)

A ver cual será la siguiente mejora...