---
name: "Mi ruta de notas — Sistema de Diseño"
description: "Sistema de diseño educativo claro, legible y accesible en azul marino, blanco y gris suave con acentos semánticos para la gestión escolar bajo el Decreto 67 en Chile."
---

## Overview

**Mi ruta de notas** es una aplicación web educativa orientada a docentes y estudiantes en Chile para registrar calificaciones (escala 1,0 a 7,0), controlar asistencia y simular el cumplimiento de los criterios de promoción escolar del Decreto 67. El diseño combina una estética **Corporativa / Moderna y Minimalista**: superficies limpias en blanco y gris suave, tipografía de alta legibilidad con cifras tabulares y un azul marino institucional que transmite confianza y rigor académico. Los estados semánticos (verde, ámbar y rojo) se reservan exclusivamente para comunicar cumplimiento, advertencia o riesgo, y **siempre** van acompañados de un icono y una etiqueta de texto explícita.

## Colors

La paleta parte de un azul marino institucional (`#16325C` / `#001D42`) sobre superficies neutras claras (`#FAF9FD` y `#FFFFFF`) para maximizar el contraste y reducir la fatiga visual en jornadas de estudio o revisión docente.

- **Primary & Primary Container:** Azul marino profundo para acciones principales, barra de navegación activa y encabezados de marca.
- **Surface & Surface Containers:** Blanco puro para tarjetas y formularios (`surface-container-lowest`) sobre un fondo gris suave (`surface` y `surface-container-low`).
- **Semantic Status (Success, Warning, Error, Info):** Verde para aprobación y cumplimiento, ámbar para proyecciones provisionales o advertencias, rojo para asignaturas reprobadas o metas inalcanzables, y azul informativo para el modo simulación. Nunca se usan como decoración y siempre se acompañan de icono y texto.

```yaml
colors:
  success: "#146C2E"
  on-success: "#FFFFFF"
  success-container: "#E6F4EA"
  on-success-container: "#0D4E20"
  warning: "#8F4E00"
  on-warning: "#FFFFFF"
  warning-container: "#FFF3E0"
  on-warning-container: "#663600"
  info: "#16325C"
  on-info: "#FFFFFF"
  info-container: "#ECF0FF"
  on-info-container: "#001B3F"
  light:
    primary: "#001D42"
    on-primary: "#FFFFFF"
    primary-container: "#16325C"
    on-primary-container: "#FFFFFF"
    secondary: "#565E72"
    on-secondary: "#FFFFFF"
    secondary-container: "#D7E0F6"
    on-secondary-container: "#131C2C"
    tertiary: "#301700"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#4E2900"
    on-tertiary-container: "#FFDCC0"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FAF9FD"
    on-background: "#1A1B1F"
    surface: "#FAF9FD"
    surface-dim: "#DAD9DE"
    surface-bright: "#FAF9FD"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F4F3F7"
    surface-container: "#EFEDF1"
    surface-container-high: "#E9E7EC"
    surface-container-highest: "#E3E2E6"
    on-surface: "#1A1B1F"
    surface-variant: "#E0E2EC"
    on-surface-variant: "#44474F"
    outline: "#747780"
    outline-variant: "#C4C6D0"
    inverse-surface: "#2F3034"
    inverse-on-surface: "#F1F0F4"
    inverse-primary: "#AEC7FA"
  dark:
    primary: "#AEC7FA"
    on-primary: "#13305A"
    primary-container: "#16325C"
    on-primary-container: "#D7E3FF"
    secondary: "#BEC6DD"
    on-secondary: "#283142"
    secondary-container: "#434C5E"
    on-secondary-container: "#DAE2F9"
    tertiary: "#F7BA84"
    on-tertiary: "#4B2700"
    tertiary-container: "#4E2900"
    on-tertiary-container: "#FFDCC0"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#121316"
    on-background: "#E3E2E6"
    surface: "#121316"
    surface-dim: "#121316"
    surface-bright: "#38393C"
    surface-container-lowest: "#0D0E11"
    surface-container-low: "#1A1B1F"
    surface-container: "#1E1F23"
    surface-container-high: "#292A2D"
    surface-container-highest: "#343538"
    on-surface: "#E3E2E6"
    surface-variant: "#44474F"
    on-surface-variant: "#C4C6D0"
    outline: "#8E9099"
    outline-variant: "#44474F"
    inverse-surface: "#E3E2E6"
    inverse-on-surface: "#2F3034"
    inverse-primary: "#455F8B"
```

## Typography

Se utiliza una combinación de alta legibilidad: **Red Hat Display** para títulos y cifras métricas destacadas, **Lato** para cuerpo de texto, formularios y tablas, y **Spline Sans Mono** para códigos de artículos, porcentajes exactos y notas cuando se requiere alineación monoespaciada. Todas las notas y porcentajes usan `tabular-nums`.

```yaml
typography:
  display-lg:
    fontFamily: "Red Hat Display"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 48px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Red Hat Display"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Red Hat Display"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.2px
  headline-md:
    fontFamily: "Red Hat Display"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Red Hat Display"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Lato"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Lato"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Lato"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Lato"
    fontSize: 14px
    fontWeight: 700
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Lato"
    fontSize: 12px
    fontWeight: 700
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Lato"
    fontSize: 11px
    fontWeight: 700
    lineHeight: 14px
    letterSpacing: 0.2px
  mono-md:
    fontFamily: "Spline Sans Mono"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
```

## Layout & Spacing

El diseño sigue una retícula fluida en móvil (con barra de navegación inferior fija o menú lateral colapsable) y una retícula de ancho máximo contenido (`max-w-6xl`, 12 columnas) en escritorio con barra superior persistente. Se emplea una escala estricta basada en múltiplos de `4px` y `8px`.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 48px
  page-margin: 24px
```

## Elevation & Depth

Se priorizan **capas tonales** (`surface` → `surface-container-low` → `surface-container-lowest`) combinadas con bordes sutiles de `1px` (`outline-variant`) para delimitar tarjetas, tablas y formularios sin ruido visual. Las sombras se reservan exclusivamente para modales de confirmación, menús desplegables y barras de navegación flotantes.

## Shapes

Esquinas suavemente redondeadas que transmiten cercanía y orden académico: `8px` para controles e inputs, `12px` para tarjetas y paneles de resumen, `16px` para modales y contenedores principales, y `9999px` para etiquetas de estado (*badges*) y barras de progreso.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Las transiciones son sobrias y rápidas para no interrumpir la lectura ni el ingreso de calificaciones. Se animan únicamente `opacity`, `transform` y `color`, respetando `prefers-reduced-motion`.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tono de voz:** Claro, respetuoso, pedagógico y preciso. Habla en español chileno formal-cercano (tuteo amable o segunda persona clara: *"Tu promedio actual"*, *"Aún no hay evaluaciones registradas"*).
- **Terminología:** Usar siempre *Asignatura* (no "ramo" ni "materia"), *Evaluación* (no "prueba" genérica), *Promedio General Anual*, *Asistencia*, *Decreto 67*.
- **Formatos numéricos:** Las calificaciones en Chile usan coma decimal (ej. `5,4`, `4,0`, `6,8`), aunque los formularios aceptan tanto coma como punto decimal al ingresar datos. Los porcentajes se muestran sin decimales o con una décima según corresponda (ej. `88%`, `60% evaluado`).
- **Estados vacíos, carga y error:** Siempre informan qué ocurre y qué acción puede tomar la persona usuaria (ej. *"Asistencia no informada: ingresa el porcentaje o los días asistidos para evaluar la promoción"*).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Banner** → `@components/banner.html` — `banner-info`, `banner-with-action`, `banner-dismissible`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
