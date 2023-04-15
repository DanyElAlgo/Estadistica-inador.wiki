# Bienvenido a la wiki de "Estadística-inador"!

## Función principal:
Obtención de muestra finita.

## Cómo funcionan las variables:
Las variables son: 
- "poblacion" (entero que registra el dato de población)
- "confianza" (nivel de confianza en porcentaje)
- "exito" (probabilidad de éxito medido en porcentaje)
- "fracaso" (probabilidad de fracaso medido en porcentaje)
- "error" (nivel de error medido en porcentaje)
- "mFinita" (resultado, la muestra finita de todos los datos ya introducidos)
- "respuesta" (string que registra la respuesta para repetir la fórmula, haciendo un bucle).

## Características:
- Usa la fórmula "mFinita = (pow(confianza, 2) * exito * fracaso * poblacion)/(pow(error, 2) * (poblacion - 1) + (pow(confianza, 2) * exito * fracaso))" para obtener la muestra finita.
