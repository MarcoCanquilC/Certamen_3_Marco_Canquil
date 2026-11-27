# Certamen 3 - Marco Canquil

Proyecto React con Vite. Usa npm como gestor de dependencias.

## Ejecutar en otro PC

Instala Node.js 24 LTS (incluye npm) y Git. Luego ejecuta:

```sh
git clone https://github.com/MarcoCanquilC/Certamen_3_Marco_Canquil.git
cd Certamen_3_Marco_Canquil
npm ci
npm run dev
```

Abre la direccion que indique Vite en la terminal. Para detenerlo, presiona Ctrl+C.

En los siguientes inicios solo necesitas entrar a la carpeta y ejecutar `npm run dev`.
Si cambian las dependencias despues de un `git pull`, vuelve a ejecutar
`npm ci`.

## Comandos

- `npm run dev`: inicia el servidor de desarrollo.
- `npm run build`: genera la compilacion en `dist`.
- `npm run preview`: permite revisar la compilacion despues de `npm run build`.
- `npm run lint`: revisa el codigo con ESLint.

No hay un script `start` configurado.

`node_modules` y `dist` estan excluidos de Git mediante `.gitignore`.
El archivo `package-lock.json` se incluye para reproducir las versiones de las dependencias.
