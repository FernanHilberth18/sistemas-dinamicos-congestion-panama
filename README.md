# Modelo dinámico de congestión vehicular en Panamá

Modelo académico de dinámica de sistemas desarrollado en **Vensim PLE** para estudiar cómo podrían evolucionar la congestión vehicular, los tiempos de viaje y las emisiones en la Ciudad de Panamá entre 2026 y 2035.

El proyecto representa las relaciones entre crecimiento urbano, demanda de viajes, vehículos particulares, capacidad vial e inversión en transporte público. Su propósito es comparar políticas y comprender comportamientos del sistema; **no constituye una predicción oficial del tránsito ni una herramienta de planificación calibrada para uso institucional**.

![Modelo implementado en Vensim](docs/images/modelo-vensim.png)

## Pregunta de análisis

¿Cómo cambia la congestión vehicular cuando el crecimiento del parque automotor supera la capacidad vial, y qué efecto puede tener una mejora gradual del transporte público?

## Qué se construyó

- Un modelo ejecutable en Vensim con **44 variables, parámetros y ecuaciones**.
- Dos acumulaciones principales: vehículos particulares y calidad del transporte público.
- Flujos de ingreso, retiro y cambio modal de vehículos.
- Relaciones para estimar congestión, tiempo promedio de viaje y emisiones relativas.
- Diagramas causal y Stock & Flow.
- Un horizonte de simulación de 2026 a 2035.
- Comparación conceptual de tres escenarios de política.
- Análisis de sensibilidad para parámetros clave.

## Estructura del sistema

El modelo conecta dos subsistemas:

1. **Movilidad privada:** población, demanda de viajes, adquisición y retiro de vehículos, capacidad vial y congestión.
2. **Transporte público:** inversión, mejora y deterioro del servicio, atractivo del transporte público y cambio modal.

![Diagrama causal](docs/images/diagrama-causal.png)

![Esquema conceptual Stock & Flow](docs/images/stock-flow-conceptual.png)

## Escenarios estudiados

| Escenario | Cambio analizado | Propósito |
| --- | --- | --- |
| Base | Continuidad de las condiciones iniciales | Observar la evolución sin una intervención adicional significativa |
| Mejora del transporte público | Mayor inversión, calidad y atractivo del servicio | Evaluar si el cambio modal reduce la presión sobre la red vial |
| Incremento de capacidad vial | Aumento gradual de la capacidad efectiva | Comparar el alivio por infraestructura con una política de transporte público |

## Resultados principales

La simulación académica muestra las siguientes tendencias:

- El crecimiento de vehículos particulares incrementa gradualmente el índice de congestión.
- El aumento de la congestión eleva el tiempo promedio de viaje.
- Las emisiones relativas crecen junto con los vehículos en hora pico y los tiempos de recorrido.
- La mejora del transporte público funciona como un ciclo balanceador, aunque requiere inversión sostenida para producir un cambio modal apreciable.
- Aumentar solamente la capacidad vial puede producir alivio temporal, pero no elimina la presión generada por el crecimiento del parque vehicular.

### Evidencias de simulación

| Congestión y tiempo de viaje | Vehículos e índice de congestión |
| --- | --- |
| ![Congestión y tiempo de viaje](docs/images/congestion-tiempo-viaje.png) | ![Vehículos e índice de congestión](docs/images/congestion-vehiculos.png) |

| Calidad y uso del transporte público | Emisiones relativas |
| --- | --- |
| ![Calidad y uso del transporte público](docs/images/calidad-uso-transporte-publico.png) | ![Emisiones contaminantes](docs/images/emisiones-contaminantes.png) |

## Archivos del repositorio

```text
.
├── docs/
│   └── images/                         # Diagramas y evidencias visuales
├── model/
│   └── congestion-panama.mdl           # Modelo fuente de Vensim
├── report/
│   └── informe-modelo-congestion-panama.pdf
└── README.md
```

## Cómo abrir el modelo

1. Instalar [Vensim PLE](https://vensim.com/free-downloads/).
2. Abrir `model/congestion-panama.mdl`.
3. Revisar las ecuaciones y el diagrama Stock & Flow.
4. Ejecutar la simulación con los parámetros del escenario deseado.

El informe completo explica la formulación, las unidades, los escenarios, la sensibilidad y las limitaciones: [ver informe en PDF](report/informe-modelo-congestion-panama.pdf).

## Limitaciones

- Algunos valores iniciales son aproximaciones académicas y requieren calibración con series históricas más detalladas.
- Las emisiones se expresan en unidades relativas.
- El modelo simplifica decisiones individuales, demanda inducida y variaciones espaciales de la red vial.
- Los resultados sirven para explorar relaciones y comparar escenarios, no para producir pronósticos oficiales.

## Autoría

Proyecto colaborativo desarrollado por:

- **Fernando Hilberth**
- **Georgett Vásquez**

Universidad Tecnológica de Panamá — Facultad de Ingeniería de Sistemas Computacionales, 2026.

Este repositorio es mantenido y publicado por Fernando Hilberth como evidencia de portafolio académico. La autoría compartida del proyecto original se conserva expresamente.
