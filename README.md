# NutriBot · Chatbot RAG de atención al cliente para el sector agropecuario

NutriBot es un asistente virtual que responde las consultas de los clientes de **Battilana Nutrición**, empresa de alimento balanceado para animales: productos, fichas técnicas (proteína, calcio, energía...), precios y cómo comprar. Las respuestas salen de los documentos oficiales de la empresa, usando **RAG** (*Retrieval-Augmented Generation*) con un modelo de lenguaje que corre **en local**.

Cuando el bot no tiene información confiable, **no inventa**: deriva al cliente a un asesor por WhatsApp o, fuera del horario de atención, le pide sus datos para que lo contacten.

El proyecto se desarrolló con **Scrum en 4 sprints**, organizado en historias de usuario (HU01–HU13). Los defectos encontrados en pruebas se registraron como DEF-01 a DEF-21 y se citan en el código donde se corrigieron.

## Funcionalidades

**Para el cliente** (público, sin cuenta):
- Chat con memoria de conversación: entiende preguntas de seguimiento ("¿y cuánto cuesta?") y pedidos de reformulación ("explícalo más simple").
- Consulta de precios y de datos técnicos de los productos.
- Botón para hablar con un asesor por WhatsApp, según el horario de atención.
- Formulario para dejar sus datos cuando no hay asesor disponible.
- Valoración de cada respuesta (útil o no útil).
- Widget embebible: una sola línea de `<script>` agrega el chat a cualquier web.

**Para el personal** (con inicio de sesión):
- **Base de conocimiento** (ADMIN): sube, actualiza y elimina documentos (PDF, Word, TXT, CSV, MD, HTML).
- **Consultas pendientes** (ASESOR, ADMIN): clientes que dejaron sus datos, cambio de estado y exportación a Excel.
- **Clasificación y derivación** (ASESOR, ADMIN): conversaciones que terminaron derivadas a un asesor.
- **Métricas** (ADMIN): volumen de consultas, tiempo de respuesta, tasa de derivación, fiabilidad, satisfacción y precisión, con gráfico diario y exportación a Excel.
- **Revisión** (ADMIN): marca respuestas del bot como correctas o incorrectas para medir su precisión.

## Tecnologías

| Capa | Tecnologías |
|---|---|
| **Backend** | Java 21, Spring Boot 3.5, Spring AI 1.1, Spring Security con JWT, Spring Data JPA, Apache Tika, Apache POI, Lombok |
| **IA (local)** | Ollama con **Mistral** (LLM) y **nomic-embed-text** (embeddings) |
| **Datos** | **Qdrant** (base vectorial), **MySQL 8** (usuarios, documentos, interacciones, consultas) |
| **Frontend** | Angular 19 (componentes standalone, carga diferida de rutas), TypeScript |
| **Pruebas** | JUnit 5 y Mockito (89 pruebas en el backend), Jasmine y Karma (22 en el frontend) |
| **Infraestructura** | Docker Compose para Qdrant y MySQL |

## Cómo funciona

```mermaid
flowchart TD
    A[Pregunta del cliente] --> B{¿Pide un asesor?}
    B -- Sí --> W[Botón de WhatsApp o formulario según el horario]
    B -- No --> C{¿Pregunta por tienda o dirección?}
    C -- Sí --> U[Respuesta oficial fija]
    C -- No --> D{¿Pide reformular?}
    D -- Sí --> R[Responde solo con el historial, sin RAG]
    D -- No --> E[Búsqueda en Qdrant]
    E --> F{¿Hay fragmentos relevantes y el tema existe en la base?}
    F -- No --> W
    F -- Sí --> G{Tipo de consulta}
    G -- Precio --> P[Contexto limitado a la lista de precios y al producto consultado]
    G -- Ficha técnica --> T[Contexto limitado a la ficha del producto]
    G -- General --> N[RAG normal con memoria]
    P --> V{¿Los montos y porcentajes de la respuesta están en las fuentes?}
    T --> V
    N --> V
    V -- No --> W
    V -- Sí --> OK[Respuesta al cliente]
```

Cada consulta se registra con su tiempo de respuesta, el camino que tomó y la acción final. Esos registros alimentan el panel de métricas.

## Estructura del proyecto

```
nutribot/
├── docker-compose.yml        # Qdrant + MySQL
├── .env.example              # Variables de entorno (copiar como .env)
├── SEGURIDAD.md              # Roles, secretos y decisiones de seguridad
├── nutribot-backend/         # API Spring Boot
│   └── src/main/java/com/battilana/nutribot/
│       ├── config/           # ChatClients de Spring AI, CORS, precalentamiento del modelo
│       ├── controller/
│       │   ├── publico/      # /api/public/** (chat, asesor, valoración, registro)
│       │   └── admin/        # /api/admin/** (documentos, métricas, consultas, revisión)
│       ├── security/         # JWT, filtro de autenticación, usuarios iniciales
│       ├── service/          # Chat, ingesta de documentos, métricas, exportación a Excel
│       ├── model/            # Entidades JPA
│       ├── repository/
│       └── dto/
└── nutribot-frontend/        # Aplicación Angular
    ├── public/nutribot.js    # Widget para integrar el chat en otra web
    └── src/app/
        ├── cliente/chat/     # Vista pública del chat
        ├── login/
        ├── admin/            # Panel: dashboard, base de conocimiento, consultas, derivación, métricas
        ├── core/             # Servicios HTTP, autenticación, guards, interceptor
        └── shared/
```

## Requisitos

- Java 21
- Node.js 18.19 o superior (requisito de Angular 19)
- Docker y Docker Compose
- [Ollama](https://ollama.com) instalado en la máquina (de forma nativa, para que use la GPU)
- Recomendado: una GPU con unos 8 GB de VRAM para Mistral. Los embeddings corren en CPU.

## Instalación y ejecución

### 1. Descargar los modelos de IA

```bash
ollama pull mistral
ollama pull nomic-embed-text
```

### 2. Configurar las variables de entorno

En la raíz del proyecto:

```bash
cp .env.example .env
```

Completa los valores en `.env`. Como mínimo: `MYSQL_ROOT_PASSWORD`, `DB_PASSWORD`, `NUTRIBOT_JWT_SECRET` (32 caracteres como mínimo) y `NUTRIBOT_ADMIN_PASSWORD`. Al primer arranque se crea automáticamente un usuario administrador con esas credenciales. El detalle de cada variable está en [SEGURIDAD.md](SEGURIDAD.md).

### 3. Levantar Qdrant y MySQL

```bash
docker compose up -d
```

- Qdrant: `http://localhost:6333/dashboard`
- MySQL: puerto `3307` en el host (para no chocar con un MySQL local en el 3306)

### 4. Levantar el backend

```bash
cd nutribot-backend
./mvnw spring-boot:run        # En Windows: .\mvnw.cmd spring-boot:run
```

La API queda disponible en `http://localhost:8080`. Las tablas de MySQL y la colección de Qdrant se crean solas.

### 5. Levantar el frontend

```bash
cd nutribot-frontend
npm install
npm start
```

- Chat del cliente: `http://localhost:4200/chat`
- Panel administrativo: `http://localhost:4200/login`
- Demo del widget en una web: `http://localhost:4200/demo-web.html`

### 6. Cargar la base de conocimiento

Entra al panel como administrador, ve a **Base de conocimiento** y sube los documentos de la empresa. La lista de precios debe llamarse exactamente `lista-precios-battilana.txt`, o cambiar `nutribot.rag.price-document` en `application.yml`, porque las consultas de precio se buscan solo en ese documento.

## Ejecutar las pruebas

```bash
# Backend
cd nutribot-backend
./mvnw test

# Frontend
cd nutribot-frontend
npm test
```

## API

| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| `POST` | `/api/auth/login` | Público | Inicia sesión y devuelve un JWT |
| `GET` | `/api/auth/me` | Autenticado | Datos del usuario de la sesión |
| `POST` | `/api/public/chat` | Público | Envía una pregunta al bot |
| `GET` | `/api/public/advisor/whatsapp` | Público | Número y enlace de WhatsApp del asesor, con un mensaje inicial |
| `POST` | `/api/public/pending-queries` | Público | El cliente deja sus datos para que lo contacten |
| `PATCH` | `/api/public/interacciones/{id}/valoracion` | Público | Valora una respuesta del bot |
| `GET` | `/api/admin/pending-queries` | ASESOR, ADMIN | Lista las consultas pendientes |
| `PATCH` | `/api/admin/pending-queries/{id}/estado` | ASESOR, ADMIN | Marca una consulta como atendida o pendiente |
| `GET` | `/api/admin/pending-queries/export` | ASESOR, ADMIN | Exporta las consultas a Excel |
| `GET` | `/api/admin/derivaciones` | ASESOR, ADMIN | Conversaciones derivadas a un asesor |
| `POST` | `/api/admin/documents` | ADMIN | Sube o actualiza un documento de la base de conocimiento |
| `GET` | `/api/admin/documents` | ADMIN | Lista los documentos cargados |
| `DELETE` | `/api/admin/documents/{id}` | ADMIN | Elimina un documento y sus vectores |
| `GET` | `/api/admin/metrics` | ADMIN | Indicadores del panel de métricas |
| `GET` | `/api/admin/metrics/export` | ADMIN | Exporta el reporte de métricas a Excel |
| `GET` | `/api/admin/interacciones/revision` | ADMIN | Respuestas pendientes de revisión |
| `PATCH` | `/api/admin/interacciones/{id}/revision` | ADMIN | Marca una respuesta como correcta o incorrecta |

## Integrar el chat en otra web

```html
<script src="https://SERVIDOR-DE-NUTRIBOT/nutribot.js" defer></script>
```

El script agrega un botón flotante que abre el chat en un `iframe`. Solo carga la vista del cliente, nunca el panel. El dominio de la web debe agregarse a `NUTRIBOT_CORS_ORIGINS`.

## Decisiones técnicas

- **LLM local con Ollama**: los documentos y las conversaciones de los clientes no salen del servidor de la empresa, y no hay costo por consulta.
- **Temperatura baja (0.3)**: respuestas más fieles a los documentos, con menos invención.
- **Verificación de anclaje**: la similitud vectorial mide si la *frase* se parece a los documentos, no si el *tema* existe. Una pregunta sobre "alimento para dragones" obtuvo más similitud que preguntas reales. Por eso, además del umbral, se verifica que las palabras clave de la pregunta aparezcan en lo recuperado.
- **Contexto acotado al producto en precios y fichas técnicas**: con fragmentos de varios productos parecidos, el modelo mezclaba datos de uno con otro. Ahora solo ve el bloque del producto consultado.
- **Verificación de montos y porcentajes**: cada "S/ n" y cada porcentaje de la respuesta debe existir en las fuentes. Si no, la respuesta se descarta y se deriva a un asesor. Esto evitó, por ejemplo, responder "95 % de proteína" a partir de "calcio 0.95 %".
- **Respuestas fijas para dirección y tienda**: aun con el dato delante, el modelo inventaba sucursales. Para esas preguntas se usa un texto oficial configurable.
- **Tres ChatClients con memoria compartida**: uno con RAG, uno con contexto inyectado y uno solo con memoria para reformular sin ruido.
- **Precalentamiento del modelo** y `keep-alive` de 8 h: el primer cliente del día no espera a que Mistral se cargue en la GPU.
- **Seguridad**: contraseñas con BCrypt, JWT con HMAC-SHA256 y API sin estado. El rol se valida en el backend en cada petición: ocultar menús en Angular es solo comodidad. Los secretos se leen de `.env`, que no se versiona. Más detalle en [SEGURIDAD.md](SEGURIDAD.md).
- **Datos personales**: el cliente que deja sus datos solo recibe una confirmación, nunca información de la bitácora (Ley N.° 29733 de Protección de Datos Personales).

## Autor

**Fredy Hurtado** · [GitHub @InzTockz](https://github.com/InzTockz)
