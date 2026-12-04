## Andenes AC3 (v6, 3-dic-2026)

Layout de OSMTracker para el mapatón de andenes y aceras de AC3 con la Secretaría Distrital de Movilidad (Bogotá). Cada botón deja un punto en el GPX con su nombre. Después del evento se exporta el GPX y, en JOSM, se pasa a OSM con la etiqueta sugerida. Los temporales no van a OSM: se pasan a uMap.

**Organización:** el menú principal tiene lo que se levanta con OSMTracker. Lo que se hace con StreetComplete (superficie, cruces y semáforos, bordillos y vados, iluminación, bancas) está en el submenú «Respaldo StreetComplete»: se usa solo si falla la app o OSM.

La columna «Var.» es el número de la variable en el documento de la DIM.

| Pantalla | Var. | Botones | Etiqueta OSM sugerida |
|---|---|---|---|
| Obstáculos fijos | 6 | Bolardo, Árbol, Poste, Armario, Hidrante, Caneca, Pozo o tapa, Matera, Banca, Kiosco | barrier=bollard, natural=tree, ver «Postes», man_made=street_cabinet, emergency=fire_hydrant, amenity=waste_basket, man_made=manhole, barrier=planter, amenity=bench, shop=kiosk. Cada objeto en su posición real; solo va sobre el footway si está en la línea de paso (p. ej. bolardos). Si está al borde y angosta el paso: nodo en el footway con maxwidth:physical |
| Obstáculos temporales | 7 | Aviso, Basuras, Hueco, Carro, Moto, Vendedor, Escombros, Obra | No van a OSM: capa temática en uMap |
| Peldaños y bordillos | 9, 18-19 | Peldaño sube/baja, Escalera, Bordillo alto/rebajado/a nivel | Peldaño suelto: nodo barrier=step + height (respaldado en el foro, hilo 150951); escalera: highway=steps + step_count; barrier=kerb + kerb=raised/lowered/flush |
| Ancho y cubierta | 4 | Ancho <0.9, 0.9-1.2, 1.2-1.6, 1.6+; Estrechamiento, Cambia ancho, Fin de acera, Sin acera; Soportal, Marquesina, Fin cubierta | width = ancho libre mínimo del tramo, como número (el valor medido se dicta por voz o texto; por encima de 1,6 se estima con pasos y va en est_width). Solo se corta el tramo cuando cruza 0,9, 1,2 o 1,6. Estrechamiento: maxwidth:physical en un nodo; sidewalk=no en la vía. Soportal: covered=arcade en el tramo; marquesina: covered=yes; se corta el tramo al inicio y al fin de la cubierta |
| Pendientes | 3, 8 | Rampa peatonal %, Rampa vehicular %, Descanso, Pendiente a lo largo %, Pendiente transversal % (el valor se registra con nota de voz o de texto) | incline=% / incline:across=%; descanso incline=0% |
| Podotáctil | 11 | Guía inicio/fin, Alerta en esquina, Mal puesta, Dañada, Esquina sin táctil | tactile_paving=yes/no/incorrect: en el tramo (guía) o en el nodo del bordillo o cruce (alerta) |
| Cruces y semáforos | 13, 15-19 | Cebra, Sin marcar, Semáforo peatonal, Sonoro/sin sonido, Con botón, Vado rebajado/a ras, Sin vado, Isla, Pompeyano, Cruce desfasado | crossing=*, crossing:markings=zebra, traffic_signals:sound=yes/no, button_operated=yes, barrier=kerb + kerb=*, crossing:island=yes, traffic_calming=table |
| Señales | 15 | Submenús de ciclorruta (SRC, SPC, SIC) + Pare, Ceda, Semáforo ciclista, Prohibido motos, Dañada, Otra | traffic_sign=CO:<código> (guía de la wiki de OSM Colombia) |
| Paraderos | 14, 20 | Paradero SITP, Estación TM, Tabla de rutas, Braille sí/no, Inicio vueltas | highway=bus_stop + public_transport=platform; tactile_writing:braille=yes/no (+ :es). Dar 2 vueltas a la señal para ubicarla con la traza |
| Superficie | 5 | Concreto, Losetas, Adoquín, Asfalto, Tierra, Mal estado | surface=concrete / concrete:plates / paving_stones / asphalt / ground; smoothness=bad |
| Postes y luz | 6, 12 | Poste energía, + lámpara, telecom, Lámpara sola, Con señal, Varios usos | power=pole o man_made=utility_pole + utility=*; highway=street_lamp; un solo nodo con todas las etiquetas |

**Íconos:** [Temaki](https://github.com/rapideditor/temaki) y [Maki](https://github.com/mapbox/maki), los de iD (CC0), en blanco. Las señales son de Wikimedia Commons («Colombia road sign …», dominio público). SIC-01 y SIC-02 no están en Commons y llevan ícono de texto.

**Idiomas:** español (es.xml) e inglés (en.xml), con los mismos íconos. Íconos de 256 px optimizados: unos 170 KB en total.

**Ojo con SIC-04 y SIC-05:** Wikimedia Commons, que cita el Manual de Señalización Vial, tiene SIC-04 = inicio de ciclorruta y SIC-05 = fin. La guía de la wiki de OSM Colombia los tiene al revés. El layout sigue a Commons; falta confirmarlo en el manual y corregir la wiki si hace falta.
