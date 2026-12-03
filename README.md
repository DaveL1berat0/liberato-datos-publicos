# liberato-datos-publicos

Solo datos públicos (sin código) que lee el backend de liberatocommunity.com:

- `agent_geo.json`: contexto de geopolítica, petróleo y catalizador (rutinas en la nube).
- `brief_out.json`: brief institucional de NQ generado por Claude.

Rama `geo-feed`. El backend lee `https://raw.githubusercontent.com/DaveL1berat0/liberato-datos-publicos/geo-feed/<archivo>` cada 5 min.
Aquí no se guarda nada privado: ni claves, ni datos de usuarios, ni código.
