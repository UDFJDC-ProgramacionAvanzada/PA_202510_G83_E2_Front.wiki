### 1. **Buscar proveedores por categoría**

| **Elemento**              | **Descripción**                                                                                         |
|---------------------------|---------------------------------------------------------------------------------------------------------|
| **Buscar proveedores por categoría** | Como usuario quiero buscar proveedores según la categoría en la que trabajan para encontrar rápidamente al adecuado. |
| **Criterios de aceptación**| - **Comprobar** que los proveedores se pueden buscar por categorías predefinidas.                          |
|                           | - **Demostrar** que los resultados de la búsqueda se muestran en menos de 3 segundos.                    |
|                           | - **Verificar** que cuando el usuario selecciona una categoría, se muestran proveedores relevantes a esa categoría. |
|                           | - **Dado que** el usuario está en la pantalla de búsqueda y adicionalmente ha seleccionado una categoría, **cuando** el usuario realiza la búsqueda, **entonces** se mostrarán los proveedores de esa categoría en menos de 3 segundos. |

---

### 2. **Filtrar proveedores por ubicación**

| **Elemento**              | **Descripción**                                                                                         |
|---------------------------|---------------------------------------------------------------------------------------------------------|
| **Filtrar proveedores por ubicación** | Como usuario quiero filtrar proveedores por ubicación para encontrar personas cerca de mí.              |
| **Criterios de aceptación**| - **Comprobar** que el sistema permite filtrar por ubicación.                                            |
|                           | - **Demostrar** que los resultados muestran la distancia de los proveedores.                             |
|                           | - **Verificar** que cuando el usuario aplica el filtro de ubicación, los proveedores cercanos aparecen primero. |
|                           | - **Dado que** el usuario ha habilitado la geolocalización y adicionalmente ha seleccionado el filtro de ubicación, **cuando** el usuario realiza la búsqueda, **entonces** los proveedores cercanos aparecerán en los primeros resultados y la distancia será precisa dentro de 1 km. |

---

### 3. **Guardar perfiles de proveedores en favoritos**

| **Elemento**              | **Descripción**                                                                                         |
|---------------------------|---------------------------------------------------------------------------------------------------------|
| **Guardar perfiles de proveedores en favoritos** | Como usuario quiero guardar perfiles de proveedores en una lista de favoritos para contactarlos después.  |
| **Criterios de aceptación**| - **Comprobar** que el sistema permite agregar y eliminar proveedores de la lista de favoritos.           |
|                           | - **Demostrar** que los proveedores guardados permanecen en la lista de favoritos del usuario.            |
|                           | - **Verificar** que cuando el usuario guarda un proveedor, este aparece en su lista de favoritos.        |
|                           | - **Dado que** el usuario está viendo el perfil de un proveedor y adicionalmente está en la vista de favoritos, **cuando** el usuario hace clic en "Agregar a favoritos", **entonces** el proveedor debe añadirse a la lista de favoritos del usuario. |

---

### 4. **Buscar proveedores mediante palabras clave**

| **Elemento**              | **Descripción**                                                                                         |
|---------------------------|---------------------------------------------------------------------------------------------------------|
| **Buscar proveedores mediante palabras clave** | Como usuario quiero buscar proveedores usando palabras clave para encontrar habilidades específicas.     |
| **Criterios de aceptación**| - **Comprobar** que el sistema permite realizar búsquedas por palabras clave.                            |
|                           | - **Demostrar** que los resultados de búsqueda son relevantes según las palabras clave ingresadas.        |
|                           | - **Verificar** que cuando el usuario ingresa una palabra clave, se muestran proveedores con las habilidades correspondientes. |
|                           | - **Dado que** el usuario está en la pantalla de búsqueda y adicionalmente ha escrito una palabra clave, **cuando** el usuario hace la búsqueda, **entonces** los proveedores con habilidades relacionadas a la palabra clave deben aparecer en los resultados de búsqueda. |

---

### 5. **Reportar perfiles falsos o con información incorrecta**

| **Elemento**              | **Descripción**                                                                                         |
|---------------------------|---------------------------------------------------------------------------------------------------------|
| **Reportar perfiles falsos o con información incorrecta** | Como usuario quiero poder reportar perfiles falsos o con información incorrecta para mantener la confiabilidad de la plataforma. |
| **Criterios de aceptación**| - **Comprobar** que el sistema permite reportar perfiles falsos o con información incorrecta.           |
|                           | - **Demostrar** que los reportes se almacenan correctamente y se procesan en un plazo adecuado.           |
|                           | - **Verificar** que cuando el usuario reporta un perfil, este se marca para revisión.                    |
|                           | - **Dado que** el usuario está visualizando un perfil y adicionalmente tiene la opción de reportar, **cuando** el usuario hace clic en "Reportar", **entonces** el perfil será marcado para revisión y el reporte será procesado dentro de un plazo de 48 horas. |
