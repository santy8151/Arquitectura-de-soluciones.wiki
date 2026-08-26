<html>
<body>
<!--StartFragment--><html><head></head><body><h1>LastTrack — Wiki técnica del Backend</h1><h2>1. Stack tecnológico</h2><p>Para el backend de LastTrack se propone trabajar con:</p><pre><code class="language-text">Java
Spring Boot
Maven
Spring Data JPA
PostgreSQL
Spring Data MongoDB
Arquitectura Onion
Programación Orientada a Objetos
API REST
</code></pre><p>La arquitectura general será:</p><pre><code class="language-text">React + TypeScript
        │
        │ REST / JSON
        ▼
┌───────────────────────┐
│   Java + Spring Boot  │
│       Backend         │
└───────────┬───────────┘
            │
       Application
            │
          Domain
            │
     ┌──────┴──────┐
     ▼             ▼
PostgreSQL       MongoDB
   JPA          Spring Data
</code></pre><hr><h1>2. Java</h1><p>Se utilizará <strong>Java</strong> como lenguaje principal del backend.</p><p>La elección se relaciona con la naturaleza del sistema.</p><p>LastTrack posee entidades como:</p><pre><code class="language-text">Pedido
Cliente
Producto
Inventario
Almacén
Entrega
Repartidor
Ruta
Pago
</code></pre><p>Además existen reglas entre ellas.</p><p>Por ejemplo:</p><pre><code class="language-text">Pedido
   ↓
Validar inventario
   ↓
Reservar productos
   ↓
Confirmar pago
   ↓
Preparar pedido
   ↓
Asignar entrega
   ↓
Asignar repartidor
</code></pre><p>Java permite representar este dominio utilizando Programación Orientada a Objetos.</p><hr><h1>3. Programación Orientada a Objetos</h1><p>El sistema utilizará los principales conceptos de POO:</p><h3>Encapsulamiento</h3><p>Cada objeto será responsable de proteger su propio estado.</p><p>Ejemplo:</p><pre><code class="language-java">pedido.cambiarEstado(nuevoEstado);
</code></pre><p>en lugar de modificar indiscriminadamente:</p><pre><code class="language-java">pedido.estado = nuevoEstado;
</code></pre><p>La lógica relacionada con el dominio debe permanecer controlada.</p><hr><h3>Abstracción</h3><p>Las implementaciones técnicas estarán ocultas detrás de interfaces.</p><p>Ejemplo:</p><pre><code class="language-java">public interface PedidoRepository {

    Pedido guardar(Pedido pedido);

    Optional&lt;Pedido&gt; buscarPorId(Long id);
}
</code></pre><p>El dominio no necesita conocer si los datos vienen de:</p><pre><code class="language-text">PostgreSQL
MongoDB
API externa
Memoria
</code></pre><hr><h3>Polimorfismo</h3><p>Permitirá implementar comportamientos diferentes bajo una misma interfaz.</p><p>Ejemplo:</p><pre><code class="language-java">public interface EstrategiaAsignacion {

    Repartidor asignar(Pedido pedido);
}
</code></pre><p>Podremos tener:</p><pre><code class="language-text">AsignacionPorDistancia

AsignacionPorCarga

AsignacionPorZona
</code></pre><hr><h3>Herencia</h3><p>Se utilizará únicamente cuando exista una relación real de especialización.</p><p>No se utilizará herencia simplemente para reutilizar código.</p><p>Se favorecerán:</p><pre><code class="language-text">interfaces
composición
objetos pequeños
</code></pre><p>antes que jerarquías de herencia demasiado grandes.</p><hr><h1>4. Spring Boot</h1><p>Spring Boot funcionará como framework principal del backend.</p><p>Se utilizará para:</p><pre><code class="language-text">API REST
inyección de dependencias
configuración
seguridad
validaciones
persistencia
transacciones
integraciones
manejo de errores
</code></pre><p>La aplicación seguirá siendo Java, pero Spring Boot facilitará la infraestructura necesaria.</p><hr><h1>5. Maven</h1><p>Utilizaremos <strong>Maven</strong> para administrar:</p><pre><code class="language-text">dependencias
compilación
tests
empaquetado
plugins
versiones
</code></pre><p>El archivo principal será:</p><pre><code class="language-text">pom.xml
</code></pre><p>La estructura básica será:</p><pre><code class="language-text">lasttrack/
│
├── pom.xml
│
└── src/
    ├── main/
    │   ├── java/
    │   └── resources/
    │
    └── test/
        └── java/
</code></pre><hr><h1>6. pom.xml</h1><p>Un <code inline="">pom.xml</code> inicial podría contener:</p><pre><code class="language-xml">&lt;?xml version="1.0" encoding="UTF-8"?&gt;

&lt;project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="
         http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd"&gt;

    &lt;modelVersion&gt;4.0.0&lt;/modelVersion&gt;

    &lt;parent&gt;
        &lt;groupId&gt;org.springframework.boot&lt;/groupId&gt;
        &lt;artifactId&gt;spring-boot-starter-parent&lt;/artifactId&gt;
        &lt;version&gt;4.1.1&lt;/version&gt;
        &lt;relativePath/&gt;
    &lt;/parent&gt;

    &lt;groupId&gt;com.lasttrack&lt;/groupId&gt;
    &lt;artifactId&gt;lasttrack-backend&lt;/artifactId&gt;
    &lt;version&gt;0.0.1-SNAPSHOT&lt;/version&gt;

    &lt;name&gt;lasttrack-backend&lt;/name&gt;

    &lt;properties&gt;
        &lt;java.version&gt;21&lt;/java.version&gt;
    &lt;/properties&gt;

    &lt;dependencies&gt;

        &lt;dependency&gt;
            &lt;groupId&gt;org.springframework.boot&lt;/groupId&gt;
            &lt;artifactId&gt;spring-boot-starter-web&lt;/artifactId&gt;
        &lt;/dependency&gt;

        &lt;dependency&gt;
            &lt;groupId&gt;org.springframework.boot&lt;/groupId&gt;
            &lt;artifactId&gt;spring-boot-starter-data-jpa&lt;/artifactId&gt;
        &lt;/dependency&gt;

        &lt;dependency&gt;
            &lt;groupId&gt;org.postgresql&lt;/groupId&gt;
            &lt;artifactId&gt;postgresql&lt;/artifactId&gt;
            &lt;scope&gt;runtime&lt;/scope&gt;
        &lt;/dependency&gt;

        &lt;dependency&gt;
            &lt;groupId&gt;org.springframework.boot&lt;/groupId&gt;
            &lt;artifactId&gt;spring-boot-starter-data-mongodb&lt;/artifactId&gt;
        &lt;/dependency&gt;

        &lt;dependency&gt;
            &lt;groupId&gt;org.springframework.boot&lt;/groupId&gt;
            &lt;artifactId&gt;spring-boot-starter-validation&lt;/artifactId&gt;
        &lt;/dependency&gt;

        &lt;dependency&gt;
            &lt;groupId&gt;org.springframework.boot&lt;/groupId&gt;
            &lt;artifactId&gt;spring-boot-starter-security&lt;/artifactId&gt;
        &lt;/dependency&gt;

        &lt;dependency&gt;
            &lt;groupId&gt;org.springframework.boot&lt;/groupId&gt;
            &lt;artifactId&gt;spring-boot-starter-test&lt;/artifactId&gt;
            &lt;scope&gt;test&lt;/scope&gt;
        &lt;/dependency&gt;

    &lt;/dependencies&gt;

    &lt;build&gt;

        &lt;plugins&gt;

            &lt;plugin&gt;
                &lt;groupId&gt;org.springframework.boot&lt;/groupId&gt;
                &lt;artifactId&gt;spring-boot-maven-plugin&lt;/artifactId&gt;
            &lt;/plugin&gt;

        &lt;/plugins&gt;

    &lt;/build&gt;

&lt;/project&gt;
</code></pre><p>MongoDB puede eliminarse del <code inline="">pom.xml</code> si finalmente no existe un caso de uso que justifique utilizarlo.</p><hr><h1>7. Persistencia</h1><p>LastTrack podrá aplicar <strong>persistencia políglota</strong>, pero con responsabilidades claramente separadas.</p><p>La idea NO será:</p><pre><code class="language-text">guardar todo en PostgreSQL
+
guardar lo mismo en MongoDB
</code></pre><p>Eso produciría dos fuentes de verdad.</p><p>La propuesta será:</p><pre><code class="language-text">                BACKEND
                   │
        ┌──────────┴──────────┐
        │                     │
        ▼                     ▼
    PostgreSQL              MongoDB
        │                     │
Datos transaccionales     Datos documentales
y relacionales            o eventos
</code></pre><hr><h1>8. PostgreSQL</h1><p>PostgreSQL será la <strong>base de datos principal del sistema</strong>.</p><p>Aquí se almacenará la información crítica del negocio.</p><p>Por ejemplo:</p><pre><code class="language-text">clientes
direcciones

usuarios
roles

productos
almacenes
inventario

pedidos
pedido_detalle
estados_pedido

pagos
metodos_pago

entregas
repartidores
rutas
ruta_puntos
</code></pre><p>La estructura coincide con el diagrama SQL diseñado.</p><hr><h1>9. ¿Por qué PostgreSQL?</h1><p>El modelo de LastTrack posee muchas relaciones.</p><p>Ejemplo:</p><pre><code class="language-text">CLIENTE
   │
   └── PEDIDO
          │
          ├── DETALLE
          │      │
          │      └── PRODUCTO
          │
          ├── PAGO
          │
          └── ENTREGA
                   │
                   ├── REPARTIDOR
                   └── RUTA
</code></pre><p>Necesitamos mantener integridad entre esas entidades.</p><p>Por eso utilizamos:</p><pre><code class="language-text">PRIMARY KEY
FOREIGN KEY
UNIQUE
NOT NULL
CHECK
TRANSACTIONS
</code></pre><hr><h1>10. JPA</h1><p>Para conectar Java con PostgreSQL utilizaremos:</p><h2>Jakarta Persistence API — JPA</h2><p>JPA permite mapear objetos Java con tablas relacionales.</p><p>Ejemplo conceptual:</p><pre><code class="language-text">JAVA                       POSTGRESQL

Pedido       ────────────► pedidos

Producto     ────────────► productos

Cliente      ────────────► clientes

Entrega      ────────────► entregas
</code></pre><hr><h1>11. Entity</h1><p>Por ejemplo:</p><pre><code class="language-java">@Entity
@Table(name = "pedidos")
public class PedidoEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

}
</code></pre><p>La anotación:</p><pre><code class="language-java">@Entity
</code></pre><p>indica que la clase puede persistirse utilizando JPA.</p><hr><h1>12. Relaciones JPA</h1><p>Las relaciones del diagrama SQL podrán representarse en Java.</p><p>Ejemplo:</p><pre><code class="language-text">Cliente 1 ───── N Pedido
</code></pre><p>podría representarse mediante:</p><pre><code class="language-java">@ManyToOne
@JoinColumn(name = "id_cliente")
private ClienteEntity cliente;
</code></pre><p>En un detalle:</p><pre><code class="language-text">Pedido 1 ───── N PedidoDetalle
</code></pre><p>podemos establecer la relación correspondiente entre entidades.</p><hr><h1>13. Spring Data JPA</h1><p>No utilizaremos directamente JPA para escribir manualmente todo el acceso a datos.</p><p>Spring Data JPA facilitará la implementación de repositorios.</p><p>Ejemplo:</p><pre><code class="language-java">public interface PedidoJpaRepository
        extends JpaRepository&lt;PedidoEntity, Long&gt; {
}
</code></pre><p>Esto permitirá operaciones como:</p><pre><code class="language-text">guardar
buscar
actualizar
eliminar
paginar
consultar
</code></pre><p>sin escribir repetidamente código básico de persistencia.</p><hr><h1>14. MongoDB</h1><p>MongoDB NO será la base principal.</p><p>Su uso estará reservado para información que tenga una estructura diferente al modelo transaccional.</p><p>Un posible caso podría ser:</p><h2>Tracking</h2><pre><code class="language-json">{
  "pedidoId": 1054,
  "repartidorId": 15,
  "eventos": [
    {
      "tipo": "UBICACION",
      "latitud": 6.2442,
      "longitud": -75.5812,
      "fecha": "2026-08-26T10:30:00"
    }
  ]
}
</code></pre><p>MongoDB también podría utilizarse para:</p><pre><code class="language-text">eventos de seguimiento
logs
telemetría
respuestas externas
históricos geográficos
datos poco estructurados
</code></pre><hr><h1>15. PostgreSQL vs MongoDB</h1><p>La separación propuesta será:</p><pre><code class="language-text">POSTGRESQL

Cliente
Pedido
Producto
Inventario
Pago
Entrega
Repartidor
Ruta
</code></pre><p>Mientras que MongoDB podría guardar:</p><pre><code class="language-text">MONGODB

TrackingEvent
IntegrationLog
NotificationEvent
TelemetryEvent
</code></pre><p>La regla será:</p><blockquote><p>Un dato crítico del negocio debe tener una única fuente principal de verdad.</p></blockquote><p>Por ejemplo:</p><pre><code class="language-text">Estado real del pedido
→ PostgreSQL
</code></pre><p>No:</p><pre><code class="language-text">PostgreSQL = EN_RUTA

MongoDB = PREPARANDO
</code></pre><p>porque produciría inconsistencia.</p><hr><h1>16. Arquitectura Onion</h1><p>El backend utilizará <strong>Onion Architecture</strong>.</p><p>La idea principal es colocar las reglas del negocio en el centro y las tecnologías en las capas externas.</p><pre><code class="language-text">┌─────────────────────────────────────────────┐
│              INFRASTRUCTURE                 │
│ PostgreSQL | MongoDB | APIs | Spring | JPA │
│                                             │
│    ┌───────────────────────────────────┐    │
│    │           APPLICATION             │    │
│    │ Casos de uso / servicios          │    │
│    │                                   │    │
│    │    ┌─────────────────────────┐    │    │
│    │    │        DOMAIN           │    │    │
│    │    │                         │    │    │
│    │    │ Pedido                  │    │    │
│    │    │ Producto                │    │    │
│    │    │ Inventario              │    │    │
│    │    │ Entrega                 │    │    │
│    │    │ Reglas de negocio       │    │    │
│    │    │                         │    │    │
│    │    └─────────────────────────┘    │    │
│    └───────────────────────────────────┘    │
└─────────────────────────────────────────────┘
</code></pre><p>La dirección de las dependencias será:</p><pre><code class="language-text">Infrastructure
      ↓
Application
      ↓
Domain
</code></pre><p>El dominio no dependerá de PostgreSQL, MongoDB o Spring.</p><hr><h1>17. Domain</h1><p>La capa central será:</p><pre><code class="language-text">domain/
</code></pre><p>Aquí estarán:</p><pre><code class="language-text">entidades
value objects
interfaces
reglas de negocio
excepciones de dominio
</code></pre><p>Ejemplo:</p><pre><code class="language-text">domain/
│
├── model/
│   ├── Pedido.java
│   ├── Producto.java
│   ├── Inventario.java
│   └── Entrega.java
│
├── repository/
│   └── PedidoRepository.java
│
└── exception/
</code></pre><p>Una clase del dominio idealmente no debería necesitar:</p><pre><code class="language-java">@Entity
</code></pre><p>ni:</p><pre><code class="language-java">@Repository
</code></pre><p>para poder existir.</p><p>Esto mantiene el negocio independiente de la infraestructura.</p><hr><h1>18. Application</h1><p>La capa:</p><pre><code class="language-text">application/
</code></pre><p>contendrá los casos de uso.</p><p>Por ejemplo:</p><pre><code class="language-text">CrearPedidoUseCase
CancelarPedidoUseCase
ReservarInventarioUseCase
AsignarRepartidorUseCase
RegistrarEntregaUseCase
</code></pre><p>Ejemplo:</p><pre><code class="language-text">Controller
     ↓
CrearPedidoUseCase
     ↓
PedidoRepository
     ↓
Infraestructura
</code></pre><hr><h1>19. Infrastructure</h1><p>Aquí se encuentran las tecnologías externas.</p><pre><code class="language-text">infrastructure/
│
├── persistence/
│   │
│   ├── postgres/
│   │   ├── entity/
│   │   ├── repository/
│   │   └── adapter/
│   │
│   └── mongo/
│       ├── document/
│       ├── repository/
│       └── adapter/
│
├── security/
│
└── integrations/
</code></pre><p>Aquí sí utilizaremos:</p><pre><code class="language-text">Spring
JPA
PostgreSQL
MongoDB
HTTP clients
</code></pre><hr><h1>20. API / Presentation</h1><p>Los controladores pueden ubicarse como entrada de la aplicación.</p><pre><code class="language-text">infrastructure/web/
</code></pre><p>o:</p><pre><code class="language-text">presentation/
</code></pre><p>Ejemplo:</p><pre><code class="language-text">PedidoController
ProductoController
InventarioController
EntregaController
</code></pre><p>Su función será:</p><pre><code class="language-text">HTTP Request
      ↓
DTO
      ↓
Use Case
      ↓
HTTP Response
</code></pre><p>No deben contener las reglas principales del negocio.</p><hr><h1>21. Estructura propuesta</h1><pre><code class="language-text">src/main/java/com/lasttrack
│
├── domain
│   ├── model
│   ├── repository
│   ├── service
│   └── exception
│
├── application
│   ├── usecase
│   ├── dto
│   └── mapper
│
├── infrastructure
│   ├── persistence
│   │   ├── postgres
│   │   │   ├── entity
│   │   │   ├── repository
│   │   │   └── adapter
│   │   │
│   │   └── mongo
│   │       ├── document
│   │       ├── repository
│   │       └── adapter
│   │
│   ├── web
│   │   └── controller
│   │
│   ├── security
│   │
│   └── integrations
│
└── LastTrackApplication.java
</code></pre><hr><h1>22. Patrones de diseño</h1><p>No utilizaremos un único patrón para toda la aplicación.</p><p>Cada patrón resolverá un problema diferente.</p><p>Para LastTrack se proponen principalmente:</p><pre><code class="language-text">Repository
State
Strategy
Factory
Adapter
</code></pre><hr><h1>23. Repository Pattern</h1><p>Este patrón será fundamental debido a Onion Architecture.</p><p>El dominio define:</p><pre><code class="language-java">public interface PedidoRepository {

    Pedido guardar(Pedido pedido);

    Optional&lt;Pedido&gt; buscarPorId(Long id);
}
</code></pre><p>Mientras infraestructura implementa:</p><pre><code class="language-text">PedidoRepository
       ▲
       │
PostgresPedidoAdapter
</code></pre><p>Así el dominio no sabe que existe JPA.</p><hr><h1>24. Adapter Pattern</h1><p>Es especialmente importante con Onion.</p><p>Ejemplo:</p><pre><code class="language-text">DOMAIN

PedidoRepository
      ▲
      │
      │ implementación
      │
PostgresPedidoAdapter
      │
      ▼
Spring Data JPA
</code></pre><p>Podemos hacer lo mismo para servicios externos:</p><pre><code class="language-text">GeolocationService
       ▲
       │
GoogleMapsAdapter
</code></pre><p>o:</p><pre><code class="language-text">NotificationService
       ▲
       │
EmailNotificationAdapter
</code></pre><hr><h1>25. State Pattern</h1><p>Este sería uno de los patrones <strong>más importantes para LastTrack</strong>.</p><p>Los pedidos pasan por diferentes estados.</p><pre><code class="language-text">CREADO
   ↓
PAGO_CONFIRMADO
   ↓
PREPARANDO
   ↓
LISTO_DESPACHO
   ↓
EN_RUTA
   ↓
ENTREGADO
</code></pre><p>También pueden existir caminos como:</p><pre><code class="language-text">CREADO
   ↓
CANCELADO
</code></pre><p>No todas las transiciones son válidas.</p><p>Por ejemplo:</p><pre><code class="language-text">CREADO
   │
   └──────X──────► ENTREGADO
</code></pre><p>no debería permitirse directamente.</p><hr><h1>26. State Machine</h1><p>Conceptualmente podemos manejar el pedido como una <strong>máquina de estados</strong>.</p><pre><code class="language-text">                 ┌─────────────┐
                 │   CREADO    │
                 └──────┬──────┘
                        │
                        ▼
               ┌─────────────────┐
               │ PAGO_CONFIRMADO │
               └────────┬────────┘
                        │
                        ▼
                 ┌────────────┐
                 │ PREPARANDO │
                 └─────┬──────┘
                       │
                       ▼
             ┌──────────────────┐
             │ LISTO_DESPACHO   │
             └────────┬─────────┘
                      │
                      ▼
                 ┌─────────┐
                 │ EN_RUTA │
                 └────┬────┘
                      │
                      ▼
                ┌───────────┐
                │ ENTREGADO │
                └───────────┘
</code></pre><p>Para este proyecto <strong>sí tiene mucho más sentido hablar de State/State Machine que de Supplier</strong>.</p><hr><h1>27. ¿Necesitamos Spring State Machine?</h1><p>No necesariamente.</p><p>Para la primera versión podemos implementar nosotros mismos las reglas de transición.</p><p>Ejemplo:</p><pre><code class="language-java">public enum EstadoPedido {

    CREADO,
    PAGO_CONFIRMADO,
    PREPARANDO,
    LISTO_DESPACHO,
    EN_RUTA,
    ENTREGADO,
    CANCELADO

}
</code></pre><p>Y aplicar reglas desde el dominio.</p><p>Si posteriormente las transiciones aumentan mucho en complejidad, podemos evaluar una solución especializada.</p><p>No debemos agregar una dependencia compleja sin necesitarla.</p><hr><h1>28. Strategy Pattern</h1><p>Otro patrón especialmente apropiado es <strong>Strategy</strong>.</p><p>LastTrack puede tener diferentes formas de asignar un repartidor.</p><p>Ejemplo:</p><pre><code class="language-text">Asignación por distancia
Asignación por zona
Asignación por carga
Asignación por disponibilidad
</code></pre><p>Todas pueden implementar:</p><pre><code class="language-java">public interface EstrategiaAsignacion {

    Repartidor seleccionar(
        Pedido pedido,
        List&lt;Repartidor&gt; repartidores
    );

}
</code></pre><p>Entonces:</p><pre><code class="language-text">                  EstrategiaAsignacion
                          ▲
            ┌─────────────┼─────────────┐
            │             │             │
      PorDistancia      PorZona      PorCarga
</code></pre><p>Podemos cambiar el algoritmo sin modificar todo el servicio de entregas.</p><hr><h1>29. Factory Pattern</h1><p>Factory puede utilizarse para seleccionar la estrategia apropiada.</p><p>Ejemplo:</p><pre><code class="language-text">                 StrategyFactory
                       │
            ┌──────────┼──────────┐
            ▼          ▼          ▼
       DISTANCIA      ZONA       CARGA
</code></pre><p>Por ejemplo:</p><pre><code class="language-java">public EstrategiaAsignacion obtener(TipoAsignacion tipo) {
    return switch (tipo) {
        case DISTANCIA -&gt; estrategiaDistancia;
        case ZONA -&gt; estrategiaZona;
        case CARGA -&gt; estrategiaCarga;
    };
}
</code></pre><hr><h1>30. ¿Y Supplier?</h1><p>Java posee:</p><pre><code class="language-java">java.util.function.Supplier&lt;T&gt;
</code></pre><p>que representa una función que produce un objeto.</p><p>Ejemplo:</p><pre><code class="language-java">Supplier&lt;Pedido&gt; pedidoSupplier =
        () -&gt; new Pedido();
</code></pre><p>Puede ser útil internamente.</p><p>Pero:</p><blockquote><p><code inline="">Supplier</code> no sería el patrón principal que utilizaríamos para diseñar LastTrack.</p></blockquote><p>Para nuestro problema tienen más sentido:</p><pre><code class="language-text">State
Strategy
Repository
Adapter
Factory
</code></pre><hr><h1>31. Patrones seleccionados</h1><p>La propuesta final será:</p>
Patrón | Aplicación en LastTrack
-- | --
Repository | Abstraer acceso a PostgreSQL/MongoDB
Adapter | Conectar JPA, Mongo, mapas, pagos y notificaciones
State | Controlar estados del pedido y entrega
Strategy | Asignar rutas o repartidores
Factory | Seleccionar una estrategia
Dependency Injection | Conectar implementaciones mediante Spring

<hr><h1>32. Flujo completo de ejemplo</h1><p>Crear un pedido:</p><pre><code class="language-text">React
   │
   ▼
PedidoController
   │
   ▼
CrearPedidoUseCase
   │
   ├── ClienteRepository
   │
   ├── ProductoRepository
   │
   ├── InventarioRepository
   │
   └── PedidoRepository
              │
              ▼
        Postgres Adapter
              │
              ▼
             JPA
              │
              ▼
         PostgreSQL
</code></pre><hr><h1>33. Tracking con Mongo</h1><p>Cuando el repartidor envía su posición:</p><pre><code class="language-text">Repartidor
    │
    ▼
TrackingController
    │
    ▼
RegistrarTrackingUseCase
    │
    ▼
TrackingRepository
    │
    ▼
MongoTrackingAdapter
    │
    ▼
Spring Data MongoDB
    │
    ▼
MongoDB
</code></pre><p>Esto permite mantener separados:</p><pre><code class="language-text">Negocio transaccional
        ↓
PostgreSQL

Eventos de tracking
        ↓
MongoDB
</code></pre><hr><h1>34. Regla arquitectónica</h1><p>La regla principal del proyecto será:</p><blockquote><p>El dominio no debe depender directamente de Spring, PostgreSQL, MongoDB o JPA.</p></blockquote><p>En otras palabras:</p><pre><code class="language-text">MAL

Pedido
 ↓
JpaRepository
 ↓
PostgreSQL
</code></pre><p>La propuesta Onion será:</p><pre><code class="language-text">BIEN

Pedido
   ↓
PedidoRepository
   ↑
PostgresPedidoAdapter
   ↓
JPA
   ↓
PostgreSQL
</code></pre><hr><h1>35. Decisión final</h1><p>La arquitectura del backend queda:</p><pre><code class="language-text">                 FRONTEND
                    │
                    ▼
              REST CONTROLLER
                    │
                    ▼
              APPLICATION
                USE CASES
                    │
                    ▼
                  DOMAIN
        ┌───────────┼───────────┐
        │           │           │
      Pedido    Inventario   Entrega
        │           │           │
        └───────────┼───────────┘
                    │
             PORTS / INTERFACES
                    ▲
                    │
               ADAPTERS
        ┌───────────┼────────────┐
        │           │            │
        ▼           ▼            ▼
       JPA        MongoDB      APIs
        │           │
        ▼           ▼
 PostgreSQL      MongoDB
</code></pre><p>Tecnologías:</p><pre><code class="language-text">Java
Spring Boot
Maven
JPA
Spring Data JPA
PostgreSQL
Spring Data MongoDB
MongoDB
</code></pre><p>Arquitectura:</p><pre><code class="language-text">Onion Architecture
</code></pre><p>Paradigma:</p><pre><code class="language-text">Programación Orientada a Objetos
</code></pre><p>Patrones principales:</p><pre><code class="language-text">Repository
Adapter
State
Strategy
Factory
Dependency Injection
</code></pre><p>Y para el manejo del ciclo de vida de pedidos:</p><pre><code class="language-text">State Pattern
+
State Machine conceptual
</code></pre><p>Esta combinación permite que LastTrack mantenga las reglas del negocio independientes de las tecnologías de infraestructura y que PostgreSQL, MongoDB o incluso servicios externos puedan evolucionar sin obligar a reescribir el núcleo de la aplicación.</p></body></html><!--EndFragment-->
</body>
</html>