# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Estudiantes de Ingeniería en Sistemas de la UTN Facultad Regional Tucumán (2.º y 3.er año). Llegan desde el celular o la compu, muchas veces la noche antes de un parcial, y quieren entrar rápido a la guía de su materia. Audiencias secundarias (no confirmadas como principales): quienes quieren sumar su propia guía.

## Product Purpose

UTN Ando es el índice de un conjunto de guías de estudio gratuitas y abiertas, hechas por estudiantes. Cada guía vive en su propio sitio y trae teoría de la cátedra, laboratorios interactivos y parciales resueltos. Esta página es la puerta de entrada: presenta el proyecto y lleva a la guía correcta. Éxito: el estudiante llega a su materia en pocos segundos.

## Positioning

Guías hechas por estudiantes de la misma facultad, alineadas a las cátedras reales, con laboratorios interactivos y parciales resueltos, todo gratis y abierto.

## Operating Context

Sitio estático en GitHub Pages (`utn-ando.github.io`), un único `index.html`. Cada guía es un sitio externo de GitHub Pages de su autor. Para sumar una guía se agrega una entrada al HTML y al JSON-LD.

## Capabilities and Constraints

- 15 guías: 5 de segundo año y 10 de tercero, cada una con nombre-gerundio, materia, descripción, autor y enlace externo.
- Búsqueda en vivo que filtra por materia o tema e ignora acentos y mayúsculas.
- Sección del equipo original (Franco Germán Martínez Soria, Gonzalo Germán Ruiz, Juan Pablo Frías) con avatar de GitHub y enlace.
- Invitación a sumar una guía (enlace al README del repo).
- Aviso: UTN Ando no es un sitio oficial de la Universidad Tecnológica Nacional.
- Sitio estático, sin build; debe seguir funcionando con HTML, CSS y JS simples.
- Idioma es-AR, con voseo.

## Brand Commitments

El nombre "UTN Ando" y los nombres-gerundio de cada guía (operando, integrando, induciendo, programando, sintaxiando, economizando, backeando, fronteando, diseñando, iterando, modulando, probando, consultando, cifrando, prototipando) son la marca. El aspecto visual no es obligatorio: el usuario pidió rehacerlo desde cero con la misma información.

## Evidence on Hand

Contenido real: las 15 guías con sus descripciones y autores, y el equipo con sus perfiles de GitHub. Hay `favicon.svg` y `og.png`. No hay logo oficial, testimonios ni métricas de uso: no inventarlas.

## Product Principles

- El estudiante llega a su materia en el menor número de pasos posible.
- Los nombres-gerundio son la identidad; la materia real siempre es fácil de reconocer.
- Mismo contenido: el rediseño no inventa ni quita guías, autores ni enlaces.
- Cada guía es de su autor: se reconoce su autoría sin saturar la página.

## Accessibility & Inclusion

Uso frecuente en celular y con poca atención. Texto legible, foco visible, contraste AA y movimiento reducido respetado.
