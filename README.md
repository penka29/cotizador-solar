# Dimensionador Solar Fotovoltaico — Perú

Herramienta web de una sola página (sin dependencias, sin servidor) para pre-dimensionar:

1. **On-Grid** (ahorro de recibo): autoconsumo vs. excedentes, retorno, TIR, VAN, costo de la energía solar y sensibilidad.
2. **Off-Grid / Litio 48 V**: comparación contra grupo electrógeno.
3. **Bombeo solar agrícola**: comparación contra motobomba diésel.

Incluye propuesta imprimible en PDF (A4), mensaje calificado a WhatsApp/correo y supuestos editables.

## Parámetros de URL

| Parámetro | Ejemplo | Efecto |
| --- | --- | --- |
| `c` | `?c=panelsolar` | Marca preconfigurada (`panelsolar`, `astrosolar`, `solarix`) |
| `empresa`, `ciudad`, `wa`, `mail` | `?empresa=Solares%20SAC&wa=51999888777` | Marca personalizada |
| `precios=0` | `&precios=0` | Oculta el rango de inversión |
| `capex` | `&capex=3300` | Precio propio de la empresa en S/ por kWp |
| `w` | `&w=620` | Potencia del panel (Wp) que vende la empresa |
| `color` | `&color=0b7a3b` | Color de marca (hex sin `#`) |
| `tab` | `&tab=pump` | Abre directo `off` (litio) o `pump` (bombeo) |
| `tema=oscuro` | `&tema=oscuro` | Tema oscuro |
| `demo=0` | `&demo=0` | Oculta el pie «Demostración preparada para…» |
| `admin=1` | `?admin=1` | Panel privado generador de enlaces |

## Alcance

Resultados **preliminares y referenciales**. Radiación: valores zonales del Atlas de Energía Solar del Perú (SENAMHI–MINEM). Tarifas, costos y perfil estacional son supuestos editables que deben confirmarse con el recibo real del cliente y una visita técnica.
