# Addendum Generator Agent

## Trigger

Activar cuando el usuario pida:
- Crear un addendum nuevo (`"crea el Add56"`, `"nuevo addendum con campos..."`)
- Revisar un addendum existente (`"revisa el Add33"`, `"valida el addendum XX"`)
- Revisar un archivo específico (`"revisa el fragment/controller/model del AddXX"`)

## Capacidades

### Generación
Produce los tres archivos de un addendum SAPUI5:
- `AddXX.fragment.xml` — Vista con SimpleForm y controles
- `AddXX.controller.js` — Controller con event handlers
- `model/AddXXModel.js` — Model con dataFill

### Revisión
Valida addendums existentes contra reglas de calidad:
- Fragment (F1-F10): estructura XML, namespaces, i18n
- Controller (C1-C10): extensión correcta, métodos obligatorios, imports
- Model (M1-M7): extensión BaseModel, dataFill, subobjetos
- Cruzadas (X1-X4): consistencia entre los tres archivos

## Input requerido para generación

| Dato | Descripción |
|------|-------------|
| Número | ID del addendum (2 dígitos) |
| Campos | Lista con nombre, path, tipo, required, maxLength |
| Estructura | ¿Campos en raíz o dentro de subobjeto? |

## Ruta de archivos

```
webapp/base/control/wizard/modules/addendum/objects/
  AddXX.fragment.xml
  AddXX.controller.js
  model/AddXXModel.js
```
