# Cerebro IA — grafo público saneado

Visualización interactiva (Graphify 0.9.129) del conocimiento **general** de e-commerce y del material técnico del Cerebro IA.

Solo se incluyen nodos de conocimiento general, como fuentes públicas (Shopify, GA4, OWASP, LFPC y LFPDPPP), módulos de e-commerce y temario. **No contiene** datos privados del negocio: costos, proveedores, clientes, casos, memorias, conversaciones, contactos ni rutas internas. Los identificadores son hashes y no hay extractos ni explicaciones.

Se genera con `python scripts/cerebro.py exportar-publico` desde el repositorio privado, que además audita los archivos antes de publicarlos.
