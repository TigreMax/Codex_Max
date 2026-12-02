---
name: abrir-empresa
description: Úsala al empezar o retomar el trabajo con una empresa ("vamos a trabajar con X", "retomemos X", "dónde nos quedamos"). Lee su _arranque.md y, del proyecto que se vaya a trabajar, su hoja de estado y decisiones. No abras otras empresas ni el historial completo.
---
# abrir-empresa

## Antes de empezar
- Necesitas saber qué empresa. Si el jefe no la dijo, pregúntala (una sola pregunta).
- La carpeta de la empresa es `D:\Empresas\<Empresa>\` (o la que el jefe indique).

## Pasos
1. Lista la carpeta de la empresa (solo los nombres) y lee `<Empresa>\_arranque.md`. Es lo primero que lees.
2. Si la empresa no existe, pregunta al jefe si quiere crearla (carpeta + `_arranque.md` + `por_aprobar.md`). Si existe pero no tiene `_arranque.md`, propón crearlo con `plantilla_arranque.md` (está junto a esta habilidad) y llénalo preguntando al jefe, máximo 5 preguntas a la vez. No inventes datos.
3. Dile al jefe en 3 renglones: dónde nos quedamos, cuál es el siguiente paso y qué le toca a él. Abre `<Empresa>\por_aprobar.md` (plantilla: `plantilla_por_aprobar.md`) y cuenta los renglones sin respuesta; avísale cuántos hay. Si un archivo no aparece, dilo así ("no existe"), pero solo después de haber listado la carpeta.
4. Pregunta qué se hará hoy (si no lo ha dicho) y trabaja solo dentro de esa empresa. En cuanto sepas el proyecto, lee `proyectos\<Proyecto>\memoria\estado_proyecto.md` y `decisiones.md` **antes de proponer o cambiar nada**, una sola vez por conversación. Si hay una tarea abierta relacionada, retómala; no empieces de cero. Si no existen, dilo. Lo que choque con lo que pide el jefe, díselo.
5. Convención de carpetas (tres lugares en cada empresa): `Informacion_General\` = la documentación e información que dieron al inicio; `proyectos\<Proyecto>\` = cada proyecto con todo lo suyo, incluido lo que suben el jefe u otras personas; `archivos_codexmax\<Proyecto>\` = TODO lo que generan los agentes (`runs\` corridas y reportes, `tareas\` objetivos). No las mezcles; si faltan, créalas.
6. Abre `archivos_codexmax\historial\` o los documentos de la empresa solo si el trabajo del día lo pide.

## Cómo saber que quedó bien
- El jefe confirmó el resumen y el plan del día.
- No abriste nada de otra empresa ni leíste todo `archivos_codexmax\historial\`.

## Qué nunca se hace
- Copiar datos de la empresa dentro de `D:\Codex_Max` ni al texto de un objetivo sin permiso.
- Leer el historial completo "por si acaso" (la hoja y las decisiones del proyecto sí se leen).
- Decir que un archivo no existe sin haber listado la carpeta.
- Ofrecer `git push` ni pedir la dirección de un remoto: lo decide el jefe.
