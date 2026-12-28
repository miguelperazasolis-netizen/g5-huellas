# Contraste con 1,000 listas al azar (regla G5-AZAR-V1)

Publicado antes de conocer la semilla y los resultados.

Pregunta: ¿la lista de G5 rinde más que listas elegidas al azar
entre las mismas emisoras que podía elegir?

## Semilla
El hash del bloque 981930 de la cadena de Bitcoin, en 64 caracteres
hexadecimales en minúsculas. Al publicar esto, el bloque no existe.

## Sorteo
1. Son 1,000 listas, numeradas de 0 a 999. La primera foto es la
   del 2026-12-23.
2. Solo pueden entrar las emisoras de la foto sellada de ese día
   clasificadas en nivel 1 y no excluidas por liquidez.
3. Para elegir n emisoras se ordenan por
   SHA256("G5-AZAR-V1|semilla|lista|fecha|accion|emisora")
   y se toman las n menores. La acción es ENTRA o CONSERVA.
4. En la primera foto, cada lista toma en cada mercado (BMV y
   EE. UU.) tantas emisoras como G5.
5. Si G5 no cambia de emisoras, ninguna lista cambia.
6. Si G5 cambia, cada lista conserva en cada mercado tantas como
   conservó G5 y completa hasta el número de G5. Lo que sale no
   vuelve a entrar ese mismo día, salvo que falten emisoras.

## Medición
Las 1,000 listas y G5 usan las mismas reglas: peso igual, ejecución
al cierre de la sesión siguiente, mismos precios y mismos costos.

Hay una sola lectura oficial, en la sesión 60 posterior a la primera
compra (2027-03-24). Se cuenta cuántas listas quedan por debajo de
G5; el empate cuenta a favor del azar.
- 950 o más: señal favorable.
- De 500 a 949: no concluye.
- Menos de 500: sin evidencia de aporte.

Código de referencia, SHA-256:
a3724833bb70b22607e2610a0b3b65c993b23ec775ea2637631d06d4c79891c7

Este registro no contiene recomendaciones de inversión.

Se agrega una segunda lectura en la sesión 250 posterior a la primera
compra, con los mismos límites. La lectura de la sesión 60 no cambia.
Con 60 sesiones, un resultado de 500 a 949 es lo más probable aunque
exista una ventaja moderada.
