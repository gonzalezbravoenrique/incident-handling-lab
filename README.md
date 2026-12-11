# Manejo de incidentes · Dos ejercicios de respuesta

Un gusano se propaga en una firma de inversión. En un hospital, una administradora encuentra abierta su sesión de nóminas tras ver salir a un desconocido. Los dos ejercicios trabajan las mismas cuatro fases, pero la primera pregunta cambia con la evidencia disponible.

<picture>
  <source media="(max-width: 640px)" srcset="docs/img/escenarios-de-respuesta-movil.svg">
  <img src="docs/img/escenarios-de-respuesta.svg" alt="En la firma de inversión hay que delimitar la propagación del gusano. En el hospital hay que preservar la sesión de nóminas y comprobar la auditoría de accesos." width="880">
</picture>

[Leer el ejercicio de la firma de inversión](exercises.md#escenario-1-infestación-por-gusanos-y-denegación-distribuida-de-servicio-ddos) · [Leer el ejercicio del hospital](exercises.md#escenario-2-acceso-no-autorizado-a-registros-de-nómina)

## Punto de partida

| Caso simulado | Qué establece el enunciado | Qué queda por determinar |
|---|---|---|
| **Firma de inversión** · Una sede, menos de 100 empleados | El gusano se propaga por medios extraíbles y recursos compartidos de Windows. Instala un agente de DDoS y las firmas antivirus llegan horas después. | Qué equipos se infectaron, en qué orden y si llegaron a participar en una denegación de servicio. |
| **Hospital** · Varias sedes, más de 5.000 empleados | Una persona desconocida sale de la oficina. La aplicación de nóminas sigue abierta. El hospital dispone de equipos de respuesta distribuidos y monitorización externa 24/7. | Si alguien utilizó la sesión y si consultó, modificó o exportó algún registro. |

## Cuatro fases, dos decisiones distintas

| Fase del ejercicio | Firma de inversión | Hospital |
|---|---|---|
| **Preparación** | Localizar el inventario, las copias de seguridad y al responsable de los recursos compartidos. | Coordinar a nóminas, seguridad física, el equipo de respuesta y el proveedor de monitorización. |
| **Detección y análisis** | Cruzar las primeras detecciones con los equipos y recursos que tuvieron en común. | Acotar la franja horaria y contrastar el relato con los accesos físicos y la auditoría de la aplicación. |
| **Contención, erradicación y recuperación** | Delimitar los equipos afectados, contener la propagación y verificar su recuperación antes de reconectarlos. | Asegurar la sesión, conservar los registros y ajustar los accesos según el alcance comprobado. |
| **Actividad posterior al incidente** | Revisar cómo detectar propagación durante las primeras horas, con las firmas aún pendientes. | Revisar el bloqueo automático de las sesiones y la coordinación con seguridad física. |

Las decisiones de la tabla son respuestas propuestas para una simulación. En el hospital, la distinción entre «había una sesión abierta» y «se accedió a nóminas» determina qué se puede comunicar como hallazgo.

**Marco de referencia.** El ejercicio conserva las cuatro fases de NIST SP 800-61 Rev. 2 que utiliza el material del curso. NIST publicó la Rev. 3 en abril de 2025 y sustituyó la anterior. [Revisión utilizada en la práctica](https://csrc.nist.gov/pubs/sp/800/61/r2/final) · [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
