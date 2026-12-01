# Power Grid Optimizer

Proyecto de una hackathon de IA de la Universidad de Oviedo. El reto era colocar seis transformadores para reducir la distancia a hospitales e industrias y asegurar que cada industria tuviera cobertura redundante.

## Cómo funciona

Python selecciona casillas libres junto a carreteras y alejadas de edificios protegidos. Gemini propone seis coordenadas. El validador comprueba las posiciones y exige que cada industria tenga al menos dos transformadores distintos a distancia Manhattan de 3 o menos. La puntuación suma la distancia de cada hospital e industria al transformador más cercano. El programa devuelve información de cada intento al modelo y conserva la mejor propuesta válida.

Está hecho en Python con LlamaIndex y la API de Gemini. Esta versión usa `gemini-3.5-flash-lite`.

## Cómo probarlo

Desde la carpeta del repositorio, instala las dependencias con Python 3.10 o posterior.

```bash
python -m pip install -r requirements.txt
```

Copia `.env.example` a `.env` y pon tu clave de Google AI Studio en `GOOGLE_API_KEY`. En PowerShell puedes usar `Copy-Item .env.example .env`.

```bash
python power_grid_optimizer.py
python power_grid_optimizer.py 0
python power_grid_optimizer.py 1
python power_grid_optimizer.py 2
python power_grid_optimizer.py 3
python power_grid_optimizer.py 4
```

El primer comando ejecuta el caso `0`. Se hacen cuatro intentos por defecto. Puedes añadir `--intentos 1` para una prueba rápida. Si se encuentra una solución válida, el programa crea `salidas/` y guarda un mapa con el nombre de la entrada. Repetir un caso sobrescribe su salida anterior.

## Casos

Los cinco mapas son sintéticos. Se colocan seis transformadores en cada caso. Los mapas más grandes incluyen más industrias que necesitan cobertura redundante.

| Caso | Archivo | Tamaño | Industrias |
| --- | --- | --- | ---: |
| 0 | `0.txt` | 10 × 10 | 1 |
| 1 | `1.txt` | 20 × 20 | 2 |
| 2 | `2.txt` | 24 × 24 | 3 |
| 3 | `3.txt` | 32 × 32 | 5 |
| 4 | `4.txt` | 40 × 40 | 9 |

## Origen

Este proyecto se separó del [repositorio original de las hackatones](https://github.com/sergiomaray/ai-hackathon-gemini), donde se conserva el historial previo.
