
---

### Página `Reglas de programación`

```markdown
# Reglas de programación

Estas reglas son obligatorias para todo código desarrollado dentro del proyecto Dashboard de Fútbol.

## Reglas generales

1. Todo el proyecto utilizará Vue.js 3 y TypeScript.
2. Se deberá evitar `any`.
3. Se utilizará Composition API.
4. Las vistas y componentes se crearán como Single File Components.
5. Se evitará duplicar lógica.
6. Cada archivo deberá tener una responsabilidad clara.
7. No se agregarán librerías sin aprobación previa del equipo.
8. Los cambios deberán respetar la arquitectura existente.

## Rutas

Las rutas estarán definidas en:

`src/router/index.ts`

Toda página navegable deberá tener una ruta.

Cada ruta deberá definir como mínimo:

- `path`
- `name`
- `component`
- `meta.title`

Para navegación interna se utilizará `RouterLink`.

Las páginas restringidas utilizarán metadata y navigation guards.

## Vistas

Las vistas estarán ubicadas en:

`src/views/`

Toda vista:

- Será un archivo `.vue`.
- Utilizará `<script setup lang="ts">`.
- Tendrá un nombre terminado en `View`.
- Se enfocará en la interfaz y la interacción del usuario.
- Delegará la lógica de datos a servicios y stores.

## Componentes

Los componentes reutilizables estarán ubicados en:

`src/components/`

Se creará un componente cuando exista una estructura o comportamiento reutilizable.

El proyecto tendrá como mínimo dos componentes reutilizables.

Ejemplos posibles:

- `DataTable.vue`
- `FilterSelect.vue`
- `ChartCard.vue`

## Servicios

Los servicios estarán ubicados en:

`src/services/`

Los servicios manejarán operaciones como:

- Consultar información.
- Crear información.
- Modificar información.
- Eliminar información.
- Aplicar lógica relacionada con los datos.

Las vistas no deberán manipular directamente LocalStorage cuando esa responsabilidad pueda delegarse.

## Interfaces

Las interfaces estarán ubicadas en:

`src/interfaces/`

Las estructuras principales de datos deberán estar correctamente tipadas.

## DTOs

Los DTOs estarán ubicados en:

`src/dtos/`

Se utilizarán cuando una operación necesite una estructura de datos diferente a la entidad completa.

## Stores

El estado global se administrará utilizando Pinia.

Los stores estarán ubicados en:

`src/stores/`

Cada store deberá manejar una responsabilidad específica.

## LocalStorage

Durante esta etapa, LocalStorage funcionará como base de datos del sistema.

Al iniciar la aplicación:

1. Se comprobará si existen datos almacenados.
2. Si existen, se cargarán.
3. Si no existen, se ejecutarán los seeders.
4. Los datos ficticios serán almacenados en LocalStorage.
5. Los cambios posteriores permanecerán sincronizados.

## Autenticación

Los usuarios iniciales estarán definidos mediante datos ficticios.

Las páginas protegidas deberán utilizar Vue Router.

Ocultar enlaces o botones no será suficiente para proteger una página.

Como mínimo existirán dos páginas exclusivas para administradores.

## Tablas, filtros y gráficos

Como mínimo dos páginas deberán incluir conjuntamente:

- Selectores para filtrar información.
- Una tabla.
- Gráficos utilizando Chart.js.

Se crearán componentes reutilizables cuando exista una necesidad real de reutilización.

## Pull Requests

Los integrantes no integrarán cambios importantes directamente en `main`.

Cada funcionalidad deberá desarrollarse en una rama independiente.

Ejemplo:

`feature/login`

`feature/players`

`feature/matches`

Cuando la funcionalidad esté terminada se abrirá un Pull Request.

El arquitecto revisará el código antes de aprobar su integración.

Si el código incumple esta documentación, se solicitarán cambios antes del Merge.