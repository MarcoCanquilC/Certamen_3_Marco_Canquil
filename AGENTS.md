# Instrucciones de trabajo del frontend

## Alcance

Este repositorio contiene solamente el frontend: React con JavaScript, JSX y Vite.
Seguir los ejercicios de React y Provider desarrollados en clases.
Conservar Material UI, Bootstrap y Emotion como dependencias disponibles.
El backend BFF esta en otro repositorio.

La base tiene archivos genericos Algo y muestra `Hola mundo` en App.
No completar los esqueletos ni agregar funcionalidades hasta que se soliciten.

## Antes de modificar

- Leer el enunciado y revisar los archivos existentes y `package.json`.
- Reutilizar la estructura y modificar la menor cantidad de archivos posible.
- Implementar solo lo solicitado, sin refactorizaciones ajenas al cambio.
- Adaptar los nombres Algo a la entidad del enunciado cuando corresponda.
- No inventar campos, endpoints, datos ni funcionalidades.

## Estructura actual

```text
src/
  assets/
  components/
    AlgoCard.jsx
    AlgoForm.jsx
    AlgoLsit.jsx
  containers/
    AlgoContainer.jsx
  providers/
    AlgoProvider.jsx
  services/
    algoService.js
  App.jsx
  main.jsx
  index.css
```

`AlgoLsit.jsx` es el nombre actual del archivo; revisar sus imports si se renombra.
Crear componentes o archivos adicionales solo cuando sean necesarios.

## Responsabilidades y flujo

- **Components:** representar la interfaz, recibir datos y funciones mediante
  props y usar eventos de React. Usar estado local cuando corresponda.
  Evitar solicitudes HTTP y logica de negocio en componentes visuales.
- **Containers:** consumir el contexto con `useContext`, coordinar componentes
  y entregarles datos y funciones mediante props. No duplicar el estado ni
  las operaciones del Provider.
- **Providers:** mantener el contexto y el Provider en el mismo archivo.
  Crear el contexto con `createContext`, administrar el estado compartido con
  `useState` y exponer datos y funciones mediante `Context.Provider`.
  Usar `useEffect` para la carga inicial cuando corresponda.
- **Services:** la carpeta ya existe. Reutilizarla si se necesita separar una
  solicitud HTTP; para una implementacion sencilla puede quedar en el Provider,
  como indica la guia de clases. No duplicar solicitudes ni agregar otra capa.
- **App.jsx:** organizar la pantalla y envolver los componentes con el Provider
  correspondiente cuando se utilice contexto.
- **main.jsx:** conservar el montaje mediante `createRoot` y los estilos globales.
- **index.css y assets:** mantener los estilos y recursos de la interfaz.

El Provider administra los datos; el Container los consume y pasa props a
los componentes. Los eventos invocan funciones que actualizan el estado.
Usar setters, `map`, `filter` y spread cuando corresponda; no modificar
directamente los arreglos u objetos del estado.

## Comunicacion con el BFF

- Consultar el BFF desde el frontend con `fetch` y `async/await`.
- Usar rutas relativas y configurar el proxy en `vite.config.js` cuando haga falta.
- Definir rutas y destino del proxy segun el backend real y el enunciado.
- No consultar directamente la API externa ni agregar NestJS o Axios del backend
  a este proyecto.
- Mantener las solicitudes en el Provider o en el Service existente segun la
  necesidad, con una unica implementacion de cada operacion.
- Las rutas todavia no estan definidas; no configurar conexiones ficticias.

## Simplicidad y formato

- Escribir codigo sencillo, directo y legible, al nivel de los ejercicios.
- Conservar la indentacion del archivo; en archivos nuevos usar 2 espacios.
  No mezclar tabulaciones y espacios.
- Separar imports, estado, efectos, funciones y retorno JSX con lineas en blanco.
- Usar espacios alrededor de operadores y despues de comas; no comprimir codigo.
- Usar PascalCase para componentes y camelCase para variables y funciones.
- Mantener nombres descriptivos, imports necesarios y comentarios breves utiles.
- No convertir el proyecto a TypeScript ni agregar librerias sin necesidad.
- Evitar Redux, Zustand, hooks personalizados, capas y abstracciones innecesarias.
- No agregar validaciones, alertas, autenticacion, pantallas ni optimizaciones
  salvo que lo solicitado las requiera.
- No reformatear todo el repositorio por un cambio pequeno.

## Verificacion

Para instalar y trabajar: `npm ci` y `npm run dev`.
Abrir http://localhost:3001. Vite usa el puerto 3001; el backend usa el 3000.

Despues de cambios de codigo, ejecutar `npm run build` y `npm run lint`.
Comprobar la interfaz y las interacciones afectadas cuando corresponda.
No instalar un framework de pruebas para cambios simples ni crear pruebas de relleno.
Para cambios solo de documentacion, revisar rutas, referencias y contenido.

Al terminar, resumir los cambios, lo comprobado y lo que quede pendiente.
