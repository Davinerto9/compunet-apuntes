
# Guía Completa para Examen de Concurrencia, Redes y Persistencia en Java

##  Temas Cubiertos
1. [JDBC (Conexión Java – Base de Datos Relacional)](#1-jdbc-conexión-entre-java-y-bases-de-datos)
2. [Sockets TCP](#2-sockets-tcp)
3. [Thread Pools y Sincronización](#3-thread-pools-y-sincronización)
4. [Semáforos](#4-semáforos)
5. [Serialización JSON con GSON](#5-serialización-json-con-gson)
6. [Simulacro de Examen (Ejercicios Integradores)](#6-simulacro-de-examen-ejercicios-integradores)

---

## JDBC (Conexión entre Java y Bases de Datos)

### ¿Qué es?
**JDBC (Java Database Connectivity)** permite conectar una aplicación Java con bases de datos relacionales como **PostgreSQL, MySQL u Oracle**.

### Pasos de conexión
```java
Class.forName("org.postgresql.Driver");
Connection conn = DriverManager.getConnection(
    "jdbc:postgresql://localhost:5432/empresa", "usuario", "clave");
Statement st = conn.createStatement();
ResultSet rs = st.executeQuery("SELECT * FROM empleados");

while (rs.next()) {
    System.out.println(rs.getString("nombre"));
}

rs.close(); st.close(); conn.close();

```

### Estrategias de examen

-   Usa `PreparedStatement` para prevenir **inyección SQL**.
    
-   Cierra SIEMPRE los recursos (`close()`).
    
-   Preguntas típicas:
    
    -   Diferencias entre `Statement` y `PreparedStatement`.
        
    -   Cómo conectar Java con PostgreSQL.
        
    -   Cómo leer datos desde `ResultSet`.
        

----------

##  Sockets TCP

### ¿Qué es?

Un **socket TCP** permite la comunicación confiable entre un cliente y un servidor mediante el **protocolo TCP**.

### Servidor TCP

```java
ServerSocket server = new ServerSocket(5000);
Socket socket = server.accept();
BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream()));
PrintWriter out = new PrintWriter(socket.getOutputStream(), true);

String mensaje = in.readLine();
out.println("Servidor recibió: " + mensaje);

socket.close();
server.close();

```

### Cliente TCP

```java
Socket socket = new Socket("localhost", 5000);
PrintWriter out = new PrintWriter(socket.getOutputStream(), true);
BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream()));

out.println("Hola desde cliente!");
System.out.println(in.readLine());

socket.close();

```

### Estrategias de examen

-   Cliente usa `new Socket(host, port)`.
    
-   Servidor usa `ServerSocket.accept()`.
    
-   Si hay varios clientes, usa **hilos o ThreadPool**.
    

----------

## Thread Pools y Sincronización

### ¿Qué es?

Un **Thread Pool** administra un conjunto fijo de hilos reutilizables para ejecutar múltiples tareas concurrentes.

### Ejemplo de Thread Pool

```java
ExecutorService pool = Executors.newFixedThreadPool(3);

for (int i = 0; i < 5; i++) {
    final int id = i;
    pool.execute(() -> {
        System.out.println("Tarea " + id + " ejecutada por " + Thread.currentThread().getName());
    });
}

pool.shutdown();

```

### Sincronización

Controla el acceso a recursos compartidos.

```java
public class Contador {
    private int valor = 0;

    public synchronized void incrementar() {
        valor++;
    }

    public int getValor() { return valor; }
}

```

###  Estrategias de examen

-   `synchronized` bloquea métodos u objetos.
    
-   `ExecutorService` administra tareas concurrentes.
    
-   Evita condiciones de carrera y deadlocks.
    

----------

##  Semáforos

### ¿Qué es?

Un **Semaphore** controla cuántos hilos pueden acceder a un recurso al mismo tiempo.

### Ejemplo

```java
Semaphore semaforo = new Semaphore(2);

for (int i = 0; i < 5; i++) {
    new Thread(() -> {
        try {
            semaforo.acquire();
            System.out.println(Thread.currentThread().getName() + " accede al recurso");
            Thread.sleep(1000);
            semaforo.release();
        } catch (InterruptedException e) {}
    }).start();
}

```

### Estrategias de examen

-   `acquire()` bloquea si no hay permisos.
    
-   `release()` libera un permiso.
    
-   `Semaphore(1)` → mutex (exclusión mutua).
    

----------

## Serialización JSON con GSON

### ¿Qué es?

**GSON** convierte objetos Java a JSON y viceversa.

### Ejemplo

```java
import com.google.gson.Gson;

class Persona {
    String nombre;
    int edad;
    Persona(String n, int e) { this.nombre = n; this.edad = e; }
}

public class EjemploGson {
    public static void main(String[] args) {
        Gson gson = new Gson();
        Persona p = new Persona("David", 25);

        String json = gson.toJson(p);
        System.out.println("JSON: " + json);

        Persona copia = gson.fromJson(json, Persona.class);
        System.out.println("Objeto: " + copia.nombre + " - " + copia.edad);
    }
}

```

### Estrategias de examen

-   `toJson(obj)` → convierte a JSON.
    
-   `fromJson(json, Clase.class)` → reconstruye el objeto.
    
-   Se usa mucho para **guardar configuración o enviar datos por red.**
    

----------

## Simulacro de Examen (Ejercicios Integradores)

### 🧩 Ejercicio 1 – Servidor TCP con Hilos

**Enunciado:** Implementa un servidor TCP que atienda varios clientes a la vez. Cada cliente envía un mensaje que el servidor imprime.

**Solución corta:**

```java
ExecutorService pool = Executors.newFixedThreadPool(3);
ServerSocket server = new ServerSocket(5000);

while (true) {
    Socket cliente = server.accept();
    pool.execute(() -> {
        try (BufferedReader in = new BufferedReader(new InputStreamReader(cliente.getInputStream()))) {
            System.out.println("Mensaje: " + in.readLine());
        } catch (IOException e) {}
    });
}

```

**Conceptos usados:** Sockets TCP + ThreadPool

----------

### Ejercicio 2 – Control de acceso con Semáforo

**Enunciado:** Tres hilos simulan usuarios queriendo imprimir documentos, pero solo una impresora está disponible.

**Solución corta:**

```java
Semaphore sem = new Semaphore(1);

for (int i = 0; i < 3; i++) {
    new Thread(() -> {
        try {
            sem.acquire();
            System.out.println(Thread.currentThread().getName() + " imprime...");
            Thread.sleep(1000);
            sem.release();
        } catch (InterruptedException e) {}
    }).start();
}

```

**Conceptos usados:** Semáforos, sincronización

----------

### Ejercicio 3 – Conexión JDBC y persistencia

**Enunciado:** Crea un programa que conecte a PostgreSQL y registre un nuevo cliente.

**Solución corta:**

```java
Connection conn = DriverManager.getConnection(
    "jdbc:postgresql://localhost:5432/empresa", "user", "pass");
PreparedStatement ps = conn.prepareStatement("INSERT INTO cliente(nombre, correo) VALUES (?, ?)");
ps.setString(1, "David");
ps.setString(2, "david@mail.com");
ps.executeUpdate();
ps.close(); conn.close();

```

**Conceptos usados:** JDBC + PreparedStatement

----------

### Ejercicio 4 – Guardar datos recibidos por red en JSON

**Enunciado:** Un servidor TCP recibe objetos en formato JSON, los convierte a objeto Java y los guarda en archivo.

**Solución corta:**

```java
ServerSocket server = new ServerSocket(6000);
Socket socket = server.accept();

BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream()));
String json = in.readLine();

Gson gson = new Gson();
Persona p = gson.fromJson(json, Persona.class);
System.out.println("Recibido: " + p.nombre);

socket.close(); server.close();

```

**Conceptos usados:** Sockets + GSON + serialización

----------

### Ejercicio 5 – Sistema concurrente con BD y Thread Pool

**Enunciado:** Crea un servidor TCP que recibe mensajes de clientes y los guarda en la base de datos usando un pool de hilos.

**Solución corta:**

```java
ExecutorService pool = Executors.newFixedThreadPool(4);
ServerSocket server = new ServerSocket(7000);
Connection conn = DriverManager.getConnection(
    "jdbc:postgresql://localhost:5432/logs", "user", "pass");

while (true) {
    Socket cliente = server.accept();
    pool.execute(() -> {
        try {
            BufferedReader in = new BufferedReader(new InputStreamReader(cliente.getInputStream()));
            String msg = in.readLine();

            PreparedStatement ps = conn.prepareStatement("INSERT INTO mensajes(texto) VALUES (?)");
            ps.setString(1, msg);
            ps.executeUpdate();
            ps.close();
        } catch (Exception e) { e.printStackTrace(); }
    });
}

```

**Conceptos usados:** Sockets TCP + JDBC + Thread Pool

----------

## Recomendaciones Finales

### Antes del examen

-   Memoriza los métodos clave:
    
    -   JDBC → `getConnection`, `executeQuery`, `executeUpdate`
        
    -   Sockets → `accept`, `readLine`, `write`
        
    -   GSON → `toJson`, `fromJson`
        
    -   Semáforos → `acquire`, `release`
        
    -   ThreadPool → `execute`, `shutdown`
        
-   Practica **escribir código completo sin copiar y pegar.**
    
-   Identifica **palabras clave del enunciado** (concurrencia, red, sincronización).
    

### Durante el examen

-   Siempre **cierra recursos** (try-with-resources o `close()`).
    
-   Usa **mensajes de consola** para verificar flujo de ejecución.
    
-   Si piden “control de acceso”, piensa en **semáforo**.
    
-   Si piden “múltiples tareas simultáneas”, piensa en **thread pool**.
    
 ----
# REMATE


Perfecto ✅ — Aquí tienes un **`README.md` completo, detallado y claro**, que explica **cada uno de los 5 temas** (JDBC, Sockets TCP, Thread Pools y sincronización, Semáforos, y Serialización JSON con GSON), **todo orientado a Java**, e incluyendo **estrategias prácticas para examen** (qué estudiar, cómo reconocer preguntas típicas, y qué escribir o implementar bajo presión).

----------

## 1️⃣ JDBC (Conexión entre Java y Bases de Datos)

### 🧩 ¿Qué es?
**JDBC (Java Database Connectivity)** es una API que permite a Java conectarse con **bases de datos relacionales** (MySQL, PostgreSQL, Oracle, etc.) para ejecutar consultas SQL.

### ⚙️ Pasos de una conexión JDBC
1. **Registrar el driver**

   ```java
   Class.forName("org.postgresql.Driver");

   ```

2.  **Establecer conexión**
    
    ```java
    Connection conn = DriverManager.getConnection(
        "jdbc:postgresql://localhost:5432/mi_bd",
        "usuario",
        "contraseña"
    );
    
    ```
    
3.  **Crear y ejecutar sentencia**
    
    ```java
    Statement st = conn.createStatement();
    ResultSet rs = st.executeQuery("SELECT * FROM clientes");
    
    ```
    
4.  **Procesar resultados**
    
    ```java
    while (rs.next()) {
        System.out.println(rs.getString("nombre"));
    }
    
    ```
    
5.  **Cerrar recursos**
    
    ```java
    rs.close();
    st.close();
    conn.close();
    
    ```
    

### 🧠 Estrategias de examen

-   Aprende **las clases principales**: `Connection`, `Statement`, `PreparedStatement`, `ResultSet`.
    
-   Recuerda que `PreparedStatement` se usa para evitar **inyección SQL**.
    
-   Si te piden leer o escribir datos, **muestra siempre el cierre de recursos**.
    
-   Preguntas típicas:
    
    -   “¿Qué pasos sigues para conectar Java a una BD?”
        
    -   “¿Diferencias entre Statement y PreparedStatement?”
        
    -   “Escribe un código que inserte y consulte registros usando JDBC.”
        

----------

## 2️⃣ Sockets TCP

### 🧩 ¿Qué es?

Un **socket TCP** permite comunicación **bidireccional** entre dos programas (cliente-servidor) mediante el **protocolo TCP**.

### 🖥️ Servidor TCP

```java
import java.io.*;
import java.net.*;

public class ServidorTCP {
    public static void main(String[] args) throws IOException {
        ServerSocket server = new ServerSocket(5000);
        System.out.println("Servidor esperando conexión...");
        Socket socket = server.accept();

        BufferedReader in = new BufferedReader(
            new InputStreamReader(socket.getInputStream()));
        PrintWriter out = new PrintWriter(socket.getOutputStream(), true);

        String mensaje = in.readLine();
        System.out.println("Cliente dice: " + mensaje);
        out.println("Mensaje recibido: " + mensaje);

        socket.close();
        server.close();
    }
}

```

### 💻 Cliente TCP

```java
import java.io.*;
import java.net.*;

public class ClienteTCP {
    public static void main(String[] args) throws IOException {
        Socket socket = new Socket("localhost", 5000);

        BufferedReader in = new BufferedReader(
            new InputStreamReader(socket.getInputStream()));
        PrintWriter out = new PrintWriter(socket.getOutputStream(), true);

        out.println("Hola desde el cliente!");
        System.out.println("Servidor dice: " + in.readLine());

        socket.close();
    }
}

```

### 🧠 Estrategias de examen

-   Entiende **la diferencia entre TCP (orientado a conexión)** y **UDP (sin conexión)**.
    
-   Recuerda:
    
    -   Servidor usa `ServerSocket.accept()`.
        
    -   Cliente usa `new Socket(host, port)`.
        
-   Si te piden “multicliente”, usa **threads o thread pools** para manejar cada conexión.
    

----------

## 3️⃣ Thread Pools y Sincronización

### 🧩 ¿Qué es?

Un **Thread Pool (pool de hilos)** es un conjunto de hilos pre-creados que ejecutan tareas concurrentemente.  
Se usan para evitar el **costo de crear hilos nuevos constantemente**.

### ⚙️ Ejemplo de Thread Pool

```java
import java.util.concurrent.*;

public class EjemploThreadPool {
    public static void main(String[] args) {
        ExecutorService pool = Executors.newFixedThreadPool(3);

        for (int i = 1; i <= 5; i++) {
            final int tarea = i;
            pool.execute(() -> {
                System.out.println("Ejecutando tarea " + tarea + " en " + Thread.currentThread().getName());
            });
        }

        pool.shutdown();
    }
}

```

### 🔒 Sincronización

Evita **condiciones de carrera** (cuando dos hilos acceden al mismo recurso a la vez).

#### 🔹 Bloque sincronizado

```java
public synchronized void incrementar() {
    contador++;
}

```

o:

```java
synchronized (this) {
    contador++;
}

```

#### 🔹 Bloque con `ReentrantLock`

```java
Lock lock = new ReentrantLock();
lock.lock();
try {
    contador++;
} finally {
    lock.unlock();
}

```

### 🧠 Estrategias de examen

-   Identifica problemas de **race condition** o **deadlock**.
    
-   Recuerda: `synchronized` bloquea a nivel de método u objeto.
    
-   Si ves código con `ExecutorService`, explica que **gestiona tareas con hilos reutilizables**.
    
-   Preguntas típicas:
    
    -   “¿Qué ventaja tiene un thread pool sobre crear hilos manualmente?”
        
    -   “¿Qué hace synchronized?”
        
    -   “¿Qué pasa si dos hilos modifican la misma variable sin sincronización?”
        

----------

## 4️⃣ Semáforos

### 🧩 ¿Qué es?

Un **semáforo** controla el acceso a un recurso compartido limitando el número de hilos que pueden usarlo simultáneamente.

### ⚙️ Ejemplo de semáforo

```java
import java.util.concurrent.Semaphore;

public class EjemploSemaforo {
    static Semaphore semaforo = new Semaphore(2);

    public static void main(String[] args) {
        for (int i = 1; i <= 5; i++) {
            new Thread(new Trabajador(i)).start();
        }
    }

    static class Trabajador implements Runnable {
        int id;
        Trabajador(int id) { this.id = id; }

        public void run() {
            try {
                semaforo.acquire();
                System.out.println("Trabajador " + id + " accede al recurso");
                Thread.sleep(1000);
                System.out.println("Trabajador " + id + " libera el recurso");
                semaforo.release();
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }
    }
}

```

### 🧠 Estrategias de examen

-   Recuerda los métodos:
    
    -   `acquire()` → pide permiso (puede bloquear)
        
    -   `release()` → libera permiso
        
-   Si hay `Semaphore(1)`, se comporta como **un candado (mutex)**.
    
-   Preguntas típicas:
    
    -   “¿Qué diferencia hay entre synchronized y Semaphore?”
        
    -   “¿Qué pasa si no se llama release()?”
        
    -   “Simula una impresora compartida usando semáforos.”
        

----------

## 5️⃣ Serialización JSON con GSON

### 🧩 ¿Qué es?

**GSON** (Google Serialization/Deserialization) permite **convertir objetos Java a JSON y viceversa**.

### ⚙️ Ejemplo básico

```java
import com.google.gson.Gson;

class Persona {
    String nombre;
    int edad;

    Persona(String n, int e) { this.nombre = n; this.edad = e; }
}

public class EjemploGSON {
    public static void main(String[] args) {
        Gson gson = new Gson();

        Persona p = new Persona("David", 25);
        String json = gson.toJson(p);
        System.out.println("JSON: " + json);

        Persona p2 = gson.fromJson(json, Persona.class);
        System.out.println("Objeto: " + p2.nombre + " - " + p2.edad);
    }
}

```

### 🧠 Estrategias de examen

-   Recuerda los métodos:
    
    -   `toJson(obj)` → convierte objeto a cadena JSON
        
    -   `fromJson(cadena, Clase.class)` → convierte JSON a objeto
        
-   Posibles usos en examen:
    
    -   Guardar configuración en JSON.
        
    -   Serializar objetos a archivo.
        
-   Preguntas típicas:
    
    -   “Convierte una lista de objetos a JSON usando GSON.”
        
    -   “¿Qué ventaja tiene GSON frente a la serialización binaria?”
        
    -   “Explica cómo leer un archivo JSON y convertirlo en objetos Java.”
        

----------

# Inicialización de Gradle.build y settings
    
```java
subprojects{
    apply plugin : 'java'

    repositories{
       mavenCentral()

    }

    dependencies{
       // https://mvnrepository.com/artifact/org.postgresql/postgresql

      implementation 'org.postgresql:postgresql:42.7.8'

      // https://mvnrepository.com/artifact/com.google.code.gson/gson

      implementation 'com.google.code.gson:gson:2.10.1'

      testImplementation 'junit:junit:4.13.2'

    }

  

jar{
    manifest{
        attributes(
           'Main-Class': project.name.capitalize()
                  )
            }

    }

}
```

<details>
  <summary>Majin Buu TM</summary>
  
  ### Dao.java
  
  ```java
  package  daos;

import  java.util.List;

public  interface  Dao<T, P> {

public  List<T> findAll();

public  T  findById(P  id);

public  T  update(T  newEntity);

public  void  delete(T  entity);

public  void  save(T  entity);

}

  ```


### StageDao.java

  ```java
package  daos;

import  java.util.ArrayList;
import  java.util.List;
import  model.TaskStage;

  
public  class  StageDao  implements  Dao<TaskStage, Integer>{

  
private  List<TaskStage> stages  =  new  ArrayList<>();
private  int  count  =  0;

  

public  StageDao(){

TaskStage  todo  =  new  TaskStage();

todo.setName("TO DO");

todo.setDescription("Tasks to be done");

save(todo);

  

TaskStage  inProgress  =  new  TaskStage();

inProgress.setName("IN PROGRESS");

inProgress.setDescription("Tasks in progress");

save(inProgress);

  

TaskStage  done  =  new  TaskStage();

done.setName("DONE");

done.setDescription("Completed tasks");

save(done);

}

  

@Override

public  List<TaskStage> findAll() {

return  stages;

}

  

@Override

public  TaskStage  findById(Integer  id) {

return  stages.stream()

.filter(s  ->  s.getId() ==  id)

.findFirst().orElse(null);

}

  

@Override

public  TaskStage  update(TaskStage  newEntity) {

TaskStage  exist  =  findById(newEntity.getId());

if(exist  !=  null){

exist.setDescription(newEntity.getDescription());

exist.setName(newEntity.getName());

exist.setTasks(newEntity.getTasks());

}

return  exist;

}

  

@Override

public  void  delete(TaskStage  entity) {

TaskStage  ent  =  findById(entity.getId());

if(ent  !=  null){

stages.remove(ent);

}

}

  

@Override

public  void  save(TaskStage  entity) {

entity.setId(++count);

stages.add(entity);

}

}

  ```

### TaskDaoDB.java (DaoDB)

  ```java
  
  package daos;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.Statement;
import java.util.ArrayList;
import java.util.List;

import DBConfig.ConnectionManager;
import model.Task;
import model.TaskStage;

public class TaskDaoDB implements Dao<Task, Integer> {

    @Override
    public List<Task> findAll() {
        try {
            List<Task> tasks = new ArrayList<>();
            Connection conn = ConnectionManager.getInstance().getConnection();
            String query = "SELECT t.id, t.title, t.description, t.stage_id, s.name AS stage_name " +
                           "FROM task t JOIN task_stage s ON t.stage_id = s.id";

            Statement statement = conn.createStatement();
            ResultSet result = statement.executeQuery(query);

            while (result.next()) {
                Task t = new Task();
                t.setId(result.getInt("id"));
                t.setTitle(result.getString("title"));
                t.setDescription(result.getString("description"));

                TaskStage stage = new TaskStage();
                stage.setId(result.getInt("stage_id"));
                stage.setName(result.getString("stage_name"));
                t.setStage(stage);

                tasks.add(t);
            }

            conn.close();
            return tasks;
        } catch (Exception e) {
            throw new RuntimeException("Error fetching all tasks", e);
        }
    }

    @Override
    public Task findById(Integer id) {
        try {
            Connection conn = ConnectionManager.getInstance().getConnection();
            String query = "SELECT t.id, t.title, t.description, t.stage_id, s.name AS stage_name " +
                           "FROM task t JOIN task_stage s ON t.stage_id = s.id WHERE t.id = ?";

            PreparedStatement ps = conn.prepareStatement(query);
            ps.setInt(1, id);
            ResultSet result = ps.executeQuery();

            Task t = null;
            if (result.next()) {
                t = new Task();
                t.setId(result.getInt("id"));
                t.setTitle(result.getString("title"));
                t.setDescription(result.getString("description"));

                TaskStage stage = new TaskStage();
                stage.setId(result.getInt("stage_id"));
                stage.setName(result.getString("stage_name"));
                t.setStage(stage);
            }

            conn.close();
            return t;
        } catch (Exception e) {
            throw new RuntimeException("Error fetching task by id", e);
        }
    }

    @Override
    public void save(Task entity) {
        try {
            Connection conn = ConnectionManager.getInstance().getConnection();
            String query = "INSERT INTO task (title, description, stage_id) VALUES (?, ?, ?)";

            PreparedStatement ps = conn.prepareStatement(query);
            ps.setString(1, entity.getTitle());
            ps.setString(2, entity.getDescription());
            ps.setInt(3, entity.getStage().getId());

            ps.executeUpdate();
            conn.close();
        } catch (Exception e) {
            throw new RuntimeException("Error saving task", e);
        }
    }

    @Override
    public Task update(Task entity) {
        try {
            Connection conn = ConnectionManager.getInstance().getConnection();
            String query = "UPDATE task SET title = ?, description = ?, stage_id = ? WHERE id = ?";

            PreparedStatement ps = conn.prepareStatement(query);
            ps.setString(1, entity.getTitle());
            ps.setString(2, entity.getDescription());
            ps.setInt(3, entity.getStage().getId());
            ps.setInt(4, entity.getId());

            ps.executeUpdate();
            conn.close();

            return entity;
        } catch (Exception e) {
            throw new RuntimeException("Error updating task", e);
        }
    }

    @Override
    public void delete(Task entity) {
        try {
            Connection conn = ConnectionManager.getInstance().getConnection();
            String query = "DELETE FROM task WHERE id = ?";

            PreparedStatement ps = conn.prepareStatement(query);
            ps.setInt(1, entity.getId());

            ps.executeUpdate();
            conn.close();
        } catch (Exception e) {
            throw new RuntimeException("Error deleting task", e);
        }
    }
}

  ```

### Explicación breve por método:

-   **`findAll()`**  
    Retorna todas las tareas, uniendo `task` con `task_stage` para traer el nombre de la etapa.
    
-   **`findById(Integer id)`**  
    Busca una tarea específica por su ID. Usa `PreparedStatement` para evitar SQL injection.
    
-   **`save(Task entity)`**  
    Inserta una nueva fila en la tabla `task` con los datos de la entidad.
    
-   **`update(Task entity)`**  
    Modifica una tarea existente según su ID.
    
-   **`delete(Task entity)`**  
    Elimina la tarea de la base de datos según su ID.

### TaskMemDao.java (Memory Stg)
  ```java
  package  daos;
import  java.util.ArrayList;
import  java.util.List;
import  model.Task;

public  class  TaskMemDao  implements  Dao<Task, Integer>{

private  List<Task> tasks  =  new  ArrayList<>();
private  int  count  =  0;

  
@Override

public  List<Task> findAll() {

return  tasks;

}

  
@Override

public  Task  findById(Integer  id) {

return  tasks.stream()

.filter(t  ->  t.getId() ==  id)

.findFirst().orElse(null);

}

  
@Override

public  Task  update(Task  newEntity) {

Task  exist  =  findById(newEntity.getId());

if(exist  !=  null){

exist.setDescription(newEntity.getDescription());

exist.setTitle(newEntity.getTitle());

exist.setStage(newEntity.getStage());

exist.setDueDate(newEntity.getDueDate());

exist.setPriority(newEntity.getPriority());

}

return  exist;

}

  
@Override

public  void  delete(Task  entity) {

Task  ent  =  findById(entity.getId());

if(ent  !=  null){

tasks.remove(ent);

}

}

  
public  void  save(Task  entity){

entity.setId(++count);

tasks.add(entity);

}

}
  ```
`TaskMemDao` es una **implementación en memoria** del DAO de tareas (`Task`).  
En lugar de conectarse a una base de datos, **usa una lista en memoria (`ArrayList`)** para almacenar los objetos `Task`.

Esto se usa principalmente para **pruebas o prototipos rápidos**, cuando aún no se tiene la base de datos lista o cuando se quiere evitar dependencias externas.

### ConnectionManager.java
```java
package  DBConfig;

  

import  java.sql.Connection;
import  java.sql.DriverManager;

public  class  ConnectionManager {
private  String  url;
private  String  user;
private  String  password;

private  static  ConnectionManager  manager;

public  static  ConnectionManager  getInstance(){
if(manager  ==  null){
manager  =  new  ConnectionManager();
}
return  manager;
}

  

public  static  ConnectionManager  getInstance(String  url, String  user, String  password){

if(manager  ==  null){

manager  =  new  ConnectionManager(url, user, password);

}

return  manager;

}

  

private  ConnectionManager(String  url, String  user, String  password){

this.url  =  url;

this.user  =  user;

this.password  =  password;

}

  

private  ConnectionManager(){

this.url  =  System.getenv("url");

this.user  =  System.getenv("user");

this.password  =  System.getenv("password");

}

  

public  Connection  getConnection(){

try {

Class.forName("org.postgresql.Driver");

Connection  con  =  DriverManager.getConnection(url, user, password);

return  con;

} catch (Exception  e) {

e.printStackTrace();

}

return  null;

}

  
  

}
```

## 🧱 **Clase: `ConnectionManager`**

### 📋 **Propósito general**

Esta clase es un **Singleton** que se encarga de:

-   Administrar la conexión con la base de datos PostgreSQL.
    
-   Centralizar la configuración (`url`, `user`, `password`) para no repetirla en todos los DAOs.
    
-   Entregar un objeto `Connection` ya configurado y listo para usar cuando cualquier DAO lo necesite.
    

----------

## 🧩 **Desglose línea por línea**

```java
package DBConfig;

import java.sql.Connection;
import java.sql.DriverManager;

```

Importa las clases necesarias del paquete `java.sql` para trabajar con JDBC.

-   `Connection`: representa la conexión abierta con la base de datos.
    
-   `DriverManager`: se encarga de crear esa conexión.
    

----------

### 🔧 **Atributos privados**

```java
private String url;
private String user;
private String password;

```

Estos atributos almacenan las credenciales necesarias para conectarse a la base de datos.

Por ejemplo:

```env
url=jdbc:postgresql://localhost:5432/mi_basedatos
user=postgres
password=1234

```

----------

```java
private static ConnectionManager manager;

```

Aquí se guarda la **única instancia** (Singleton) del `ConnectionManager`.  
Así evitas tener varias configuraciones o múltiples instancias diferentes creando conexiones de manera desordenada.

----------

### 🧩 **Método Singleton — getInstance()**

```java
public static ConnectionManager getInstance(){
    if(manager == null){
        manager = new ConnectionManager();
    }
    return manager;
}

```

👉 Devuelve la **única instancia existente** del `ConnectionManager`.  
Si aún no existe, la crea usando el **constructor por defecto**, el cual carga las variables de entorno del sistema (`System.getenv`).

Esto permite que tu aplicación lea las credenciales desde variables seguras, sin escribirlas en el código fuente.

----------

### 🔧 **Sobrecarga — getInstance(url, user, password)**

```java
public static ConnectionManager getInstance(String url, String user, String password){
    if(manager == null){
        manager = new ConnectionManager(url, user, password);
    }
    return manager;
}

```

Permite crear la instancia inicial con parámetros explícitos (útil en pruebas o configuraciones manuales).  
Después de creada la primera instancia, **no se volverá a crear otra** (propiedad del patrón Singleton).

----------

### 🧱 **Constructores privados**

```java
private ConnectionManager(String url, String user, String password){
    this.url = url;
    this.user = user;
    this.password = password;
}

```

Constructor usado cuando se pasa la configuración manualmente.

```java
private ConnectionManager(){
    this.url = System.getenv("url");
    this.user = System.getenv("user");
    this.password = System.getenv("password");
}

```

Constructor por defecto que carga las credenciales desde el entorno del sistema.  
Así no tienes que poner contraseñas directamente en el código (buena práctica de seguridad).

----------

### 🔌 **Método principal: getConnection()**

```java
public Connection getConnection(){
    try {
        Class.forName("org.postgresql.Driver");
        Connection con = DriverManager.getConnection(url, user, password);
        return con;
    } catch (Exception e) {
        e.printStackTrace();
    }
    return null;
}

```

1.  **`Class.forName("org.postgresql.Driver")`**  
    Carga dinámicamente el driver de PostgreSQL en memoria, necesario para que `DriverManager` sepa cómo crear la conexión.
    
2.  **`DriverManager.getConnection(url, user, password)`**  
    Crea y devuelve un objeto `Connection` válido hacia tu base de datos.
    
3.  **Si ocurre un error**, lo imprime y retorna `null`.
    

----------

## 🧠 **En resumen**

Elemento

Descripción

**Patrón**

Singleton (solo una instancia global).

**Responsabilidad**

Centralizar la creación y entrega de conexiones JDBC.

**Ventaja**

Evita repetir configuración y facilita el cambio de base de datos.

**Usado por**

Todas las clases DAO (`TaskDaoDB`, `UserDaoDB`, etc.).

----------

### 🧩 **Ejemplo de uso desde un DAO**

```java
Connection conn = ConnectionManager.getInstance().getConnection();

```

Esto abrirá una conexión lista para ejecutar consultas SQL.

Y al final del DAO:

```java
conn.close();

```

para liberar recursos.

### Request.java (dtos)

```java
package  dtos;

  

import  com.google.gson.JsonObject;

import  com.google.gson.annotations.Expose;

  

public  class  Request {

@Expose  private  String  command;

@Expose  private  JsonObject  data;

  

public  Request(String  command, JsonObject  data) {

this.command  =  command;

this.data  =  data;

}

  

public  String  getCommand() {

return  command;

}

public  JsonObject  getData() {

return  data;

}

  

public  void  setCommand(String  command) {

this.command  =  command;

}

  

public  void  setData(JsonObject  data) {

this.data  =  data;

}

}
```

Tu clase `Request` pertenece al **paquete `dtos` (Data Transfer Objects)** y cumple un papel clave dentro de la comunicación cliente-servidor o de la capa de transporte de datos de una aplicación (por ejemplo, si usas **sockets TCP**, **APIs REST**, o **serialización JSON con GSON**).

----------

## 🧩 Clase: `Request`

```java
package dtos;

```

📦 Indica que la clase pertenece al paquete `dtos` (Data Transfer Objects), que agrupa las clases dedicadas a **transportar datos entre capas o sistemas** sin incluir lógica de negocio.

----------

### 📚 Importaciones

```java
import com.google.gson.JsonObject;
import com.google.gson.annotations.Expose;

```

-   `JsonObject`: es una clase de la librería **GSON** (de Google) que representa un objeto JSON manipulable en Java.
    
-   `@Expose`: anotación que indica a GSON que este campo **sí debe incluirse** cuando el objeto se convierte a o desde JSON (sirve para controlar qué se serializa).
    

----------

### 🧱 Atributos

```java
@Expose private String command;
@Expose private JsonObject data;

```

1.  **`command`**:  
    Es el **nombre de la acción o instrucción** que el cliente envía al servidor o viceversa.  
    Ejemplo: `"create_task"`, `"delete_user"`, `"list_projects"`.
    
2.  **`data`**:  
    Es un objeto JSON que contiene los **datos adicionales** necesarios para ejecutar ese comando.  
    Ejemplo:
    
    ```json
    {
      "title": "Implementar DAO",
      "description": "Crear clase TaskDaoDB"
    }
    
    ```
    

Ambos campos llevan `@Expose` para que se incluyan al serializar con GSON.

----------

### 🏗️ Constructor

```java
public Request(String command, JsonObject data) {
    this.command = command;
    this.data = data;
}

```

Permite crear una solicitud (`Request`) indicando:

-   Qué **comando** se va a ejecutar.
    
-   Qué **datos** acompañan ese comando.
    

Por ejemplo:

```java
JsonObject data = new JsonObject();
data.addProperty("taskId", 3);

Request req = new Request("delete_task", data);

```

----------

### ⚙️ Getters y Setters

```java
public String getCommand() { return command; }
public JsonObject getData() { return data; }
public void setCommand(String command) { this.command = command; }
public void setData(JsonObject data) { this.data = data; }

```

Permiten acceder y modificar los valores de los campos desde otras clases, cumpliendo con el principio de **encapsulamiento** en Java.

----------

## 🧠 ¿Para qué sirve esta clase?

La clase `Request` representa una **solicitud estructurada en formato JSON** que se puede enviar entre sistemas (por ejemplo, entre un **cliente y un servidor TCP o HTTP**) para comunicar una acción.

Se usa especialmente en:

-   **Aplicaciones con sockets TCP** (cliente-servidor).
    
-   **Servicios web RESTful**.
    
-   **Mensajería entre microservicios**.
    

----------

### 💬 Ejemplo de uso en comunicación cliente-servidor

#### 🧑‍💻 Cliente:

```java
JsonObject data = new JsonObject();
data.addProperty("title", "Aprender JDBC");
data.addProperty("priority", "alta");

Request req = new Request("create_task", data);

// Convertir el objeto a JSON para enviarlo por un socket:
String json = new Gson().toJson(req);
out.writeUTF(json);  // enviar al servidor

```

#### 🖥️ Servidor:

```java
String jsonReceived = in.readUTF();
Request req = new Gson().fromJson(jsonReceived, Request.class);

String command = req.getCommand();
JsonObject data = req.getData();

if(command.equals("create_task")) {
    String title = data.get("title").getAsString();
    // ... crear la tarea en la base de datos
}

```

----------

## 🧩 En resumen

Elemento

Descripción

**Paquete**

`dtos` (Data Transfer Objects)

**Rol**

Representa una solicitud genérica enviada en formato JSON

**Campos**

`command` (acción a ejecutar) y `data` (datos asociados)

**Librería usada**

`GSON` (serialización/deserialización JSON)

**Uso típico**

Comunicación entre cliente y servidor, usando sockets o APIs

### Task.java (model)

```java

package  model;

import  com.google.gson.annotations.Expose;

public  class  Task {
@Expose  private  int  id;
@Expose  private  String  title;
@Expose  private  String  description;
@Expose  private  String  dueDate;
@Expose  private  String  priority;

@Expose(serialize  =  false, deserialize  =  true)
private  TaskStage  stage;
public  Task(){
}
public  String  getDueDate() {

return  dueDate;

}

  

public  String  getPriority() {

return  priority;

}

  

public  void  setDueDate(String  dueDate) {

this.dueDate  =  dueDate;

}

  

public  void  setPriority(String  priority) {

this.priority  =  priority;

}

  

public  void  setId(int  id) {

this.id  =  id;

}

public  int  getId() {

return  id;

}

public  void  setTitle(String  name) {

this.title  =  name;

}

  

public  String  getDescription() {

return  description;

}

  

public  void  setDescription(String  description) {

this.description  =  description;

}

  

public  TaskStage  getStage() {

return  stage;

}

  

public  void  setStage(TaskStage  stage) {

this.stage  =  stage;

}

  

public  String  getTitle() {

return  title;

}

  

@Override

public  String  toString() {

return  id  +" - "  +title;

}

}
```
Tu clase `Task` pertenece al **paquete `model`** y representa una **entidad del dominio** dentro de tu aplicación.  
Es decir, un **modelo de negocio** que encapsula toda la información relevante de una tarea o actividad en tu sistema (por ejemplo, en un sistema de gestión de proyectos o tareas).

----------

## 🧩 Clase: `Task`

```java
package model;

```

📦 Indica que la clase pertenece al paquete `model`, donde normalmente se ubican las **entidades del dominio** o los modelos de datos de la aplicación.

----------

### 📚 Importación

```java
import com.google.gson.annotations.Expose;

```

Importa la anotación `@Expose` de la librería **GSON**, usada para controlar qué atributos se **serializan o deserializan** al convertir objetos a formato JSON (por ejemplo, al enviar una tarea por sockets).

----------

## 🧱 Atributos (Campos de la clase)

```java
@Expose private int id;
@Expose private String title;
@Expose private String description;
@Expose private String dueDate;
@Expose private String priority;

```

Estos son los datos principales que describen una tarea:

Atributo

Tipo

Descripción

`id`

`int`

Identificador único de la tarea (clave primaria).

`title`

`String`

Nombre o título de la tarea.

`description`

`String`

Descripción detallada de lo que se debe hacer.

`dueDate`

`String`

Fecha de vencimiento o límite para completar la tarea.

`priority`

`String`

Nivel de prioridad (por ejemplo: “Alta”, “Media”, “Baja”).

----------

### 🔄 Asociación con otra clase (`TaskStage`)

```java
@Expose(serialize = false, deserialize = true)
private TaskStage stage;

```

-   `TaskStage` representa la **etapa** o **estado** en que se encuentra la tarea (por ejemplo: _Pendiente_, _En progreso_, _Completada_).
    
-   La configuración de `@Expose`:
    
    -   `serialize = false`: no se incluye al convertir el objeto `Task` a JSON (por ejemplo, cuando se envía a un cliente).
        
    -   `deserialize = true`: sí se carga desde JSON cuando el cliente envía datos al servidor.
        

Esto se hace para evitar bucles o estructuras recursivas al convertir objetos (por ejemplo, si `TaskStage` también tiene una lista de tareas).

----------

## 🏗️ Constructores

```java
public Task() { }

```

Constructor vacío necesario para que:

-   GSON pueda crear instancias automáticamente durante la **deserialización JSON**.
    
-   Las clases DAO o controladores puedan instanciar tareas fácilmente antes de asignarles valores.
    

----------

## ⚙️ Getters y Setters

Todos los campos tienen sus respectivos **métodos de acceso y modificación**, siguiendo el principio de **encapsulamiento**.

Por ejemplo:

```java
public String getTitle() { return title; }
public void setTitle(String title) { this.title = title; }

```

Esto permite manipular los atributos desde otras clases sin exponerlos directamente.

----------

## 🧩 Método `toString()`

```java
@Override
public String toString() {
    return id + " - " + title;
}

```

Devuelve una representación **legible y resumida** del objeto `Task`.  
Por ejemplo:

```java
Task t = new Task();
t.setId(5);
t.setTitle("Diseñar interfaz");
System.out.println(t); // Imprime: 5 - Diseñar interfaz

```

Esto es muy útil para depuración o para mostrar tareas en una lista o consola.

----------

## 🧠 ¿Para qué sirve esta clase?

### 🎯 Propósito

`Task` es una **entidad del modelo de datos**, que representa la estructura base de una tarea dentro del sistema.  
Cumple el rol de **modelo de dominio** en el patrón **MVC (Model-View-Controller)** o en la arquitectura **DAO-DTO**.

----------

## 🔗 Cómo se conecta con las demás clases de tu proyecto

Capa

Clase

Relación con `Task`

**Model**

`Task`

Define la estructura de una tarea (datos del negocio).

**DAO**

`TaskDaoDB` / `TaskMemDao`

Se encargan de guardar, actualizar o eliminar instancias de `Task` en la base de datos o memoria.

**DTO**

`Request`

Transporta los datos de una `Task` (en formato JSON) entre cliente y servidor.

**DBConfig**

`ConnectionManager`

Permite a los DAOs conectarse al motor de base de datos (PostgreSQL).

----------

## TaskStage.java

```java
package  model;

  

import  java.util.ArrayList;

import  java.util.List;

  

import  com.google.gson.annotations.Expose;

  

public  class  TaskStage {

@Expose  private  int  id;

@Expose  private  String  name;

@Expose  private  String  description;

@Expose  private  List<Task> tasks;

  

public  TaskStage(int  id, String  name, String  description) {

this.id  =  id;

this.name  =  name;

this.description  =  description;

}

  

public  TaskStage(){

  

}

  

public  List<Task> getTasks() {

if (tasks  ==  null) {

tasks  =  new  ArrayList<>();

}

return  tasks;

}

  

public  void  setTasks(List<Task> tasks) {

this.tasks  =  tasks;

}

  

public  void  setId(int  id) {

this.id  =  id;

}

  

public  int  getId() {

return  id;

}

public  String  getName() {

return  name;

}

public  String  getDescription() {

return  description;

}

public  void  setName(String  name) {

this.name  =  name;

}

public  void  setDescription(String  description) {

this.description  =  description;

}

}
```

## 🧩 Clase: `TaskStage`

### 📘 Ubicación:

`package model;`

----------

### 🎯 Propósito general:

`TaskStage` representa **una etapa o fase dentro del flujo de trabajo de tareas** (por ejemplo: “Pendiente”, “En progreso”, “Completada”).  
Es un **modelo lógico** que agrupa un conjunto de tareas (`Task`) que están en esa etapa específica.

Sirve para **organizar tareas según su estado** y gestionar de forma estructurada los pasos de un proceso o proyecto.

----------

### 🧠 Atributos explicados:

Atributo

Tipo

Explicación

`@Expose private int id;`

`int`

Identificador único de la etapa (por ejemplo, 1 = “To Do”).

`@Expose private String name;`

`String`

Nombre descriptivo de la etapa (“En progreso”).

`@Expose private String description;`

`String`

Detalle o explicación sobre lo que significa esta etapa.

`@Expose private List<Task> tasks;`

`List<Task>`

Lista de todas las tareas que pertenecen a esta etapa. Puede estar vacía o nula.

> 🔹 La anotación `@Expose` indica que estos campos se pueden **serializar/deserializar en JSON** usando GSON (es decir, pueden convertirse a JSON o leerse desde JSON).

----------

### 🏗️ Constructores:

1.  **Constructor con parámetros:**
    
    ```java
    public TaskStage(int id, String name, String description)
    
    ```
    
    👉 Permite crear una etapa con sus datos completos.
    
2.  **Constructor vacío:**
    
    ```java
    public TaskStage()
    
    ```
    
    👉 Usado por frameworks o GSON para crear el objeto sin parámetros y luego llenar sus campos.
    

----------

### ⚙️ Métodos principales:

#### ✅ `getTasks()`

Devuelve la lista de tareas asociadas a la etapa.  
Si la lista es `null`, la inicializa con un nuevo `ArrayList`.

👉 Evita errores `NullPointerException`.

```java
if (tasks == null) {
    tasks = new ArrayList<>();
}
return tasks;

```

#### ✅ `setTasks(List<Task> tasks)`

Permite reemplazar la lista de tareas completa.

#### ✅ Getters y Setters

Permiten acceder y modificar cada campo (`id`, `name`, `description`).

----------

### 🔗 Relación con otras clases:

Clase relacionada

Relación

Explicación

**`Task`**

1:N (uno a muchos)

Una etapa (`TaskStage`) contiene **muchas tareas** (`Task`).

**`TaskMemDao`**

Indirecta

Este DAO maneja operaciones CRUD sobre `Task`, y cada tarea tiene asociada una etapa.

**`Request`**

Indirecta

Las peticiones del cliente pueden incluir datos JSON sobre etapas y tareas.

**`ConnectionManager`**

Indirecta

Si en el futuro se guardan las etapas en base de datos, se usará esta clase para la conexión.

----------

### 🧩 Ejemplo de uso:

```java
TaskStage todo = new TaskStage(1, "Pendiente", "Tareas aún no iniciadas");

Task task1 = new Task();
task1.setTitle("Preparar informe");
task1.setDescription("Informe mensual de progreso");
task1.setStage(todo);

todo.getTasks().add(task1);

System.out.println(todo.getName());        // "Pendiente"
System.out.println(todo.getTasks().size()); // 1

```

----------

### 🧭 En resumen:

Concepto

Descripción

**Rol**

Representar una etapa del flujo de tareas.

**Tipo de clase**

Modelo (parte del _Model_ en MVC).

**Uso principal**

Agrupar tareas y mantener su organización.

**Relaciones**

Contiene una lista de `Task`.

**Serialización**

Compatible con JSON mediante GSON (`@Expose`).

## TaskServices.java (services)

## 🧩 Clase: `TaskServices`

### 📘 Ubicación:

`package services;`

----------

### 🎯 Propósito general:

La clase `TaskServices` pertenece a la **capa de servicios** del sistema y actúa como un **intermediario entre la capa de datos (DAO)** y la **lógica de negocio**.

Su función principal es **gestionar las tareas (`Task`) y sus etapas (`TaskStage`)**, coordinando las operaciones CRUD (crear, leer, actualizar, eliminar) de manera controlada y coherente.

En otras palabras:

> 🧠 `TaskServices` aplica la lógica de negocio que combina las entidades `Task` y `TaskStage`, usando los DAO como capa de persistencia.

----------

### 🏗️ Atributos:

```java
private Dao<Task, Integer> repository;
private Dao<TaskStage, Integer> repositoryStage;

```

-   `repository`: se encarga de manejar todas las operaciones relacionadas con **tareas (`Task`)**.
    
    -   Implementado por `TaskMemDao`.
        
-   `repositoryStage`: se encarga de manejar todas las operaciones relacionadas con **etapas (`TaskStage`)**.
    
    -   Implementado por `StageDao`.
        

Ambos usan **el patrón DAO (Data Access Object)**, que separa la lógica de acceso a datos de la lógica de negocio.

----------

### ⚙️ Constructor:

```java
public TaskServices(){
    repository = new TaskMemDao();
    repositoryStage = new StageDao();
}

```

🔹 Este constructor **inicializa** los dos DAO:

-   `TaskMemDao`: gestiona tareas en memoria.
    
-   `StageDao`: gestiona las etapas en memoria.
    

Así, el servicio puede manipular tareas y etapas **sin depender directamente de la base de datos**, lo cual facilita pruebas o prototipos.

----------

### 🧠 Métodos principales:

#### ✅ 1. `public Task saveTask(Task t)`

Guarda una nueva tarea y la asocia a una etapa específica.

```java
TaskStage s = repositoryStage.findById(t.getStage().getId());
s.getTasks().add(t);
t.setStage(s);
repository.save(t);
return t;

```

**Explicación paso a paso:**

1.  Busca en memoria la etapa (`TaskStage`) correspondiente al ID que tiene la tarea.
    
2.  Agrega la tarea a la lista de tareas de esa etapa (`s.getTasks().add(t)`).
    
3.  Actualiza el campo `stage` dentro del objeto `Task`.
    
4.  Guarda la tarea en el DAO (`repository.save(t)`).
    
5.  Retorna la tarea creada.
    

📍 **Para qué sirve:**  
Registrar nuevas tareas y mantener la relación correcta entre `Task` y `TaskStage`.

----------

#### ✅ 2. `public Task changeStage(int taskId, int stageId)`

Cambia la etapa (estado) de una tarea existente.

```java
Task t = repository.findById(taskId);
TaskStage oldStage = t.getStage();
oldStage.getTasks().remove(t);
TaskStage s = repositoryStage.findById(stageId);
s.getTasks().add(t);
t.setStage(s);
repository.update(t);
return t;

```

**Explicación paso a paso:**

1.  Busca la tarea por su ID.
    
2.  Obtiene la etapa anterior (`oldStage`) y la elimina de su lista de tareas.
    
3.  Busca la nueva etapa (`stageId`).
    
4.  Agrega la tarea a la lista de tareas de la nueva etapa.
    
5.  Actualiza la tarea en el repositorio.
    
6.  Retorna la tarea modificada.
    

📍 **Para qué sirve:**  
Mover una tarea de una etapa a otra (por ejemplo, de _“Pendiente”_ a _“En progreso”_).

----------

#### ✅ 3. `public List<TaskStage> getTask()`

Devuelve **todas las etapas** disponibles junto con sus tareas.

```java
return repositoryStage.findAll();

```

📍 **Para qué sirve:**  
Permite listar todas las etapas y las tareas que contienen, útil para mostrar el tablero completo (como un “Kanban”).

----------

### 🔗 Relación con otras clases:

Clase

Rol

Relación

**`Task`**

Entidad de negocio

Representa una tarea manipulada por este servicio.

**`TaskStage`**

Entidad asociada

Agrupa las tareas según su estado o fase.

**`TaskMemDao`**

DAO (memoria)

Se usa como repositorio de tareas.

**`StageDao`**

DAO (memoria)

Se usa como repositorio de etapas.

**`Dao`**

Interfaz genérica

Define las operaciones básicas (`findAll`, `findById`, `update`, etc.).

----------

### 🧭 En resumen:

Elemento

Descripción

**Rol**

Lógica de negocio para manejar tareas y etapas.

**Capa**

Capa de servicios (_Service Layer_).

**Usa**

DAOs (`TaskMemDao`, `StageDao`) como fuente de datos.

**Funciones clave**

Crear tareas, cambiarles de etapa, listar etapas con tareas.

**Ventaja**

Desacopla la lógica de negocio del acceso a datos.

----------

### 💡 Ejemplo de uso:

```java
TaskServices service = new TaskServices();

// Crear una tarea
Task task = new Task();
task.setTitle("Revisar informe");
task.setStage(new TaskStage(1, "Pendiente", "Tareas aún no iniciadas"));

service.saveTask(task);

// Cambiarla de etapa
service.changeStage(task.getId(), 2); // Mover a etapa "En progreso"

// Ver todas las etapas
List<TaskStage> stages = service.getTask();
for (TaskStage s : stages) {
    System.out.println("Etapa: " + s.getName());
    for (Task t : s.getTasks()) {
        System.out.println("  - " + t.getTitle());
    }
}

```

----------
## ManagerServer.java

```java
import  java.io.BufferedReader;

import  java.io.BufferedWriter;

import  java.io.IOException;

import  java.io.InputStreamReader;

import  java.io.OutputStreamWriter;

import  java.net.ServerSocket;

import  java.net.Socket;

import  java.util.List;

import  java.util.Map;

  

import  com.google.gson.Gson;

import  com.google.gson.GsonBuilder;

import  com.google.gson.JsonObject;

  

import  dtos.Request;

import  model.Task;

import  model.TaskStage;

import  services.TaskServices;

  

public  class  ManagerServer {

  

private  Gson  gson;

private  TaskServices  services;

private  boolean  running;

  

public  static  void  main(String[] args) throws  Exception {

new  ManagerServer();

}

  

public  ManagerServer() throws  Exception {

gson  =  new  GsonBuilder().excludeFieldsWithoutExposeAnnotation().create();

services  =  new  TaskServices();

ServerSocket  socket  =  new  ServerSocket(5000);

running  =  true;

while (running) {

Socket  sc  =  socket.accept();

resolveClient(sc);

}

socket.close();

}

  

public  void  resolveClient(Socket  sc) throws  IOException {

try {

BufferedReader  br  =  new  BufferedReader(new  InputStreamReader(sc.getInputStream()));

BufferedWriter  writer  =  new  BufferedWriter(new  OutputStreamWriter(sc.getOutputStream()));

while (true) {

String  line  =  br.readLine();

Request  rq  =  gson.fromJson(line, Request.class);

JsonObject  obj  =  rq.getData();

String  resp  =  null;

try {

switch (rq.getCommand()) {

case  "CREATE_TASK":

Task  t  =  gson.fromJson(obj, Task.class);

t  =  services.saveTask(t);

resp  =  gson.toJson(t);

break;

case  "UPDATE_TASK":

String  taskId  =  obj.get("taskId").getAsString();

int  stage  =  obj.get("stage").getAsInt();

t  =  services.changeStage(Integer.parseInt(taskId), stage);

resp  =  gson.toJson(t);

break;

case  "GET_TASKS":

List<TaskStage> stages  =  services.getTask();

resp  =  gson.toJson(stages);

break;

case  "HELLO":

Map<String,String> hello  =  Map.of("message", "Hello from Java server");

resp  =  gson.toJson(hello);

break;

default:

Map<String,String> error  =  Map.of("error", "No support operation");

resp  =  gson.toJson(error);

break;

}

} catch (Exception  e) {

Map<String,String> error  =  Map.of("error", e.getMessage());

resp  =  gson.toJson(error);

e.printStackTrace();

}

writer.write(resp+"\n");

writer.flush();

}

} catch (Exception  e) {

e.printStackTrace();

sc.close();

}

}

  

}
```

Este código que muestras (`ManagerServer`) es la **pieza central de comunicación del sistema**, un **servidor TCP en Java** que usa **JSON (con Gson)** para intercambiar datos entre clientes y tu backend.  
Veamos **qué hace y para qué sirve cada parte**, paso a paso.

----------

## 🧩 Clase: `ManagerServer`

### 📘 Paquete:

Probablemente `package server;` (aunque no lo pusiste, suele ubicarse ahí).

----------

### 🎯 **Propósito general**

La clase `ManagerServer` implementa un **servidor TCP** que:

1.  Espera conexiones de clientes (por el puerto `5000`).
    
2.  Recibe **peticiones JSON** (representadas por la clase `Request`).
    
3.  Las procesa mediante la lógica de negocio en `TaskServices`.
    
4.  Envía una **respuesta JSON** al cliente.
    

En resumen:

> 🔄 Actúa como intermediario entre clientes TCP y la capa de servicios (`TaskServices`).

----------

## 🧠 **Estructura general**

### 🧩 Atributos principales:

```java
private Gson gson;
private TaskServices services;
private boolean running;

```

Atributo

Función

`gson`

Serializa y deserializa objetos Java ↔ JSON (usando `@Expose`).

`services`

Instancia de `TaskServices`, donde está la lógica de negocio (crear, mover y listar tareas).

`running`

Controla el ciclo principal del servidor.

----------

### 🚀 `public static void main(String[] args)`

```java
public static void main(String[] args) throws Exception {
    new ManagerServer();
}

```

📌 **Qué hace:**  
Ejecuta el servidor creando una instancia de `ManagerServer`, lo que inicia todo el proceso de escucha de clientes.

----------

### ⚙️ **Constructor del servidor**

```java
public ManagerServer() throws Exception {
    gson = new GsonBuilder().excludeFieldsWithoutExposeAnnotation().create();
    services = new TaskServices();
    ServerSocket socket = new ServerSocket(5000);
    running = true;
    while (running) {
        Socket sc = socket.accept();
        resolveClient(sc);
    }
    socket.close();
}

```

📋 **Paso a paso:**

1.  **Crea el motor Gson**  
    Configura Gson para usar solo campos marcados con `@Expose` (seguridad y limpieza en el JSON).
    
2.  **Inicializa los servicios de negocio**  
    Crea el objeto `TaskServices` que maneja las operaciones de tareas.
    
3.  **Crea el servidor TCP**
    
    ```java
    ServerSocket socket = new ServerSocket(5000);
    
    ```
    
    Inicia el servidor en el **puerto 5000**, donde esperará conexiones entrantes.
    
4.  **Escucha clientes**
    
    ```java
    while (running) {
        Socket sc = socket.accept();
        resolveClient(sc);
    }
    
    ```
    
    Cada vez que un cliente se conecta, lo atiende con el método `resolveClient`.
    
5.  **Cierre controlado**  
    Cuando `running` sea falso (no implementado aún), cierra el socket.
    

📍 **Para qué sirve:**  
Es el **bucle principal del servidor**. Mantiene vivo el servidor escuchando y atendiendo clientes.

----------

### 🔧 **Método `resolveClient(Socket sc)`**

Este método maneja **toda la interacción con un cliente conectado**.

```java
BufferedReader br = new BufferedReader(new InputStreamReader(sc.getInputStream()));
BufferedWriter writer = new BufferedWriter(new OutputStreamWriter(sc.getOutputStream()));

```

👉 Prepara los canales de entrada/salida del socket (lectura y escritura de texto).

----------

#### 🔁 Bucle principal de comunicación:

```java
while (true) {
    String line = br.readLine();
    Request rq = gson.fromJson(line, Request.class);
    JsonObject obj = rq.getData();
    String resp = null;

```

-   Espera que el cliente envíe una línea en formato JSON.
    
-   La convierte en un objeto `Request` (tiene `command` y `data`).
    
-   Extrae la parte útil (`data`) para procesarla.
    

----------

### 🧭 **Procesamiento de comandos**

El servidor soporta varios **comandos** según el campo `command` del `Request`.

----------

#### 1️⃣ `"CREATE_TASK"`

```java
Task t = gson.fromJson(obj, Task.class);
t = services.saveTask(t);
resp = gson.toJson(t);

```

🧩 **Qué hace:**

-   Convierte el JSON recibido en un objeto `Task`.
    
-   Lo guarda usando `TaskServices.saveTask()`.
    
-   Devuelve la tarea creada (como JSON).
    

📍 **Para qué sirve:**  
Permite a un cliente crear una nueva tarea.

----------

#### 2️⃣ `"UPDATE_TASK"`

```java
String taskId = obj.get("taskId").getAsString();
int stage = obj.get("stage").getAsInt();
t = services.changeStage(Integer.parseInt(taskId), stage);
resp = gson.toJson(t);

```

🧩 **Qué hace:**

-   Lee el ID de la tarea y la nueva etapa.
    
-   Cambia la etapa con `changeStage()`.
    
-   Devuelve la tarea actualizada.
    

📍 **Para qué sirve:**  
Mover una tarea de una etapa a otra.

----------

#### 3️⃣ `"GET_TASKS"`

```java
List<TaskStage> stages = services.getTask();
resp = gson.toJson(stages);

```

🧩 **Qué hace:**

-   Obtiene todas las etapas y sus tareas.
    
-   Devuelve un JSON con la lista.
    

📍 **Para qué sirve:**  
Permite visualizar el tablero completo de tareas.

----------

#### 4️⃣ `"HELLO"`

```java
Map<String,String> hello = Map.of("message", "Hello from Java server");
resp = gson.toJson(hello);

```

🧩 **Qué hace:**

-   Devuelve un simple mensaje de saludo.
    
-   Sirve como **prueba de conexión**.
    

----------

#### 5️⃣ `default`

```java
Map<String,String> error = Map.of("error", "No support operation");
resp = gson.toJson(error);

```

🧩 Devuelve un error si el comando no es reconocido.

----------

### ⚠️ Manejo de errores

```java
} catch (Exception e) {
    Map<String,String> error = Map.of("error", e.getMessage());
    resp = gson.toJson(error);
    e.printStackTrace();
}

```

📍 Si ocurre cualquier error (por ejemplo, un ID inexistente o un JSON mal formado), el servidor responde con un JSON que contiene el mensaje de error.

----------

### 📨 Envío de respuesta

```java
writer.write(resp + "\n");
writer.flush();

```

📤 Envía la respuesta al cliente (terminada en salto de línea).

----------

### 🛑 Cierre del cliente

```java
} catch (Exception e) {
    e.printStackTrace();
    sc.close();
}

```

Si algo falla, el servidor **cierra el socket** del cliente.

----------

## 🧭 **Resumen general**

Elemento

Descripción

**Tipo de clase**

Servidor TCP con comunicación JSON

**Puerto**

5000

**Formato de mensajes**

JSON basado en la clase `Request`

**Biblioteca usada**

`Gson` (Google JSON)

**Servicios usados**

`TaskServices` para lógica de tareas y etapas

**Flujo**

Cliente envía JSON → Servidor procesa comando → Responde JSON

**Protocolos usados**

TCP, con flujo de texto lineal

----------

## 💡 Ejemplo de interacción cliente-servidor

### 🧠 Cliente envía:

```json
{
  "command": "CREATE_TASK",
  "data": {
    "title": "Revisar código",
    "description": "Analizar y corregir errores",
    "priority": "Alta",
    "stage": {"id": 1}
  }
}

```

### 💬 Servidor responde:

```json
{
  "id": 1,
  "title": "Revisar código",
  "description": "Analizar y corregir errores",
  "priority": "Alta"
}

```

---------
</details>

