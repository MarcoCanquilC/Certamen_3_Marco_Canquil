# Certamen 3 - Marco Canquil

Proyecto React con Vite. Usa npm como gestor de dependencias.

Las instrucciones de estructura y trabajo del frontend estan en `AGENTS.md`.
El backend se mantiene en un repositorio separado.

## Ejecutar en otro PC

Instala Node.js 24 LTS (incluye npm) y Git. Luego ejecuta:

```sh
git clone https://github.com/MarcoCanquilC/Certamen_3_Marco_Canquil.git
cd Certamen_3_Marco_Canquil
npm ci
npm run dev
```

Abre http://localhost:3001. El frontend usa el puerto 3001 y el backend el 3000. Para detenerlo, presiona Ctrl+C.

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
