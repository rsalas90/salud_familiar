# Salud familiar

App personal para llevar en el móvil:

- **Regla**: calendario, predicción con tu historial, días fértiles, y embarazos y pérdidas para que no estropeen la predicción.
- **Mi peso**: registro y gráfica de evolución (3 meses, 1 año o todo).
- **Analíticas**: subes el PDF o una foto, la app saca los valores en el propio móvil y guarda el archivo. Gráfica de cada valor.
- **Leo** y **Lucas**: peso y altura con su edad en cada medida y gráficas de evolución.

Los datos se guardan en Firebase (proyecto **Salud**, el mismo que la app *Mi salud*), en un apartado separado que solo puede ver tu cuenta.

## Publicarla

1. En GitHub crea un repositorio nuevo, por ejemplo `SaludFamiliar`.
2. Sube estos 9 archivos sueltos y pulsa **Commit changes**.
3. **Settings › Pages** › rama **main**, carpeta **/ (root)** › **Save**.
4. La dirección será `https://rsalas90.github.io/SaludFamiliar/`. Ábrela en el iPhone con Safari › **Compartir** › **Añadir a pantalla de inicio**.

## Firebase

No hay que crear nada nuevo: el inicio de sesión con Google y el dominio `rsalas90.github.io` ya están configurados en el proyecto *Salud*.
Solo hay que **sustituir las reglas** de Firestore (pestaña **Reglas**) por las de `reglas-firestore.txt` y pulsar **Publicar**. Esas reglas incluyen las de *Mi salud* y las de esta app, así que las dos siguen funcionando.

## Traer tus datos de *Mi salud*

En *Mi salud*: **Inicio › Copia de seguridad › Descargar copia**.
En *Salud familiar*: **Inicio › Cargar una copia** › elige ese archivo › **Restaurar esta copia**.
Se traen tus reglas, embarazos, peso y analíticas (con sus archivos). Hazlo al principio, antes de apuntar nada nuevo, porque restaurar sustituye lo que haya.

## Copias de seguridad

Aunque todo está en la nube, descarga una copia de vez en cuando desde **Inicio › Copia de seguridad**.

## Aviso

La app sirve para registrar y ver la evolución; no sustituye la valoración del médico o del pediatra. La predicción de la regla y los días fértiles es orientativa y no sirve como método anticonceptivo.
