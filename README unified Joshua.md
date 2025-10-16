# 🧠 Parcial — Java Concurrencia, Sockets y JDBC

## Temas evaluados
- JDBC (conexión entre Java y bases de datos relacionales)
- Sockets TCP (comunicación cliente-servidor)
- ThreadPool (manejo de múltiples clientes con hilos reutilizables)
- Semáforos (sincronización y control de acceso concurrente)
- Serialización JSON con Gson

---

## ⚙️ Estructura del proyecto (Gradle)
managerServer/
├─ src/
│ ├─ main/java/
│ │ ├─ DBConfig/
│ │ │ └─ ConnectionManager.java
│ │ ├─ daos/
│ │ │ ├─ TaskDaoDB.java
│ │ │ └─ Dao.java
│ │ ├─ dtos/
│ │ │ └─ Request.java
│ │ ├─ model/
│ │ │ ├─ Task.java
│ │ │ └─ TaskStage.java
│ │ └─ services/
│ │ └─ ManagerServer.java
├─ build.gradle
└─ libs.versions.toml

csharp
Copiar código

---

## 🧩 JDBC — Conexión entre Java y base de datos

### 📖 Explicación

**JDBC (Java DataBase Connectivity)** permite conectar tu programa Java con una base de datos relacional (PostgreSQL, MySQL, etc).

**Analogía real:**  
Piensa en JDBC como un “puente telefónico” entre tu app y una base de datos:

| Elemento | Significado |
|-----------|--------------|
| DriverManager | el operador que conecta la llamada |
| Connection | la línea telefónica abierta |
| PreparedStatement | lo que le dices al otro lado ("SELECT * FROM task") |
| ResultSet | la respuesta que te devuelve la base de datos |

---

### 📘 Clase `ConnectionManager.java`

Encapsula toda la lógica de conexión para no repetir código en cada DAO.

```java
package DBConfig;

import java.sql.Connection;
import java.sql.DriverManager;

public class ConnectionManager {

    private String url;
    private String user;
    private String password;

    private static ConnectionManager manager;

    // Singleton: solo una instancia para todo el programa
    public static ConnectionManager getInstance(){
        if(manager == null){
            manager = new ConnectionManager();
        }
        return manager;
    }

    private ConnectionManager(){
        // Usa variables de entorno para mayor seguridad
        this.url = System.getenv("url");
        this.user = System.getenv("user");
        this.password = System.getenv("password");
    }

    // Método principal: devuelve una conexión a la DB
    public Connection getConnection(){
        try {
            Class.forName("org.postgresql.Driver");
            return DriverManager.getConnection(url, user, password);
        } catch (Exception e) {
            e.printStackTrace();
        }
        return null;
    }
}
📌 Variables de entorno (antes de ejecutar)
Linux/macOS

bash
Copiar código
export url="jdbc:postgresql://localhost:5432/mi_db"
export user="usuario"
export password="mi_pass"
Windows PowerShell

bash
Copiar código
$env:url="jdbc:postgresql://localhost:5432/mi_db"
$env:user="usuario"
$env:password="mi_pass"
📘 Clase TaskDaoDB.java
El DAO (Data Access Object) es una capa intermedia:
Usa ConnectionManager para acceder a la base de datos y ejecutar consultas SQL.

Analogía real:
Si ConnectionManager es la línea telefónica,
el DAO es la persona que hace las preguntas (consultas SQL) y transcribe las respuestas (crea objetos Java a partir de los resultados).

java
Copiar código
package daos;

import java.sql.Connection;
import java.sql.ResultSet;
import java.sql.Statement;
import java.util.ArrayList;
import java.util.List;
import DBConfig.ConnectionManager;
import model.Task;
import model.TaskStage;

public class TaskDaoDB implements Dao<Task, Integer>{

    @Override
    public List<Task> findAll() {
        try {
            List<Task> tasks = new ArrayList<>();
            Connection conn = ConnectionManager.getInstance().getConnection();

            String query = "SELECT * FROM task";
            Statement statement = conn.createStatement();
            ResultSet result = statement.executeQuery(query);

            while (result.next()) {
                Task t = new Task();
                t.setId(result.getInt("id"));
                t.setTitle(result.getString("title"));
                t.setDescription(result.getString("description"));

                int stageID = result.getInt("stage_id");
                TaskStage stage = new TaskStage();
                stage.setId(stageID);
                t.setStage(stage);

                tasks.add(t);
            }

            conn.close();
            return tasks;
        } catch (Exception e) {
            throw new RuntimeException(e);
        }
    }
}
🔌 Sockets TCP — comunicación cliente-servidor
Analogía real:
Piensa en un teléfono:

El servidor usa un ServerSocket (espera llamadas).

El cliente usa un Socket (marca y conecta).

Ambos usan flujos (InputStream/OutputStream) para enviar mensajes.

Ejemplo simple:

java
Copiar código
// Servidor
ServerSocket server = new ServerSocket(5000);
Socket client = server.accept(); // Espera a que un cliente se conecte
BufferedReader br = new BufferedReader(new InputStreamReader(client.getInputStream()));
BufferedWriter bw = new BufferedWriter(new OutputStreamWriter(client.getOutputStream()));
🧵 ThreadPool — manejo eficiente de múltiples clientes
Analogía real:
Un ThreadPool es como un equipo de cajeros en un banco:

En lugar de crear un nuevo hilo por cada cliente,

El banco tiene un grupo fijo,

Cada cliente que llega es atendido por el primer cajero libre.

java
Copiar código
ExecutorService pool = Executors.newFixedThreadPool(10); // 10 hilos
pool.execute(() -> handleClient(socket));
pool.shutdown();
🚦 Semáforo — control de concurrencia
Analogía real:
Un semáforo es como el control de acceso a una sala con cupo limitado.
Si el semáforo tiene 3 permisos, solo 3 hilos pueden entrar al mismo tiempo.

java
Copiar código
Semaphore sem = new Semaphore(3); // 3 permisos

sem.acquire(); // entrar (bloquea si no hay lugar)
try {
    // sección crítica
} finally {
    sem.release(); // salir
}
🧩 Gson — serializar y deserializar JSON
Analogía real:
Gson es como un traductor entre Java y JSON.

java
Copiar código
Gson gson = new GsonBuilder().excludeFieldsWithoutExposeAnnotation().create();
Request req = gson.fromJson(jsonString, Request.class);
String json = gson.toJson(req);
💡 Servidor completo con ThreadPool + Semaphore + Gson
java
Copiar código
import java.io.*;
import java.net.*;
import java.util.*;
import java.util.concurrent.*;
import com.google.gson.*;
import dtos.Request;
import model.Task;
import model.TaskStage;
import services.TaskServices;

public class ManagerServer {

    private final Gson gson;
    private final TaskServices services;
    private final ExecutorService clientPool;
    private final Semaphore dbSemaphore;

    private final int PORT = 5000;
    private final int MAX_CLIENT_THREADS = 10;
    private final int MAX_DB_CONCURRENCY = 3;

    private volatile boolean running = true;

    public static void main(String[] args) throws Exception {
        new ManagerServer();
    }

    public ManagerServer() throws Exception {
        gson = new GsonBuilder().excludeFieldsWithoutExposeAnnotation().create();
        services = new TaskServices();
        clientPool = Executors.newFixedThreadPool(MAX_CLIENT_THREADS);
        dbSemaphore = new Semaphore(MAX_DB_CONCURRENCY);

        ServerSocket serverSocket = new ServerSocket(PORT);
        System.out.println("Servidor escuchando en puerto " + PORT);

        while (running) {
            Socket clientSocket = serverSocket.accept();
            clientPool.execute(() -> handleClient(clientSocket));
        }

        clientPool.shutdown();
        serverSocket.close();
    }

    private void handleClient(Socket sc) {
        try (Socket socket = sc;
             BufferedReader br = new BufferedReader(new InputStreamReader(socket.getInputStream()));
             BufferedWriter writer = new BufferedWriter(new OutputStreamWriter(socket.getOutputStream()))) {

            String line;
            while ((line = br.readLine()) != null) {
                Request rq = gson.fromJson(line, Request.class);
                JsonObject obj = rq.getData();
                String respJson;

                try {
                    switch (rq.getCommand()) {
                        case "CREATE_TASK":
                            dbSemaphore.acquire();
                            try {
                                Task t = gson.fromJson(obj, Task.class);
                                t = services.saveTask(t);
                                respJson = gson.toJson(t);
                            } finally {
                                dbSemaphore.release();
                            }
                            break;

                        case "UPDATE_TASK":
                            dbSemaphore.acquire();
                            try {
                                String taskId = obj.get("taskId").getAsString();
                                int stage = obj.get("stage").getAsInt();
                                Task updated = services.changeStage(Integer.parseInt(taskId), stage);
                                respJson = gson.toJson(updated);
                            } finally {
                                dbSemaphore.release();
                            }
                            break;

                        case "GET_TASKS":
                            dbSemaphore.acquire();
                            try {
                                List<TaskStage> stages = services.getTask();
                                respJson = gson.toJson(stages);
                            } finally {
                                dbSemaphore.release();
                            }
                            break;

                        case "HELLO":
                            Map<String, String> hello = Map.of("message", "Hello from Java server");
                            respJson = gson.toJson(hello);
                            break;

                        default:
                            Map<String, String> error = Map.of("error", "Unsupported operation");
                            respJson = gson.toJson(error);
                    }
                } catch (Exception e) {
                    respJson = gson.toJson(Map.of("error", e.getMessage()));
                    e.printStackTrace();
                }

                writer.write(respJson + "\n");
                writer.flush();
            }

        } catch (IOException | InterruptedException e) {
            e.printStackTrace();
        }
    }
}
🚀 Comandos Gradle útiles
Acción	Comando
Compilar	./gradlew build
Ejecutar	./gradlew run
Ejecutar sin Gradle	java -cp build/classes/java/main ManagerServer



SEGUNDOOOOOOO

🧠 Parcial – Concurrencia, DAO y Sockets en Java

Este documento reúne los temas evaluados en el parcial sobre concurrencia, patrones DAO, sockets, JDBC, thread pools, semáforos y Gradle.
Todo está explicado con analogías, ejemplos y código Java comentado paso a paso.

🧩 1. Introducción

En los sistemas modernos, las aplicaciones necesitan comunicarse con bases de datos, atender múltiples clientes y coordinar tareas simultáneas.
En Java, esto se logra combinando varios componentes:

JDBC: permite conectar la aplicación con una base de datos relacional (PostgreSQL, MySQL, etc.).

DAO (Data Access Object): separa la lógica de acceso a datos del resto de la aplicación.

Sockets TCP: permiten la comunicación entre cliente y servidor.

ThreadPool: gestiona múltiples hilos de ejecución sin crear uno nuevo para cada cliente.

Semáforos: controlan el acceso concurrente a recursos compartidos.

Gradle: automatiza la compilación, ejecución y empaquetado del proyecto.

🧱 2. Patrón DAO (Data Access Object)
🧠 Concepto

El patrón DAO permite aislar la lógica de acceso a datos del resto de la aplicación.
Su objetivo es evitar que la lógica de negocio o la interfaz gráfica dependan directamente de consultas SQL.

Analogía real:
Piensa en el DAO como un intérprete o secretario:
la capa de servicio le dice “necesito esta información”,
y el DAO se encarga de buscarla en la base de datos y devolverla como objetos Java.

🧩 Estructura general del patrón DAO
Capa	Responsabilidad
Modelo (model)	Define las clases que representan entidades (por ejemplo Task, User, etc.).
DAO (Data Access Object)	Ejecuta las consultas SQL, usa JDBC y devuelve objetos del modelo.
Servicio (Service)	Aplica la lógica del negocio usando los DAOs.
Controlador / Comunicación	Interactúa con el cliente (por red, consola o GUI).
📘 Ejemplo básico de un DAO
package daos;

import java.sql.*;
import java.util.*;
import DBConfig.ConnectionManager;
import model.Task;
import model.TaskStage;

public class TaskDaoDB implements Dao<Task, Integer> {

    @Override
    public List<Task> findAll() {
        try {
            List<Task> tasks = new ArrayList<>();

            // 1️⃣ Obtener la conexión desde ConnectionManager
            Connection conn = ConnectionManager.getInstance().getConnection();

            // 2️⃣ Crear consulta SQL
            String query = "SELECT * FROM task";
            Statement statement = conn.createStatement();
            ResultSet result = statement.executeQuery(query);

            // 3️⃣ Mapear cada fila a un objeto Task
            while (result.next()) {
                Task t = new Task();
                t.setId(result.getInt("id"));
                t.setTitle(result.getString("title"));
                t.setDescription(result.getString("description"));

                int stageID = result.getInt("stage_id");
                TaskStage stage = new TaskStage();
                stage.setId(stageID);
                t.setStage(stage);

                tasks.add(t);
            }

            // 4️⃣ Cerrar conexión
            conn.close();
            return tasks;

        } catch (Exception e) {
            throw new RuntimeException(e);
        }
    }
}


🧩 En este código:

ConnectionManager se encarga de abrir la conexión.

TaskDaoDB ejecuta la consulta SQL.

Cada fila de la tabla se convierte en un objeto Task.

🧰 3. Conexión con Base de Datos (JDBC)
⚙️ Clase ConnectionManager.java

Esta clase centraliza la conexión a la base de datos.
Evita repetir código en cada DAO.

Analogía real:
El ConnectionManager es como una central telefónica que abre la línea con la base de datos.
Los DAOs son las personas que usan esa línea para hacer preguntas (consultas).

package DBConfig;

import java.sql.Connection;
import java.sql.DriverManager;

public class ConnectionManager {

    private String url;
    private String user;
    private String password;

    private static ConnectionManager manager;

    // Singleton: solo una instancia para toda la aplicación
    public static ConnectionManager getInstance() {
        if (manager == null) {
            manager = new ConnectionManager();
        }
        return manager;
    }

    private ConnectionManager() {
        // Usa variables de entorno por seguridad
        this.url = System.getenv("url");
        this.user = System.getenv("user");
        this.password = System.getenv("password");
    }

    public Connection getConnection() {
        try {
            Class.forName("org.postgresql.Driver"); // Cargar driver PostgreSQL
            return DriverManager.getConnection(url, user, password);
        } catch (Exception e) {
            e.printStackTrace();
        }
        return null;
    }
}


🔑 Variables de entorno:

export url="jdbc:postgresql://localhost:5432/mi_db"
export user="postgres"
export password="1234"


Esto protege las credenciales (no quedan escritas en el código).

🌐 4. Comunicación Cliente-Servidor con Sockets

Los sockets permiten que dos programas se comuniquen a través de la red.
Uno actúa como servidor, el otro como cliente.

Analogía real:
El servidor es una central de llamadas que espera el teléfono.
El cliente es quien marca el número (la IP y puerto) para conectarse.

🔌 Ejemplo básico
// Servidor TCP
ServerSocket server = new ServerSocket(5000);
Socket client = server.accept(); // Espera una conexión
System.out.println("Cliente conectado!");

BufferedReader in = new BufferedReader(new InputStreamReader(client.getInputStream()));
BufferedWriter out = new BufferedWriter(new OutputStreamWriter(client.getOutputStream()));

String msg = in.readLine();
out.write("Servidor recibió: " + msg + "\n");
out.flush();

client.close();
server.close();

🧠 Conceptos clave:

ServerSocket → escucha conexiones (solo en el servidor).

Socket → canal de comunicación entre cliente y servidor.

InputStream y OutputStream → permiten leer y escribir datos.

🧵 5. Concurrencia y ThreadPool

En un servidor, muchos clientes pueden conectarse al mismo tiempo.
Crear un hilo nuevo para cada cliente puede ser costoso.
Por eso se usa un ThreadPool (grupo fijo de hilos).

Analogía real:
Es como una oficina con 5 cajeros.
Cada cliente que llega toma el primer cajero disponible.
Cuando termina, ese cajero atiende al siguiente.

ExecutorService pool = Executors.newFixedThreadPool(5);
while (true) {
    Socket client = server.accept();
    pool.execute(() -> handleClient(client));
}

🧩 Ventajas:

Reutiliza hilos existentes.

Controla la carga del servidor.

Mejora rendimiento y estabilidad.

🚦 6. Semáforos

Un semaforo controla cuántos hilos pueden acceder a una sección crítica.

Analogía real:
Piensa en un estacionamiento con 3 espacios.
Solo 3 autos pueden entrar.
Si llega un cuarto, debe esperar a que alguien salga.

Semaphore sem = new Semaphore(3);

sem.acquire();  // 🚗 intenta entrar (espera si no hay espacio)
try {
    // Sección crítica (por ejemplo, acceso a DB)
} finally {
    sem.release(); // 🚗 sale y libera espacio
}


Usos comunes:

Limitar accesos simultáneos a la base de datos.

Controlar operaciones intensivas en red o CPU.

🧩 7. Gradle y estructura del proyecto

Gradle automatiza la compilación, empaquetado y ejecución del proyecto.

📁 Estructura básica
managerServer/
├─ src/
│  ├─ main/java/
│  │  ├─ DBConfig/
│  │  ├─ daos/
│  │  ├─ model/
│  │  ├─ services/
│  │  └─ ManagerServer.java
├─ build.gradle
└─ settings.gradle

🔧 Comandos útiles
Acción	Comando
Compilar	./gradlew build
Ejecutar	./gradlew run
Limpiar	./gradlew clean
Empaquetar jar	./gradlew assemble
⚙️ 8. Ejemplo integrado: Servidor concurrente
import java.io.*;
import java.net.*;
import java.util.*;
import java.util.concurrent.*;
import com.google.gson.*;
import dtos.Request;
import model.Task;
import model.TaskStage;
import services.TaskServices;

public class ManagerServer {

    private final Gson gson;
    private final TaskServices services;
    private final ExecutorService pool;
    private final Semaphore dbSemaphore;

    private final int PORT = 5000;

    public static void main(String[] args) throws Exception {
        new ManagerServer();
    }

    public ManagerServer() throws Exception {
        gson = new GsonBuilder().excludeFieldsWithoutExposeAnnotation().create();
        services = new TaskServices();
        pool = Executors.newFixedThreadPool(10);
        dbSemaphore = new Semaphore(3);

        ServerSocket serverSocket = new ServerSocket(PORT);
        System.out.println("Servidor escuchando en puerto " + PORT);

        while (true) {
            Socket client = serverSocket.accept();
            pool.execute(() -> handleClient(client));
        }
    }

    private void handleClient(Socket sc) {
        try (Socket socket = sc;
             BufferedReader br = new BufferedReader(new InputStreamReader(socket.getInputStream()));
             BufferedWriter writer = new BufferedWriter(new OutputStreamWriter(socket.getOutputStream()))) {

            String line;
            while ((line = br.readLine()) != null) {
                Request rq = gson.fromJson(line, Request.class);
                JsonObject obj = rq.getData();
                String respJson;

                try {
                    switch (rq.getCommand()) {
                        case "CREATE_TASK":
                            dbSemaphore.acquire();
                            try {
                                Task t = gson.fromJson(obj, Task.class);
                                t = services.saveTask(t);
                                respJson = gson.toJson(t);
                            } finally {
                                dbSemaphore.release();
                            }
                            break;

                        case "GET_TASKS":
                            dbSemaphore.acquire();
                            try {
                                List<TaskStage> stages = services.getTask();
                                respJson = gson.toJson(stages);
                            } finally {
                                dbSemaphore.release();
                            }
                            break;

                        default:
                            respJson = gson.toJson(Map.of("error", "Operación no soportada"));
                    }
                } catch (Exception e) {
                    respJson = gson.toJson(Map.of("error", e.getMessage()));
                }

                writer.write(respJson + "\n");
                writer.flush();
            }
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}


Qué hace este servidor:

Escucha clientes en el puerto 5000.

Usa ThreadPool para manejar varios clientes.

Usa Semaphore para limitar operaciones simultáneas a la base de datos.

Serializa y deserializa mensajes con Gson (JSON).

🎯 9. Recomendaciones finales para el parcial

Entiende la relación entre DAO – JDBC – Service – Server.

Practica cómo usar ExecutorService, Semaphore y ServerSocket.

Recuerda que ConnectionManager se apoya en variables de entorno.

Usa try-with-resources para evitar fugas de recursos.

Comenta siempre tus métodos (qué hace, qué recibe, qué devuelve).
