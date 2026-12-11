[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextWater

**Estado: solo planificación y estructura inicial del repositorio. No se afirma que exista implementación, despliegue, hallazgos de investigación ni contratación. La Universidad de Harran es la primera sede piloto prevista, sujeta a aprobación institucional y ética; se empezará con datos sintéticos y, posteriormente, se invitará voluntariamente a agricultores.**

## Propósito
Gestión compartida de recursos hídricos para centros universitarios y explotaciones, incluidos depósitos, pozos, regadío y conservación.

## Apartados y alcance
Fuentes, depósitos, contadores, nivel, presión, caudal y calidad; balance de almacenamiento, alertas de fugas y anomalías, calendarios de suministro de riego y energía de bombeo.

## Preguntas de debate e investigación
- ¿Permiten caudal, nivel y balance de masa distinguir fugas de riego programado y errores de sensores?
- ¿Qué compromiso entre agua y energía existe al programar el bombeo según la producción fotovoltaica sin reducir la disponibilidad?
- ¿Cómo validar demanda hídrica de cultivos y estimaciones de calidad frente a evidencias de campo y laboratorio?

## Límites y responsabilidades
Gestiona activos hídricos, balances de volumen y propuestas de suministro. NextIoT gestiona señales brutas y actuación segura; NextEnergy, contabilidad energética; NextGeo, geometría del emplazamiento; NextAgro, demanda y agronomía específicas del cultivo. Sin certificar seguridad hídrica, dosificar productos químicos directamente, actuar sin control sobre bombas o válvulas ni mezclar circuitos de consumo humano, baño, peces y riego.

## Primer hito propuesto
Simular pozo, depósito, entradas y salidas y zonas de riego. Balance de volumen, alertas de nivel bajo y fugas; comparar en simulación la programación manual con la que tiene en cuenta la producción fotovoltaica. Etiquetar valores medidos, estimados o confirmados en laboratorio.

## Evaluación y aceptación propuestas
Cuadrar el balance sintético con tolerancia del 2 % del caso de prueba; detectar fugas y nivel bajo predefinidos, bloquear órdenes si faltan datos válidos de nivel o presión y probar control manual local. Comparar m³ y kWh/m³ con la línea base sin reducir el agua suministrada ni la seguridad.

## Dependencias de diseño (no integración en tiempo de ejecución)
[NextIoT](https://github.com/human-centered-computing/nextiot) · [NextGeo](https://github.com/human-centered-computing/nextgeo) · [NextEnergy](https://github.com/human-centered-computing/nextenergy) · [NextData](https://github.com/human-centered-computing/nextdata) · [NextAI](https://github.com/human-centered-computing/nextai) · [NextFlow](https://github.com/human-centered-computing/nextflow) · [NextNotify](https://github.com/human-centered-computing/nextnotify) · [NextRole](https://github.com/human-centered-computing/nextrole)

**Usuarios previstos:** [NextAgro](https://github.com/human-centered-computing/nextagro)

## Trabajos relacionados y referencias
- Repositorio independiente del producto: [NextWater](https://github.com/human-centered-computing/nextwater)
- Análisis canónico: [NWATER-A01](https://github.com/human-centered-computing/nextroadmap/blob/main/NextWater/ANALYSIS.md)
- Debate de investigación: [NextAgora / NextWater](https://github.com/human-centered-computing/nextagora/tree/main/discussions/next-water)
- Especificación del marco: [NextWater](https://github.com/human-centered-computing/nextlife-framework/tree/main/NextWater)

Los enlaces canónicos de la rama principal estarán disponibles cuando se revisen y fusionen las solicitudes coordinadas de cambios de documentación.

**Referencias de origen (consultadas el 2026-12-06; candidatas, no versiones aprobadas):**
- [EPA EPANET](https://www.epa.gov/water-research/epanet)
- [FAO CROPWAT](https://www.fao.org/land-water/land/land-governance-and-planning/land-resources-planning-toolbox/detail/crop-water-and-irrigation-requirements-program-of-fao-%28cropwat%29/en)
- [FAO WaPOR](https://www.fao.org/land-water/resources/tools/databases/wapor/en)

Antes de implementar, se deben registrar la persona responsable del mantenimiento y una persona revisora independiente. Preparado con ayuda de IA; las preguntas de investigación y los objetivos de aceptación son propuestas, no resultados.

Licencia de software predeterminada de HCC: AGPL-3.0. Los modelos, conjuntos de datos y recursos importados pueden tener otras licencias y permisos. No se han copiado código ni datos de terceros.
