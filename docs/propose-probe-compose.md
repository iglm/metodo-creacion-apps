# Propose–Probe–Compose en creación de apps

Ideas cosechadas de google-research/harness2 (Apache 2.0); textos y
método propios, sin instalar ni ejecutar código ajeno.

Una pantalla o flujo nuevo no se compone en la app porque se ve bien
en el brief: se propone con hipótesis y métrica (por ejemplo, pasos
para completar la tarea), se prueba en un lote chiquito —una
compilación de sonda instalada en el celular— contra la versión
anterior en la misma tarea, y solo entra si ganó con evidencia de
uso real, verificado por alguien distinto de quien la construyó.

- Presupuesto de sondas: S=1, M=3, L=5 compilaciones de prueba.
- Permisos, firma y datos del usuario nunca autoeditables: exigen
  verificador distinto y aprobación explícita antes de componer.
- Cada error de compilación o de uso deja lección con evidencia en
  el registro de errores del método, para no repetirlo.
