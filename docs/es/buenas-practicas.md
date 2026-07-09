# Buenas practicas

## Operacion

- Prefiere cambios pequenos y reversibles.
- Mantén una ruta de rollback para servicios y red.
- Registra comandos usados durante incidentes.
- Automatiza procedimientos repetidos.
- Usa control de versiones para scripts, documentacion e infraestructura.

## Seguridad

- Aplica minimo privilegio a usuarios, servicios, contenedores y CI.
- Parchea sistemas segun exposicion y riesgo.
- Deshabilita servicios no usados.
- Trata secretos como activos con dueno, rotacion y auditoria.
- Revisa reglas de firewall y listeners publicos regularmente.

## Documentacion

- Documenta intencion, no solo comandos.
- Incluye prerequisitos, salida esperada y rollback en runbooks.
- Mantén ejemplos copiables y explica sus supuestos.
- Marca claramente comandos destructivos.

## Rendimiento

- Mide antes de ajustar.
- Compara contra una linea base.
- Cambia una variable a la vez.
- Guarda notas de rendimiento con contexto de carga.
