# Guía de desarrollo

## 1. Análisis inicial

Antes de comenzar:

- Revisar el enunciado y la estructura existente del proyecto.
- Identificar los archivos, componentes y configuraciones disponibles.
- Revisar las dependencias instaladas.
- Determinar qué archivos deben reutilizarse, modificarse o crearse.
- Conservar la estructura existente siempre que sea adecuada.

Utilizar como referencia los ejercicios de React, Provider y BFF
desarrollados en clases, especialmente el proyecto KFCMac.

## 2. Principios de desarrollo

- Implementar únicamente lo solicitado.
- Mantener una lógica sencilla, directa y legible.
- Seguir los patrones y tecnologías utilizados en clases.
- Evitar archivos, dependencias y abstracciones innecesarias.
- No agregar validaciones, alertas ni funcionalidades no solicitadas.
- Mantener el nivel de complejidad de los ejercicios del profesor.

## 3. Frontend

Utilizar React con JavaScript, JSX y Vite.

Respetar las dependencias disponibles, incluyendo Material UI,
Bootstrap y Emotion.

### Estructura de referencia

src/
├── assets/
├── components/
│   ├── AlgoCard.jsx
│   └── AlgoForm.jsx
├── containers/
│   └── AlgoContainer.jsx
├── providers/
│   └── AlgoProvider.jsx
├── App.jsx
├── main.jsx
└── index.css

Revisar primero la estructura existente.

Adaptar los nombres de los archivos según la entidad solicitada.
Crear componentes adicionales solamente cuando sean necesarios.

### Components

- Representar la interfaz visual.
- Recibir datos y funciones mediante props.
- Utilizar JSX y los eventos propios de React.
- Evitar solicitudes HTTP y lógica de negocio innecesaria.
- Utilizar estado local cuando corresponda.

### Containers

- Coordinar los componentes presentacionales.
- Consumir el contexto mediante useContext.
- Administrar la lógica de interacción.
- Entregar información y funciones mediante props.
- Evitar duplicar la lógica del Provider.

### Providers

Seguir el patrón Provider enseñado en clases:

- Crear el contexto mediante createContext.
- Administrar el estado compartido mediante useState.
- Implementar las funciones que administran los datos.
- Utilizar useEffect para la carga inicial cuando corresponda.
- Exponer datos y funciones mediante Context.Provider.
- Mantener el contexto y el Provider en el mismo archivo.
- Actualizar el estado mediante sus setters.

Referencia básica:

```jsx
import { createContext, useState } from 'react';

export const AlgoContext = createContext();

export function AlgoProvider({ children }) {

    const [algos, setAlgos] = useState([]);

    return (
        <AlgoContext.Provider value={{ algos, setAlgos }}>
            {children}
        </AlgoContext.Provider>
    );
}
```

Consumir el contexto desde los componentes correspondientes:

```jsx
const { algos } = useContext(AlgoContext);
```

Utilizar las operaciones propias de JavaScript cuando corresponda:

- map: recorrer, representar o transformar elementos.
- filter: filtrar o eliminar elementos.
- spread (...): copiar y actualizar arreglos u objetos.

No modificar directamente el estado.

### App.jsx

Organizar los componentes principales y envolverlos con
el Provider correspondiente.

### main.jsx

Inicializar React mediante createRoot e importar los estilos
globales necesarios.

## 4. Comunicación con el BFF

Mantener el flujo:

Frontend -> BFF -> API externa

- El frontend debe consumir los endpoints del BFF.
- Utilizar rutas relativas en las solicitudes.
- Revisar y configurar el proxy de Vite cuando sea necesario.
- Centralizar las solicitudes HTTP en el Provider cuando
  la implementación sea sencilla.
- Utilizar fetch y async/await.
- No consultar directamente la API externa desde React.

Referencia:

```js
const response = await fetch('/pedidos');
const pedidos = await response.json();
```

Configuración de referencia en vite.config.js:

```js
server: {
    proxy: {
        '/pedidos': 'http://localhost:3000'
    }
}
```

Adaptar las rutas y puertos según el proyecto.

## 5. BFF

Utilizar NestJS con TypeScript y Axios, siguiendo la organización
del proyecto KFCMac del profesor.

Si el BFF ya existe, conservar su estructura.
Si no existe y es requerido, inicializarlo mediante Nest CLI.

### Estructura de referencia

src/
├── dto/
│   ├── pedido.ts
│   └── pedido-api.ts
├── pedidos/
│   ├── pedidos.controller.ts
│   └── pedidos.service.ts
├── utils/
│   └── pedidos-mapper.ts
├── app.module.ts
└── main.ts

Los nombres corresponden al ejercicio KFCMac y deben adaptarse
a la entidad del certamen.

### Controller

- Definir las rutas mediante @Controller.
- Utilizar los decoradores HTTP correspondientes.
- Recibir el Service mediante inyección de dependencias.
- Obtener los datos mediante el Service.
- Transformar los datos mediante el Mapper cuando corresponda.
- Retornar el resultado al frontend.

Referencia del ejercicio KFCMac:

```ts
@Controller('pedidos')
export class PedidosController {

    constructor(
        private readonly pedidosService: PedidosService
    ) {
    }

    @Get('/')
    async getPedidos(): Promise<Pedido[]> {

        const pedidosApi = await this.pedidosService.getPedidos();

        const mapper = new PedidosMapper();

        const pedidos = pedidosApi.map(
            pa => mapper.toPedido(pa)
        );

        return pedidos;
    }
}
```

Implementar únicamente los endpoints solicitados.

Utilizar @Body, @Param y @Query cuando sea necesario recibir
datos desde una solicitud.

### Service

- Utilizar @Injectable.
- Consumir la API externa mediante Axios.
- Utilizar async/await y try/catch.
- Tipar las respuestas mediante los DTO correspondientes.
- Retornar los datos obtenidos de la respuesta.
- Retornar un arreglo vacío si falla una consulta de listado,
  siguiendo el ejercicio del profesor.

Referencia del ejercicio KFCMac:

```ts
@Injectable()
export class PedidosService {

    async getPedidos(): Promise<PedidoApi[]> {

        try {

            const pedidosApi = await axios.get<PedidoApi[]>(
                'http://localhost:3001/api/pedidos'
            );

            return pedidosApi.data;

        } catch (ex) {

            return [];
        }
    }
}
```

### DTO

- Definir las estructuras de datos mediante clases simples.
- Diferenciar los datos externos de los datos requeridos
  por el frontend cuando corresponda.
- Utilizar tipos explícitos de TypeScript.
- Incluir los atributos necesarios según el enunciado.

Referencia:

```ts
export class Pedido {

    nombre: string;
    total: number;
    tipo: string;
    medioPago: string;
}
```

El DTO externo puede contener atributos adicionales que no
necesariamente deben entregarse al frontend.

### Mapper

- Transformar los datos de un DTO a otro.
- Crear una instancia del DTO de destino.
- Asignar directamente sus propiedades.
- Aplicar transformaciones cuando sean necesarias.
- Retornar el objeto resultante.

Referencia del ejercicio KFCMac:

```ts
export class PedidosMapper {

    public toPedido(pedidoApi: PedidoApi): Pedido {

        const pedido = new Pedido();

        pedido.nombre = pedidoApi?.nombreCliente;
        pedido.tipo = pedidoApi?.tipoPedido?.toLowerCase();
        pedido.total = pedidoApi?.total;
        pedido.medioPago = pedidoApi?.medioPago;

        return pedido;
    }
}
```

Utilizar optional chaining (?.) y transformaciones de datos
cuando sean necesarias.

No incorporar lógica de negocio ni solicitudes HTTP al Mapper.

### app.module.ts

Registrar los Controllers y Services correspondientes,
siguiendo la configuración del profesor.

Referencia:

```ts
@Module({
    imports: [],
    controllers: [AppController, PedidosController],
    providers: [AppService, PedidosService],
})
export class AppModule {
}
```

### main.ts

Inicializar NestJS y mantener la configuración del puerto
y CORS cuando corresponda.

Referencia del profesor:

```ts
async function bootstrap() {

    const app = await NestFactory.create(AppModule);

    app.enableCors();

    await app.listen(process.env.PORT ?? 3000);
}

void bootstrap();
```

## 6. Nomenclatura

Utilizar nombres relacionados con la entidad correspondiente.

Mantener las convenciones utilizadas en el ejercicio KFCMac:

Archivos React:
- PedidoCard.jsx
- PedidoForm.jsx
- PedidoContainer.jsx
- PedidoProvider.jsx

Archivos NestJS:
- pedido.ts
- pedido-api.ts
- pedidos.controller.ts
- pedidos.service.ts
- pedidos-mapper.ts

Clases:
- Pedido
- PedidoApi
- PedidosController
- PedidosService
- PedidosMapper

Funciones:
- getPedidos()
- createPedido()
- toPedido()

Para otras operaciones, mantener la misma convención:

- getPedido()
- updatePedido()
- deletePedido()

Adaptar los nombres a la entidad correspondiente y utilizar
solamente las operaciones requeridas.

## 7. Métodos HTTP

Utilizar los métodos correspondientes a cada operación:

- GET: consultar información.
- POST: crear un recurso.
- PUT: reemplazar un recurso.
- PATCH: actualizar parcialmente.
- DELETE: eliminar un recurso.

No implementar endpoints que no hayan sido solicitados.

Respetar la semántica e idempotencia de cada método.

## 8. Estilo del código

- Escribir código limpio, ordenado y legible.
- Mantener una indentación consistente.
- Separar imports, estados, funciones y retornos.
- Utilizar líneas en blanco entre bloques de código.
- Utilizar nombres descriptivos.
- Utilizar PascalCase para componentes y clases.
- Utilizar camelCase para variables y funciones.
- Evitar código comprimido en una sola línea.
- Evitar expresiones y condiciones innecesariamente complejas.
- Eliminar código e imports sin utilizar.
- Mantener los tipos de TypeScript cuando corresponda.

Organizar preferentemente los componentes en el siguiente orden:

1. Imports.
2. Estados y hooks.
3. Efectos.
4. Funciones.
5. Retorno del JSX.

## 9. Simplicidad

No incorporar herramientas o patrones adicionales si el problema
puede resolverse utilizando lo enseñado en clases.

Evitar introducir innecesariamente:

- Redux o Zustand.
- Hooks personalizados.
- Repositorios.
- Casos de uso.
- Arquitecturas complejas.
- Bases de datos u ORM.
- Autenticación.
- Optimizaciones prematuras.

Los ejemplos de esta guía son referencias de implementación,
no funcionalidades que deban agregarse automáticamente.

Al finalizar, verificar el funcionamiento de lo solicitado
y entregar un resumen breve de los cambios.

## 10. Referencias

- Proyecto KFCMac BFF:
  https://github.com/saferayar/kfcmacbff

- React:
  https://react.dev/

- NestJS:
  https://docs.nestjs.com/

- Vite:
  https://vite.dev/

- Presentaciones de clases:
  3_React.pdf
  4_ReactProvider.pdf
  EjercicioReactProvider.pdf