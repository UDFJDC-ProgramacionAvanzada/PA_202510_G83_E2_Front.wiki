### 1. **Buscar proveedores por categoría**

| **Elemento**              | **Descripción**                                                                                         |
|---------------------------|---------------------------------------------------------------------------------------------------------|
| **Buscar proveedores por categoría** | Como usuario quiero buscar proveedores según la categoría en la que trabajan para encontrar rápidamente al adecuado. |
| **Criterios de aceptación**| - **Comprobar** que los proveedores se pueden buscar por categorías predefinidas. <br> - **Demostrar** que los resultados de la búsqueda se muestran en menos de 3 segundos. <br> - **Verificar** que cuando el usuario selecciona una categoría, se muestran proveedores relevantes a esa categoría. <br> - **Dado que** el usuario está en la pantalla de búsqueda y adicionalmente ha seleccionado una categoría, **cuando** el usuario realiza la búsqueda, **entonces** se mostrarán los proveedores de esa categoría en menos de 3 segundos. |

---

### 2. **Filtrar proveedores por ubicación**

| **Elemento**              | **Descripción**                                                                                         |
|---------------------------|---------------------------------------------------------------------------------------------------------|
| **Filtrar proveedores por ubicación** | Como usuario quiero filtrar proveedores por ubicación para encontrar personas cerca de mí.              |
| **Criterios de aceptación**| - **Comprobar** que el sistema permite filtrar por ubicación. <br> - **Demostrar** que los resultados muestran la distancia de los proveedores. <br> - **Verificar** que cuando el usuario aplica el filtro de ubicación, los proveedores cercanos aparecen primero. <br> - **Dado que** el usuario ha habilitado la geolocalización y adicionalmente ha seleccionado el filtro de ubicación, **cuando** el usuario realiza la búsqueda, **entonces** los proveedores cercanos aparecerán en los primeros resultados y la distancia será precisa dentro de 1 km. |

---

### 3. **Guardar perfiles de proveedores en favoritos**

| **Elemento**              | **Descripción**                                                                                         |
|---------------------------|---------------------------------------------------------------------------------------------------------|
| **Guardar perfiles de proveedores en favoritos** | Como usuario quiero guardar perfiles de proveedores en una lista de favoritos para contactarlos después.  |
| **Criterios de aceptación**| - **Comprobar** que el sistema permite agregar y eliminar proveedores de la lista de favoritos. <br> - **Demostrar** que los proveedores guardados permanecen en la lista de favoritos del usuario. <br> - **Verificar** que cuando el usuario guarda un proveedor, este aparece en su lista de favoritos. <br> - **Dado que** el usuario está viendo el perfil de un proveedor y adicionalmente está en la vista de favoritos, **cuando** el usuario hace clic en "Agregar a favoritos", **entonces** el proveedor debe añadirse a la lista de favoritos del usuario. |

---

### 4. **Buscar proveedores mediante palabras clave**

| **Elemento**              | **Descripción**                                                                                         |
|---------------------------|---------------------------------------------------------------------------------------------------------|
| **Buscar proveedores mediante palabras clave** | Como usuario quiero buscar proveedores usando palabras clave para encontrar habilidades específicas.     |
| **Criterios de aceptación**| - **Comprobar** que el sistema permite realizar búsquedas por palabras clave. <br> - **Demostrar** que los resultados de búsqueda son relevantes según las palabras clave ingresadas. <br> - **Verificar** que cuando el usuario ingresa una palabra clave, se muestran proveedores con las habilidades correspondientes. <br> - **Dado que** el usuario está en la pantalla de búsqueda y adicionalmente ha escrito una palabra clave, **cuando** el usuario hace la búsqueda, **entonces** los proveedores con habilidades relacionadas a la palabra clave deben aparecer en los resultados de búsqueda. |

---

### 5. **Reportar perfiles falsos o con información incorrecta**

| **Elemento**              | **Descripción**                                                                                         |
|---------------------------|---------------------------------------------------------------------------------------------------------|
| **Reportar perfiles falsos o con información incorrecta** | Como usuario quiero poder reportar perfiles falsos o con información incorrecta para mantener la confiabilidad de la plataforma. |
| **Criterios de aceptación**| - **Comprobar** que el sistema permite reportar perfiles falsos o con información incorrecta. <br> - **Demostrar** que los reportes se almacenan correctamente y se procesan en un plazo adecuado. <br> - **Verificar** que cuando el usuario reporta un perfil, este se marca para revisión. <br> - **Dado que** el usuario está visualizando un perfil y adicionalmente tiene la opción de reportar, **cuando** el usuario hace clic en "Reportar", **entonces** el perfil será marcado para revisión y el reporte será procesado dentro de un plazo de 48 horas. |

### 6. **Guardar perfiles de proveedores en favoritos**

| **Elemento**              | **Descripción**                                                                                         |
|---------------------------|---------------------------------------------------------------------------------------------------------|
| **Guardar perfiles de proveedores en favoritos** | Como usuario quiero guardar perfiles de proveedores en una lista de favoritos para contactarlos después. |
| **Criterios de aceptación**| - **Comprobar** que el sistema permite agregar y eliminar proveedores de la lista de favoritos. <br> - **Demostrar** que los proveedores guardados permanecen en la lista de favoritos del usuario. <br> - **Verificar** que cuando el usuario guarda un proveedor, este aparece en su lista de favoritos. <br> - **Dado que** el usuario está viendo el perfil de un proveedor, **cuando** el usuario selecciona la opción de guardar en favoritos, **entonces** el proveedor debe añadirse a la lista de favoritos del usuario. |

---

### 7. **Ver datos de contacto en perfiles de proveedores**

| **Elemento**              | **Descripción**                                                                                         |
|---------------------------|---------------------------------------------------------------------------------------------------------|
| **Ver datos de contacto en perfiles de proveedores** | Como usuario quiero ver los datos de contacto de los proveedores en su perfil para comunicarme con ellos directamente. |
| **Criterios de aceptación**| - **Comprobar** que los datos de contacto son visibles para usuarios registrados. <br> - **Demostrar** que los datos de contacto incluyen al menos un método de comunicación. <br> - **Verificar** que cuando el usuario accede a un perfil, puede ver la información de contacto. <br> - **Dado que** el usuario está viendo un perfil de proveedor, **cuando** el usuario solicita ver los datos de contacto, **entonces** el sistema muestra la información completa de contacto. |

---

### 8. **Buscar proveedores mediante palabras clave**

| **Elemento**              | **Descripción**                                                                                         |
|---------------------------|---------------------------------------------------------------------------------------------------------|
| **Buscar proveedores mediante palabras clave** | Como usuario quiero poder buscar proveedores mediante palabras clave para encontrar personas con habilidades específicas. |
| **Criterios de aceptación**| - **Comprobar** que el sistema permite realizar búsquedas por palabras clave. <br> - **Demostrar** que los resultados de búsqueda son relevantes según las palabras clave ingresadas. <br> - **Verificar** que cuando el usuario ingresa una palabra clave, se muestran proveedores con las habilidades correspondientes. <br> - **Dado que** el usuario está en la pantalla de búsqueda, **cuando** el usuario ingresa una palabra clave y realiza la búsqueda, **entonces** los proveedores con habilidades relacionadas deben aparecer en los resultados. |

---

### 9. **Ver imágenes de trabajos en perfiles de proveedores**

| **Elemento**              | **Descripción**                                                                                         |
|---------------------------|---------------------------------------------------------------------------------------------------------|
| **Ver imágenes de trabajos en perfiles de proveedores** | Como usuario quiero que los perfiles de los proveedores muestren imágenes de su trabajo para evaluar su calidad antes de contactarlos. |
| **Criterios de aceptación**| - **Comprobar** que los proveedores pueden subir imágenes de sus trabajos. <br> - **Demostrar** que las imágenes se muestran correctamente en los perfiles. <br> - **Verificar** que cuando el usuario accede a un perfil, puede ver la galería de trabajos. <br> - **Dado que** el usuario está viendo un perfil de proveedor, **cuando** el usuario accede a la sección de trabajos anteriores, **entonces** el sistema muestra las imágenes de trabajos realizados. |

---

### 10. **Recibir sugerencias de categorías populares**

| **Elemento**              | **Descripción**                                                                                         |
|---------------------------|---------------------------------------------------------------------------------------------------------|
| **Recibir sugerencias de categorías populares** | Como usuario quiero recibir sugerencias de categorías populares para descubrir servicios que podrían serme útiles. |
| **Criterios de aceptación**| - **Comprobar** que el sistema muestra categorías sugeridas basadas en popularidad. <br> - **Demostrar** que las sugerencias se actualizan periódicamente. <br> - **Verificar** que cuando el usuario accede a la página principal, ve categorías sugeridas. <br> - **Dado que** el usuario ingresa a la plataforma, **cuando** el sistema carga la página principal, **entonces** muestra al menos tres categorías populares como sugerencia. |

---

### 11. **Crear un perfil profesional**

| **Elemento**              | **Descripción**                                                                                         |
|---------------------------|---------------------------------------------------------------------------------------------------------|
| **Crear un perfil profesional** | Como proveedor de servicio quiero crear un perfil profesional donde pueda describir mis habilidades y experiencia para atraer clientes. |
| **Criterios de aceptación**| - **Comprobar** que el sistema permite a los proveedores crear perfiles completos. <br> - **Demostrar** que los perfiles incluyen secciones para habilidades, experiencia y servicios. <br> - **Verificar** que cuando un proveedor completa su perfil, este se hace visible para los usuarios. <br> - **Dado que** un proveedor está registrando su perfil, **cuando** completa todos los campos obligatorios y guarda, **entonces** el sistema publica el perfil y lo hace visible. |