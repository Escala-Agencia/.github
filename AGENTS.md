# .github de Escala-Agencia

tipo-repo: producto
autonomia: 0

Valores por defecto de GitHub para los repos de la organización (formularios, CONTRIBUTING, SECURITY, portada y plantillas de workflow). Las reglas de la agencia están en `agencia-home/AGENTS.md`; las de trabajo, en `REGLAS-GLOBALES.md` de `mariomina/mario-nucleo`, y el flujo de PR, en `CONTRIBUTING.md` de este repo; aquí solo lo propio de este repo. Sin plantilla de PR: el cuerpo lo define pstack.

## Reglas propias

- El repo es público porque GitHub lo exige: nunca entran secretos, IDs de clientes ni datos internos.
- Las plantillas de `workflow-templates/` llaman a la acción y al reutilizable de `mariomina/.github` con `@v1`: un cambio de su interfaz se hace allí, no aquí.
