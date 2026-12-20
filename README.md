# Disputa en el desierto de Atacama entre Bolivia y Chile (1818-1879)

Límites reclamados por Bolivia y por Chile en el desierto de Atacama, los paralelos de los tratados de 1866 y 1874 y la zona de beneficios mutuos.

Todo en WGS 84 (EPSG:4326), coordenadas en orden longitud, latitud. Cada entidad está en GeoJSON y en shapefile, sola y dentro de la colección de su categoría; `kml/` trae el KML completo, con sus carpetas y estilos.

![Mapa de comprobación](comprobaciones/mapa.png)

## Trazados (líneas reclamadas por cada parte)

Colección: `geojson/atacama_trazados.geojson` y `shp/atacama_trazados.*`.

| Archivo (`geojson/trazados/` y `shp/trazados/`) | Entidad | Grupo | Medida |
| --- | --- | --- | --- |
| `paralelo_23_reclamado_por_manuel_bulnes_en_1842_bahia_de_mejillones` | Paralelo 23° (reclamado por Manuel Bulnes en 1842) bahía de Mejillones | Disputa de Atacama entre Bolivia y Chile (1818-1879) | 383 km |
| `reclamado_por_bolivia_como_limite_original_uti_possidetis` | Reclamado por Bolivia como límite original uti possidetis | Disputa de Atacama entre Bolivia y Chile (1818-1879) | 255 km |
| `reclamado_por_chile_como_limite_original_uti_possidetis_en_la_desemboc` | Reclamado por Chile como límite original uti possidetis en la desembocadura del río Loa | Disputa de Atacama entre Bolivia y Chile (1818-1879) | 816 km |
| `paralelo_25` | Paralelo 25 | Disputa de Atacama entre Bolivia y Chile (1818-1879) | 184 km |

## Límites (laudo, revisiones y frontera acordada)

Colección: `geojson/atacama_limites.geojson` y `shp/atacama_limites.*`.

| Archivo (`geojson/limites/` y `shp/limites/`) | Entidad | Grupo | Medida |
| --- | --- | --- | --- |
| `paralelo_24_limite_tratado_de_1866_y_1874` | Paralelo 24° (límite Tratado de 1866 y 1874) | Disputa de Atacama entre Bolivia y Chile (1818-1879) | 412 km |

## Zonas (áreas entre las líneas)

Colección: `geojson/atacama_zonas.geojson` y `shp/atacama_zonas.*`.

| Archivo (`geojson/zonas/` y `shp/zonas/`) | Entidad | Grupo | Medida |
| --- | --- | --- | --- |
| `zona_de_beneficios_mutuos_establecida_en_1866` | Zona de beneficios mutuos establecida en 1866 | Disputa de Atacama entre Bolivia y Chile (1818-1879) | 60.397 km² |

Las medidas son geodésicas sobre el elipsoide WGS 84 y se calculan de las geometrías de este repositorio; miden estos contornos, no son cifras oficiales.

## Fuentes y método

- `kml/atacama.kml` es el KML original del autor, tal como lo trazó; no se ajustó al relieve ni a otra base cartográfica.
- GeoJSON y shapefile se exportan de ese KML sin modificar la geometría; los puntos (lugares, hitos) quedan solo en el KML.

Las geometrías son una reconstrucción cartográfica y no tienen valor oficial.

## Regenerar

`scripts/armar_repo_conflicto.py` lee el KML y escribe todo lo demás, comprobando que cada shapefile se lea de vuelta igual. Sus rutas apuntan a la carpeta de trabajo original.

## Licencia

Apache 2.0.
