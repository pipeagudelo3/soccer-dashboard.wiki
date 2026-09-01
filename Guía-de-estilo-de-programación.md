# Guía de estilo de programación

## 1. Objetivo

Esta guía define las convenciones de programación que deberán seguir todos los integrantes del proyecto.

El objetivo es mantener un código:

* Consistente.
* Legible.
* Mantenible.
* Fácil de revisar.
* Fácil de modificar.
* Alineado con las prácticas trabajadas durante el curso.

Todo código agregado al repositorio deberá respetar estas reglas antes de realizar un `push`.

---

## 2. Tecnologías base

El proyecto utilizará principalmente:

* Vue.js 3.
* TypeScript.
* Composition API.
* Single File Components.
* Vue Router.
* Pinia.
* LocalStorage.
* Vite.
* Tailwind CSS.
* Chart.js.
* Una segunda librería visual seleccionada por el equipo.
* Prettier.
* Git y GitHub.

No deberán agregarse nuevas librerías si la funcionalidad puede implementarse razonablemente con las tecnologías que ya utiliza el proyecto.

---

## 3. Formato automático con Prettier

Todo el equipo deberá utilizar la misma configuración de Prettier.

El archivo `.prettierrc.json` deberá contener:

```json
{
  "$schema": "https://json.schemastore.org/prettierrc",
  "semi": true,
  "singleQuote": true,
  "printWidth": 100
}
```

Antes de realizar un `push`, se deberá ejecutar:

```bash
npm run format
```

No deberán realizarse cambios manuales para producir un formato diferente al generado por Prettier.

---

## 4. TypeScript

TypeScript será obligatorio para la lógica de la aplicación.

### 4.1 Tipado

Todos los parámetros y retornos de métodos o funciones deberán estar correctamente tipados cuando TypeScript no permita determinar claramente el contrato de la función.

Ejemplo correcto:

```ts
static getUserById(id: number): UserInterface | undefined {
  return users.find((user) => user.id === id);
}
```

Evitar:

```ts
static getUserById(id: any): any {
  // ...
}
```

Se deberá evitar `any`, excepto cuando exista una razón técnica claramente justificada.

### 4.2 Interfaces

Las estructuras principales de información deberán definirse mediante interfaces.

Ejemplo:

```ts
export interface UserInterface {
  id: number;
  name: string;
  email: string;
  role: string;
}
```

Las interfaces deberán almacenarse en:

```text
src/interfaces/
```

### 4.3 DTOs

Cuando una operación necesite una estructura distinta a la entidad completa, se deberá utilizar un DTO.

Ejemplo:

```ts
export type CreateUserDTO = Omit<UserInterface, 'id'>;
```

Los DTOs deberán almacenarse en:

```text
src/dtos/
```

---

## 5. Convenciones de nombres

Se utilizarán nombres descriptivos y consistentes.

### Variables y funciones

Usar `camelCase`:

```ts
const currentUser = ref(null);

function calculateTotal(): number {
  // ...
}
```

### Clases, interfaces, DTOs y componentes

Usar `PascalCase`:

```text
UserService
UserInterface
CreateUserDTO
UsersTable
LoginView
```

### Vistas

Toda vista deberá terminar con `View`.

Ejemplos:

```text
HomeView.vue
LoginView.vue
UsersIndexView.vue
UsersCreateView.vue
ReportsView.vue
```

### Servicios

Todo servicio deberá terminar con `Service`.

Ejemplos:

```text
UserService.ts
AuthService.ts
ReportService.ts
```

### Stores

El store deberá indicar claramente la información que administra.

Ejemplo:

```text
userstore.ts
authstore.ts
```

Y su composable:

```ts
useUserStore();
useAuthStore();
```

### Booleanos

Los booleanos deberán utilizar nombres que expresen una condición.

Preferir:

```ts
isAuthenticated
isAdmin
hasPermission
isActive
```

Evitar:

```ts
auth
admin
permission
statusBoolean
```

---

## 6. Importaciones

Las importaciones deberán mantenerse organizadas y sin imports que no sean utilizados.

Cuando corresponda, se utilizará el alias:

```ts
@/
```

en lugar de rutas relativas demasiado largas.

Preferir:

```ts
import type { UserInterface } from '@/interfaces/UserInterface.js';
import { UserService } from '@/services/UserService.js';
```

en lugar de:

```ts
import { UserService } from '../../../services/UserService.js';
```

Las importaciones deberán mantenerse ordenadas de manera consistente.

Los imports utilizados únicamente para tipos deberán utilizar:

```ts
import type
```

---

## 7. Constantes y variables

Utilizar `const` por defecto.

```ts
const router = useRouter();
const userId = Number(route.params.id);
```

Utilizar `let` únicamente cuando sea necesario reasignar la variable.

No utilizar `var`.

---

## 8. Funciones

Una función deberá tener una responsabilidad clara.

Evitar funciones excesivamente grandes o que realicen operaciones que corresponden a diferentes capas.

Preferir:

```ts
function submitForm(): void {
  UserService.createUser(user);
}
```

sobre funciones que mezclen:

* Acceso a LocalStorage.
* Manipulación de stores.
* Validaciones.
* Navegación.
* Manipulación directa del DOM.
* Lógica visual.

---

## 9. Comentarios

Los comentarios deberán utilizarse únicamente cuando expliquen una decisión que no sea evidente mediante el código.

Evitar:

```ts
// Crear usuario
UserService.createUser(user);
```

Preferir nombres suficientemente descriptivos para que el código se explique por sí mismo.

---

# Reglas de programación

## 1. Reglas generales

1. Todo código deberá utilizar TypeScript.
2. Se deberá evitar el uso de `any`.
3. Todos los archivos deberán respetar la configuración de Prettier.
4. No se deberá duplicar lógica existente.
5. Cada archivo deberá tener una responsabilidad clara.
6. Se deberá aplicar el principio de responsabilidad única —SRP— cuando sea razonable.
7. No se deberá acceder directamente a LocalStorage desde las vistas.
8. No se deberá introducir una nueva librería sin discutirla previamente con el equipo.
9. No se deberá modificar la arquitectura del proyecto sin acordarlo con los demás integrantes.
10. No se deberá realizar un `push` con errores de compilación.

---

## 2. Reglas para las vistas

Las vistas estarán almacenadas en:

```text
src/views/
```

Toda página navegable de la aplicación deberá representarse mediante una vista.

Toda vista deberá:

* Ser un Single File Component `.vue`.
* Utilizar Composition API.
* Utilizar `<script setup lang="ts">`.
* Terminar su nombre en `View`.
* Concentrarse en la presentación e interacción del usuario.
* Delegar la lógica de acceso y modificación de datos a servicios o stores.

Ejemplo:

```vue
<script setup lang="ts">
import { UserService } from '@/services/UserService.js';

const users = UserService.getUsers();
</script>

<template>
  <section>
    <!-- contenido -->
  </section>
</template>
```

Una vista **no deberá implementar directamente la lógica de persistencia**.

Incorrecto:

```ts
localStorage.setItem('users', JSON.stringify(users));
```

desde `UsersIndexView.vue`.

La persistencia deberá manejarse desde la capa correspondiente.

---

## 3. Reglas para componentes

Los componentes reutilizables estarán almacenados en:

```text
src/components/
```

Se creará un componente reutilizable cuando:

* Una misma estructura se utilice en diferentes vistas.
* Una sección tenga una responsabilidad visual claramente independiente.
* Exista lógica visual que pueda reutilizarse.
* Su extracción reduzca duplicación.

No se crearán componentes únicamente para dividir archivos sin una razón clara.

Los componentes deberán recibir información mediante `props` y comunicar eventos cuando corresponda.

El proyecto deberá contener **mínimo dos componentes reutilizables**.

Candidatos recomendados:

```text
DataTable.vue
ChartCard.vue
FilterSelect.vue
```

No es obligatorio implementar los tres si alguno no aporta reutilización real.

---

## 4. Reglas para rutas

Todas las rutas se definirán utilizando Vue Router.

Archivo principal:

```text
src/router/index.ts
```

Toda ruta deberá tener como mínimo:

* `path`.
* `name`.
* `component`.
* `meta.title`.

Ejemplo:

```ts
{
  path: '/users',
  name: 'users',
  component: UsersIndexView,
  meta: {
    title: 'Users',
  },
}
```

Los nombres de rutas deberán ser descriptivos y consistentes.

Para operaciones CRUD se recomienda:

```text
users
users.create
users.edit
users.show
```

Para navegar internamente dentro de la SPA se utilizará:

```vue
<RouterLink />
```

y no:

```html
<a href="">
```

salvo que se esté navegando hacia un sitio externo.

---

## 5. Reglas para autenticación y autorización

La aplicación tendrá usuarios ficticios almacenados inicialmente en LocalStorage.

La información del usuario autenticado deberá administrarse mediante un servicio y/o store de autenticación.

Ejemplo:

```text
AuthService.ts
authstore.ts
```

Las rutas protegidas deberán utilizar metadata.

Ejemplo:

```ts
{
  path: '/admin/users',
  name: 'admin.users',
  component: UsersIndexView,
  meta: {
    title: 'Users',
    requiresAuth: true,
    requiresAdmin: true,
  },
}
```

Los permisos deberán comprobarse mediante un `navigation guard` de Vue Router.

No será suficiente esconder un botón o enlace.

Una página restringida deberá impedir realmente el acceso mediante la URL.

El proyecto deberá tener como mínimo:

* **2 páginas exclusivas para administradores.**

---

## 6. Reglas para servicios

Los servicios estarán almacenados en:

```text
src/services/
```

Toda lógica relacionada con consulta, creación, modificación o eliminación de información deberá ubicarse preferiblemente en servicios.

Ejemplo:

```ts
export class UserService {
  static getUsers(): UserInterface[] {
    return useUserStore().users;
  }

  static getUserById(id: number): UserInterface | undefined {
    return useUserStore().users.find((user) => user.id === id);
  }

  static createUser(user: CreateUserDTO): void {
    // ...
  }
}
```

Las vistas no deberán conocer los detalles internos de persistencia cuando esa responsabilidad pueda delegarse a un servicio.

---

## 7. Reglas para stores

El estado global se administrará utilizando Pinia.

Los stores estarán en:

```text
src/stores/
```

Cada store deberá manejar una responsabilidad específica.

Ejemplo:

```text
authstore.ts
userstore.ts
productstore.ts
```

Evitar crear un único store que contenga toda la aplicación.

Los stores deberán contener principalmente estado y las operaciones estrictamente asociadas a él.

---

## 8. Reglas para LocalStorage

Durante esta etapa del proyecto, LocalStorage funcionará como la base de datos del sistema.

La aplicación deberá mantener el estado de Pinia sincronizado con LocalStorage.

La persistencia deberá estar centralizada y no repetida en cada vista.

Se utilizará una clave principal claramente definida, por ejemplo:

```text
piniaState
```

Al cargar la aplicación:

1. Se buscará el estado existente en LocalStorage.
2. Si existe, se cargará en Pinia.
3. Si no existe, se cargarán los datos ficticios definidos en los seeders.
4. Los datos iniciales serán guardados automáticamente en LocalStorage.
5. Los cambios posteriores en el estado se sincronizarán con LocalStorage.

---

## 9. Reglas para seeders

Los datos ficticios iniciales estarán separados de las vistas y servicios.

Ejemplo:

```text
src/stores/userseeder.ts
src/stores/productseeder.ts
```

Los seeders deberán ejecutarse únicamente cuando todavía no exista información inicial en LocalStorage.

No deberán reemplazar los datos del usuario cada vez que se recargue la página.

---

## 10. Reglas para formularios

Los formularios deberán utilizar las funcionalidades reactivas de Vue.

Preferir:

```vue
<input v-model="name" />
```

Para valores numéricos:

```vue
<input v-model.number="price" type="number" />
```

La vista deberá construir el DTO correspondiente y enviarlo al servicio.

Ejemplo:

```ts
const user: CreateUserDTO = {
  name: name.value,
  email: email.value,
  role: role.value,
};

UserService.createUser(user);
```

---

## 11. Reglas para filtros

Como mínimo **dos páginas del proyecto** deberán contener selectores para filtrar información.

Los filtros deberán:

* Utilizar datos reactivos.
* Actualizar los resultados sin recargar la página.
* Mantener separada la información original de la información filtrada.
* Evitar duplicar la misma lógica de filtrado en varias vistas cuando pueda reutilizarse.

Las dos páginas que tengan filtros también deberán contener:

* Una tabla de datos.
* Uno o más gráficos de Chart.js.

---

## 12. Reglas para tablas

Las tablas deberán utilizarse para información estructurada.

Cuando varias vistas necesiten tablas con un comportamiento similar se deberá crear un componente reutilizable.

Ejemplo:

```text
src/components/DataTable.vue
```

No se deberá crear un componente genérico excesivamente complejo si únicamente existe una tabla en todo el sistema.

---

## 13. Reglas para gráficos

Chart.js será obligatorio.

Los gráficos deberán representar información útil y no utilizarse únicamente como decoración.

Las vistas con gráficos no deberán repetir innecesariamente la configuración de Chart.js.

Si varios gráficos comparten estructura o comportamiento, se deberá crear un componente reutilizable.

Ejemplo:

```text
src/components/ChartCard.vue
```

Como mínimo las dos páginas que contienen filtros y tablas deberán contener visualizaciones con Chart.js.

---

## 14. Librerías gráficas

Se utilizarán como mínimo dos librerías JavaScript relacionadas con elementos visuales.

La primera será obligatoriamente:

```text
Chart.js
```

La segunda será seleccionada por el equipo según las necesidades reales del proyecto.

Antes de instalar una segunda librería se deberá verificar:

* Que aporte una funcionalidad utilizada realmente.
* Que sea compatible con Vue 3.
* Que no duplique innecesariamente una funcionalidad existente.
* Que el equipo entienda su utilización.
* Que su incorporación quede registrada en el proyecto.

---

## 15. Variables de entorno

Toda configuración dependiente del entorno deberá almacenarse mediante variables de entorno.

Ejemplos:

```env
VITE_APP_NAME=ProjectName
VITE_API_URL=http://localhost:3000
```

En Vue/Vite deberán consultarse mediante:

```ts
import.meta.env.VITE_APP_NAME
```

No deberán escribirse directamente dentro de los componentes valores de configuración que puedan cambiar entre entornos.

Nunca deberán guardarse contraseñas reales, tokens privados o secretos dentro del repositorio.

---

## 16. Estructura recomendada

La estructura deberá mantener una separación similar a:

```text
src/
├── assets/
├── components/
├── dtos/
├── interfaces/
├── router/
│   └── index.ts
├── services/
├── stores/
├── views/
├── App.vue
├── main.ts
└── PiniaConfig.ts
```

Podrán agregarse directorios adicionales cuando exista una responsabilidad clara que lo justifique.

---

# Instrucciones globales del proyecto

## 1. Arquitectura

El sistema será inicialmente una aplicación:

```text
Vue.js 3
   ↓
SPA / CSR
   ↓
Vue Router
   ↓
Views + Components
   ↓
Services
   ↓
Pinia
   ↓
LocalStorage
```

Durante esta primera etapa no se implementará una base de datos externa.

---

## 2. Páginas

La aplicación deberá contener:

```text
Mínimo: 7 páginas
Máximo: 14 páginas
```

Son obligatorias:

### Home

Página principal con la información más importante del sistema.

```text
/
```

### Login

Página que permita iniciar sesión utilizando los usuarios ficticios almacenados en LocalStorage.

```text
/login
```

### Páginas del sistema

Como mínimo deberán existir otras cinco páginas funcionales.

Entre estas páginas deberán existir funcionalidades de:

* Visualización de información.
* Creación de información.
* Modificación de información.
* Consulta o análisis de información.

No se crearán páginas únicamente para alcanzar el mínimo requerido; cada página deberá aportar una funcionalidad real.

---

## 3. Administración

Como mínimo dos páginas deberán ser exclusivas para administradores.

Estas rutas deberán estar protegidas mediante Vue Router.

Ejemplo conceptual:

```text
Usuario normal
      ↓
 /admin/users
      ↓
     ❌

Administrador
      ↓
 /admin/users
      ↓
     ✅
```

---

## 4. Datos iniciales

La primera vez que un usuario abra la aplicación deberá encontrar información ficticia que permita navegar y probar inmediatamente el sistema.

Por tanto:

```text
¿Existe piniaState?
        │
     ┌──┴──┐
     │     │
    Sí     No
     │     │
 cargar   Seeder
 datos     │
     │     ▼
     │  LocalStorage
     │     │
     └──┬──┘
        ▼
      Pinia
        │
        ▼
       Vue
```

---

## 5. Componentes reutilizables

El proyecto deberá contener como mínimo dos componentes reutilizables.

Antes de crear un componente, el integrante deberá preguntarse:

> ¿Esta estructura o comportamiento puede utilizarse realmente en más de una parte del sistema?

Si la respuesta es sí, deberá considerarse extraerla a un componente.

Si la respuesta es no, podrá mantenerse dentro de la vista.

---

## 6. GitHub Projects

GitHub Projects será utilizado como herramienta oficial para administrar el trabajo del equipo.

Toda tarea de desarrollo deberá aparecer primero en GitHub Projects.

Cada tarea deberá tener como mínimo:

* Título claro.
* Descripción.
* Responsable.
* Estado.
* Relación con la funcionalidad que implementa.

Se utilizarán inicialmente los estados:

```text
Backlog
Todo
In Progress
In Review
Done
```

### Backlog

Trabajo identificado pero todavía no priorizado.

### Todo

Trabajo aprobado y pendiente por comenzar.

### In Progress

Trabajo que actualmente está desarrollando un integrante.

Cada integrante deberá mantener actualizado este estado para que los demás sepan en qué está trabajando.

### In Review

La implementación está terminada pero debe revisarse antes de considerarse completada.

### Done

La tarea fue terminada, revisada y cumple las reglas del proyecto.

---

## 7. Regla para iniciar una tarea

Antes de comenzar a programar, el integrante deberá:

1. Buscar la tarea en GitHub Projects.
2. Asignarse como responsable.
3. Cambiar su estado a `In Progress`.
4. Revisar esta documentación.
5. Identificar qué archivos deberá modificar.
6. Verificar si ya existen componentes, servicios o funciones reutilizables.

---

## 8. Regla antes del push

Antes de realizar un `push`, el integrante deberá comprobar:

* El proyecto ejecuta correctamente.
* No existen errores de TypeScript.
* No quedaron imports sin utilizar.
* No se utilizó `any` innecesariamente.
* Los métodos tienen contratos correctamente tipados.
* No se duplicó lógica existente.
* Las vistas delegan la lógica correspondiente a servicios.
* Se utilizaron stores correctamente.
* No existe acceso innecesario a LocalStorage desde vistas.
* Las rutas están correctamente declaradas.
* Se utilizó `RouterLink` para navegación interna.
* Los nombres respetan las convenciones.
* Los archivos fueron formateados con Prettier.

Finalmente deberá ejecutar:

```bash
npm run format
```

y volver a probar la aplicación.

---

## 9. Revisión de código

Todo integrante que revise código deberá utilizar esta documentación como referencia objetiva.

Si un `push`, commit o Pull Request no cumple las reglas de:

* **Guía de estilo de programación**, o
* **Reglas de programación**,

no se deberá discutir únicamente con base en preferencias personales.

El integrante deberá indicar la regla incumplida y remitir al autor a esta documentación.

Ejemplo:

> Este cambio utiliza lógica de LocalStorage directamente desde la vista. Según la sección “Reglas para LocalStorage”, la persistencia debe estar centralizada. Por favor realizar el ajuste antes de integrar el cambio.

---

## 10. Regla de consistencia

Si existen varias soluciones técnicamente correctas, se deberá preferir:

1. La utilizada en los tutoriales del curso.
2. La utilizada actualmente por el proyecto.
3. La que mantenga mejor la consistencia con el resto del código.

No se introducirá una arquitectura más compleja únicamente porque sea utilizada en proyectos empresariales más grandes.

La prioridad será mantener un código limpio, coherente, entendible y apropiado para el alcance del proyecto.

