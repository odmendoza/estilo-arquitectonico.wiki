Sólo recientemente estas arquitecturas que los conocedores llaman SOA han recibido
tratamiento intensivo en el campo de exploración de los estilos. Al mismo tiempo se percibe una
tendencia a promoverlas de un sub-estilo propio de las configuraciones distribuidas que antes
eran a un estilo en plenitud. Esta promoción ocurre al compás de las predicciones convergentes
de Giga o de Gartner que (después de un par de años de titubeo y consolidación) las visualizan
en sus pronósticos y cuadrantes mágicos como la tendencia que habrá de ser dominante en la
primera década del nuevo milenio. Ahora bien, este predominio no se funda en la idea de
servicios en general, comunicados de cualquier manera, sino que más específicamente va de la
mano de la expansión de los Web services basados en XML, en los cuales los formatos de
intercambio se basan en XML 1.0 Namespaces y el protocolo de elección es SOAP. SOAP
significa un formato de mensajes que es XML, comunicado sobre un transporte que por defecto
es HTTP, pero que puede ser también HTTPs, SMTP, FTP, IIOP, MQ o casi cualquier otro, o
puede incluir prestaciones sofisticadas de última generación como WS-Routing, WS-Attachment,
WS-Referral, etcétera.

Alrededor de los Web services, que dominan el campo de un estilo SOA más amplio que podría
incluir otras opciones, se han generado las controversias que usualmente acompañan a toda
idea exitosa. Al principio hasta resultaba difícil encontrar una definición aceptable y consensuada
que no fuera una fórmula optimista de mercadotecnia. El grupo de tareas de W3C, por ejemplo,
demoró un año y medio en ofrecer la primera definición canónica apta para consumo
arquitectónico, que no viene mal reproducir aquí:

Un Web service es un sistema de software diseñado para soportar interacción máquina-amáquina sobre una red. Posee una interfaz descripta en un formato procesable por máquina
(específicamente WSDL). Otros sistemas interactúan con el Web service de una manera
prescripta por su descripción utilizando mensajes SOAP, típicamente transportados usando
HTTP con una serialización en XML en conjunción con otros estándares relacionados a la Web