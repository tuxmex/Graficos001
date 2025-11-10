# Manual Completo: App de Meditación y Autocuidado con Jetpack Compose
## 📚 Introducción Pedagógica

Estimados estudiantes, vamos a construir juntos una aplicación profesional de Android que nos ayudará a entender conceptos fundamentales del desarrollo moderno. Imaginen que están creando una aplicación similar a apps populares como "Calm" o "Headspace", pero aprenderán a construirla desde cero.

### ¿Qué vamos a aprender?

Jetpack Compose (la forma moderna de crear interfaces en Android)
Gráficos interactivos (como los que ven en sus apps de salud)
Base de datos local (Room - para guardar información sin internet)
Arquitectura MVVM (el patrón que usan las grandes empresas)


## 🎯 Fase 1: Configuración del Proyecto

### Paso 1.1: Crear el Proyecto en Android Studio
Analogía de la vida real: Esto es como preparar tu mesa de trabajo antes de cocinar. Necesitas todos los ingredientes y utensilios listos.

Abre Android Studio
Selecciona: New Project → Empty Activity
Configura:

Name: MeditationTracker
Package name: com.tuescuela.meditationtracker
Minimum SDK: API 26 (Android 8.0) - Cubre el 95% de dispositivos
Build configuration language: Kotlin DSL



### Paso 1.2: Configurar Dependencias (build.gradle.kts)
Explicación detallada: Las dependencias son como importar librerías en una biblioteca. En vez de escribir todo desde cero, usamos código ya probado y optimizado.
```kotlin 
// build.gradle.kts (Module: app)
plugins {
id("com.android.application")
id("org.jetbrains.kotlin.android")
id("com.google.devtools.ksp") version "1.9.20-1.0.14" // Para Room
}

android {
namespace = "com.tuescuela.meditationtracker"
compileSdk = 34

    defaultConfig {
        applicationId = "com.tuescuela.meditationtracker"
        minSdk = 26
        targetSdk = 34
        versionCode = 1
        versionName = "1.0"
    }

    buildFeatures {
        compose = true // Activamos Jetpack Compose
    }

    composeOptions {
        kotlinCompilerExtensionVersion = "1.5.4"
    }

    compilerOptions {
        jvmTarget = JavaVersion.VERSION_17
    }
}

dependencies {
// Compose - La base de nuestra UI moderna
val composeBom = platform("androidx.compose:compose-bom:2024.02.00")
implementation(composeBom)
implementation("androidx.compose.ui:ui")
implementation("androidx.compose.material3:material3")
implementation("androidx.compose.ui:ui-tooling-preview")
debugImplementation("androidx.compose.ui:ui-tooling")

    // Room - Nuestra base de datos local
    val roomVersion = "2.6.1"
    implementation("androidx.room:room-runtime:$roomVersion")
    implementation("androidx.room:room-ktx:$roomVersion")
    ksp("androidx.room:room-compiler:$roomVersion")
    
    // ViewModel - Para manejar la lógica de negocio
    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.7.0")
    implementation("androidx.lifecycle:lifecycle-runtime-compose:2.7.0")
    
    // Gráficos - Para nuestros charts hermosos
    implementation("com.github.PhilJay:MPAndroidChart:v3.1.0")
    
    // Navegación
    implementation("androidx.navigation:navigation-compose:2.7.6")
    
    // Coroutines - Para operaciones asíncronas
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3")
}
```
Nota importante: También necesitas agregar en el settings.gradle.kts:
```
kotlindependencyResolutionManagement {
repositories {
google()
mavenCentral()
maven { url = uri("https://jitpack.io") } // Para MPAndroidChart
}
}
```
## 🗄️ Fase 2: Base de Datos con Room
### Paso 2.1: Crear la Entidad (Modelo de Datos)
Analogía: Una entidad es como un formulario que defines. Imagina una ficha médica: tiene campos específicos (nombre, edad, presión, etc.). Aquí definimos qué datos guardaremos de cada sesión de meditación.
```kotlin
// data/database/MeditationSession.kt
package com.tuescuela.meditationtracker.data.database

import androidx.room.Entity
import androidx.room.PrimaryKey
import java.util.Date

/**
* Entidad que representa una sesión de meditación
* @property id: Identificador único (como tu número de estudiante)
* @property type: Tipo de práctica (meditación, respiración, yoga)
* @property durationMinutes: Duración en minutos
* @property date: Fecha y hora de la sesión
* @property mood: Estado de ánimo después (1-5)
* @property notes: Notas personales opcionales
  */
  @Entity(tableName = "meditation_sessions")
  data class MeditationSession(
  @PrimaryKey(autoGenerate = true)
  val id: Long = 0,

  val type: SessionType,
  val durationMinutes: Int,
  val date: Long = System.currentTimeMillis(), // Timestamp
  val mood: Int, // 1 (muy mal) a 5 (excelente)
  val notes: String = ""
  )

/**
* Tipos de sesiones disponibles
* Enum = lista fija de opciones (como días de la semana)
  */
  enum class SessionType {
  MEDITATION,      // Meditación guiada
  BREATHING,       // Ejercicios de respiración
  YOGA,           // Práctica de yoga
  JOURNALING,     // Escritura reflexiva
  GRATITUDE       // Práctica de gratitud
  }
```
#### Explicación de conceptos:

@Entity: Le dice a Room "esto es una tabla de base de datos"
@PrimaryKey(autoGenerate = true): Como el número de matrícula, se genera automáticamente
Long para fecha: Se guarda como milisegundos desde 1970 (estándar Unix)

### Paso 2.2: Crear el DAO (Data Access Object)
Analogía: El DAO es como el bibliotecario. Tú no entras al almacén a buscar libros directamente, le pides al bibliotecario y él te los trae. El DAO es quien "habla" con la base de datos.
```kotlin
// data/database/MeditationDao.kt
package com.tuescuela.meditationtracker.data.database

import androidx.room.*
import kotlinx.coroutines.flow.Flow

/**
* DAO: Define TODAS las operaciones con la base de datos
* Es como el menú de un restaurante: lista todo lo que puedes pedir
  */
  @Dao
  interface MeditationDao {

  /**
    * Insertar una nueva sesión
    * @return el ID de la sesión insertada
    *
    * Ejemplo de uso: Cuando el usuario termina una meditación de 10 minutos
      */
      @Insert(onConflict = OnConflictStrategy.REPLACE)
      suspend fun insertSession(session: MeditationSession): Long

  /**
    * Obtener TODAS las sesiones ordenadas por fecha (más reciente primero)
    * Flow = flujo de datos reactivo (se actualiza automáticamente)
    *
    * Analogía: Como una suscripción a un canal de YouTube,
    * te notifica cuando hay contenido nuevo
      */
      @Query("SELECT * FROM meditation_sessions ORDER BY date DESC")
      fun getAllSessions(): Flow<List<MeditationSession>>

  /**
    * Obtener sesiones de los últimos N días
    * Útil para gráficos semanales o mensuales
      */
      @Query("""
      SELECT * FROM meditation_sessions
      WHERE date >= :startDate
      ORDER BY date DESC
      """)
      fun getSessionsSince(startDate: Long): Flow<List<MeditationSession>>

  /**
    * Obtener sesiones por tipo
    * Ejemplo: Solo meditaciones, o solo yoga
      */
      @Query("SELECT * FROM meditation_sessions WHERE type = :type ORDER BY date DESC")
      fun getSessionsByType(type: SessionType): Flow<List<MeditationSession>>

  /**
    * Obtener estadísticas: total de minutos por tipo
    * Esto alimentará nuestro gráfico de pastel
      */
      @Query("""
      SELECT type, SUM(durationMinutes) as total
      FROM meditation_sessions
      WHERE date >= :startDate
      GROUP BY type
      """)
      fun getTotalMinutesByType(startDate: Long): Flow<List<TypeDuration>>

  /**
    * Obtener minutos diarios para el gráfico de barras
      */
      @Query("""
      SELECT date, SUM(durationMinutes) as totalMinutes
      FROM meditation_sessions
      WHERE date >= :startDate
      GROUP BY DATE(date / 1000, 'unixepoch')
      ORDER BY date ASC
      """)
      fun getDailyMinutes(startDate: Long): Flow<List<DailyMinutes>>

  /**
    * Eliminar una sesión
    * Por si el usuario comete un error al registrar
      */
      @Delete
      suspend fun deleteSession(session: MeditationSession)

  /**
    * Actualizar una sesión existente
      */
      @Update
      suspend fun updateSession(session: MeditationSession)
      }

/**
* Clases auxiliares para queries específicas
  */
  data class TypeDuration(
  val type: SessionType,
  val total: Int
  )

data class DailyMinutes(
val date: Long,
val totalMinutes: Int
)
```

#### Conceptos clave explicados:

suspend: Funciones que se ejecutan en segundo plano (no bloquean la UI)

Analogía: Como pedir comida a domicilio, no te quedas esperando en la puerta, haces otras cosas


Flow: Flujo reactivo de datos

Analogía: Como Netflix, se actualiza automáticamente cuando hay nuevo contenido


Queries SQL: Lenguaje para "hablar" con bases de datos

SELECT: "Dame estos datos"
WHERE: "Que cumplan esta condición"
ORDER BY: "Ordénalos así"
GROUP BY: "Agrúpalos por categoría"



### Paso 2.3: Crear la Base de Datos
Analogía: La base de datos es como el edificio de la biblioteca. Contiene todas las salas (tablas) y define las reglas generales.

```kotlin
// data/database/MeditationDatabase.kt
package com.tuescuela.meditationtracker.data.database

import android.content.Context
import androidx.room.Database
import androidx.room.Room
import androidx.room.RoomDatabase
import androidx.room.TypeConverters

/**
* Base de datos principal de la aplicación
*
* @Database: Anotación que define:
* - entities: Qué tablas tiene (como salas en un edificio)
* - version: Número de versión (si cambias estructura, aumenta esto)
* - exportSchema: Guardar historial de cambios (buena práctica)
    */
    @Database(
    entities = [MeditationSession::class],
    version = 1,
    exportSchema = true
    )
    @TypeConverters(Converters::class)
    abstract class MeditationDatabase : RoomDatabase() {

/**
    * Función abstracta que Room implementa automáticamente
    * Retorna nuestro DAO (el bibliotecario)
      */
      abstract fun meditationDao(): MeditationDao

companion object {
/**
* Singleton: Solo una instancia de la base de datos
* Analogía: Solo hay UNA biblioteca central, no una por persona
*
* @Volatile: Asegura que todos los threads vean el mismo valor
*/
@Volatile
private var INSTANCE: MeditationDatabase? = null

     /**
      * Obtener la instancia de la base de datos
      * Synchronized: Solo un thread puede crear la instancia a la vez
      * 
      * Analogía: Como formar fila, uno a la vez
      */
     fun getDatabase(context: Context): MeditationDatabase {
         return INSTANCE ?: synchronized(this) {
             val instance = Room.databaseBuilder(
                 context.applicationContext,
                 MeditationDatabase::class.java,
                 "meditation_database" // Nombre del archivo
             )
                 // Estrategias opcionales:
                 // .fallbackToDestructiveMigration() // Si hay error, borra todo (solo en desarrollo)
                 .build()
             
             INSTANCE = instance
             instance
         }
     }
}
}

/**
* Converters: Para tipos de datos que Room no entiende nativamente
* Room solo entiende tipos primitivos (Int, String, Long, etc.)
* Necesitamos convertir Date y Enum a tipos que Room entienda
  */
  class Converters {

  /**
    * Convertir SessionType (enum) a String para guardar en BD
      */
      @TypeConverter
      fun fromSessionType(type: SessionType): String {
      return type.name
      }

  /**
    * Convertir String a SessionType al leer de BD
      */
      @TypeConverter
      fun toSessionType(value: String): SessionType {
      return SessionType.valueOf(value)
      }
      }
```
Explicación de conceptos avanzados:

Singleton Pattern:

¿Por qué? Abrir una base de datos es costoso (como encender un horno)
Solución: Una sola instancia compartida por toda la app
Ejemplo real: El Google Maps en tu teléfono es un singleton


Thread Safety (@Volatile y synchronized):

Problema: Dos partes de la app podrían intentar crear la BD simultáneamente
Solución: Locks para que solo uno pase a la vez
Analogía: Como el baño, tiene un seguro para que no entren dos personas


TypeConverters:

Problema: Room solo entiende tipos simples
Solución: Convertimos tipos complejos a simples
Ejemplo: Como traducir de español a inglés y viceversa




## 🏗️ Fase 3: Repositorio (Capa de Datos)

Concepto fundamental: El repositorio es el intermediario entre tu UI y la base de datos. Es como el gerente de un banco: tú no vas directamente a la bóveda, le pides al gerente.
```kotlin
// data/repository/MeditationRepository.kt
package com.tuescuela.meditationtracker.data.repository

import com.tuescuela.meditationtracker.data.database.*
import kotlinx.coroutines.flow.Flow
import java.util.Calendar

/**
* Repositorio: Única fuente de verdad para los datos
*
* Ventajas de usar un repositorio:
* 1. Abstracción: La UI no sabe de dónde vienen los datos (BD, API, caché)
* 2. Testing: Fácil de probar con datos falsos
* 3. Mantenibilidad: Si cambias la BD, solo cambias aquí
*
* Analogía: Como Amazon, tú pides productos sin saber de qué bodega vienen
  */
  class MeditationRepository(private val dao: MeditationDao) {

  /**
    * Obtener todas las sesiones
    * Flow permite que la UI se actualice automáticamente
      */
      val allSessions: Flow<List<MeditationSession>> = dao.getAllSessions()

  /**
    * Insertar una nueva sesión
    *
    * @param session: La sesión a guardar
    * @return El ID generado
    *
    * Ejemplo de uso:
    * val id = repository.insertSession(
    *     MeditationSession(
    *         type = SessionType.MEDITATION,
    *         durationMinutes = 15,
    *         mood = 4,
    *         notes = "Me sentí tranquilo"
    *     )
    * )
      */
      suspend fun insertSession(session: MeditationSession): Long {
      return dao.insertSession(session)
      }

  /**
    * Obtener sesiones de la última semana
    * Útil para mostrar progreso reciente
      */
      fun getWeeklySessions(): Flow<List<MeditationSession>> {
      val weekAgo = getDateDaysAgo(7)
      return dao.getSessionsSince(weekAgo)
      }

  /**
    * Obtener sesiones del último mes
    * Para estadísticas mensuales
      */
      fun getMonthlySessions(): Flow<List<MeditationSession>> {
      val monthAgo = getDateDaysAgo(30)
      return dao.getSessionsSince(monthAgo)
      }

  /**
    * Obtener datos para gráfico de pastel
    * Muestra distribución de tiempo por tipo de práctica
    *
    * Ejemplo de resultado:
    * - Meditación: 120 minutos (50%)
    * - Yoga: 80 minutos (33%)
    * - Respiración: 40 minutos (17%)
        */
        fun getPieChartData(days: Int = 30): Flow<List<TypeDuration>> {
        val startDate = getDateDaysAgo(days)
        return dao.getTotalMinutesByType(startDate)
        }

  /**
    * Obtener datos para gráfico de barras
    * Muestra minutos diarios de práctica
    *
    * Ejemplo de resultado:
    * - Lunes: 20 minutos
    * - Martes: 15 minutos
    * - Miércoles: 0 minutos
    * - etc.
        */
        fun getBarChartData(days: Int = 7): Flow<List<DailyMinutes>> {
        val startDate = getDateDaysAgo(days)
        return dao.getDailyMinutes(startDate)
        }

  /**
    * Eliminar una sesión
      */
      suspend fun deleteSession(session: MeditationSession) {
      dao.deleteSession(session)
      }

  /**
    * Actualizar una sesión existente
      */
      suspend fun updateSession(session: MeditationSession) {
      dao.updateSession(session)
      }

  /**
    * Obtener sesiones por tipo específico
      */
      fun getSessionsByType(type: SessionType): Flow<List<MeditationSession>> {
      return dao.getSessionsByType(type)
      }

  /**
    * Calcular estadísticas generales
    * Retorna un objeto con métricas útiles
      */
      suspend fun getStatistics(sessions: List<MeditationSession>): SessionStatistics {
      return SessionStatistics(
      totalSessions = sessions.size,
      totalMinutes = sessions.sumOf { it.durationMinutes },
      averageMinutes = if (sessions.isNotEmpty())
      sessions.sumOf { it.durationMinutes } / sessions.size
      else 0,
      averageMood = if (sessions.isNotEmpty())
      sessions.sumOf { it.mood }.toFloat() / sessions.size
      else 0f,
      mostFrequentType = sessions
      .groupBy { it.type }
      .maxByOrNull { it.value.size }
      ?.key ?: SessionType.MEDITATION
      )
      }

  /**
    * Función auxiliar: Obtener fecha hace X días
    * Útil para filtrar por rangos de tiempo
      */
      private fun getDateDaysAgo(days: Int): Long {
      val calendar = Calendar.getInstance()
      calendar.add(Calendar.DAY_OF_YEAR, -days)
      calendar.set(Calendar.HOUR_OF_DAY, 0)
      calendar.set(Calendar.MINUTE, 0)
      calendar.set(Calendar.SECOND, 0)
      calendar.set(Calendar.MILLISECOND, 0)
      return calendar.timeInMillis
      }
      }

/**
* Data class para estadísticas
* Agrupa métricas útiles en un solo objeto
  */
  data class SessionStatistics(
  val totalSessions: Int,
  val totalMinutes: Int,
  val averageMinutes: Int,
  val averageMood: Float,
  val mostFrequentType: SessionType
  )
```

## 🎨 Fase 4: ViewModel (Lógica de Negocio)

Concepto clave: El ViewModel es el cerebro de tu pantalla. Maneja la lógica, prepara los datos y sobrevive a cambios de configuración (como rotar el teléfono).
Analogía: Es como el chef en un restaurante. Los meseros (UI) toman pedidos, el chef (ViewModel) prepara la comida, y la cocina (repositorio) tiene los ingredientes.
```kotlin
// ui/viewmodel/MeditationViewModel.kt
package com.tuescuela.meditationtracker.ui.viewmodel

import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.tuescuela.meditationtracker.data.database.MeditationSession
import com.tuescuela.meditationtracker.data.database.SessionType
import com.tuescuela.meditationtracker.data.repository.MeditationRepository
import com.tuescuela.meditationtracker.data.repository.SessionStatistics
import kotlinx.coroutines.flow.*
import kotlinx.coroutines.launch

/**
* ViewModel principal de la aplicación
*
* Responsabilidades:
* 1. Exponer datos a la UI de forma reactiva (StateFlow)
* 2. Manejar eventos del usuario (clicks, inputs)
* 3. Coordinar operaciones con el repositorio
* 4. Mantener el estado de la UI
*
* NO debe:
* - Referenciar Views directamente
* - Contener Context de Android
* - Tener lógica de UI (colores, layouts, etc.)
    */
    class MeditationViewModel(
    private val repository: MeditationRepository
    ) : ViewModel() {

/**
    * StateFlow: Flujo de estado observable
    * La UI se suscribe y se actualiza automáticamente
    *
    * Analogía: Como un tablero de aeropuerto que muestra vuelos en tiempo real
      */

// Lista de todas las sesiones
val allSessions: StateFlow<List<MeditationSession>> = repository.allSessions
.stateIn(
scope = viewModelScope,
started = SharingStarted.WhileSubscribed(5000), // Se mantiene activo 5s después de que la UI se desuscribe
initialValue = emptyList()
)

// Sesiones de la semana
val weeklySessions: StateFlow<List<MeditationSession>> = repository.getWeeklySessions()
.stateIn(
scope = viewModelScope,
started = SharingStarted.WhileSubscribed(5000),
initialValue = emptyList()
)

// Datos para gráfico de pastel (últimos 30 días)
val pieChartData = repository.getPieChartData(30)
.stateIn(
scope = viewModelScope,
started = SharingStarted.WhileSubscribed(5000),
initialValue = emptyList()
)

// Datos para gráfico de barras (últimos 7 días)
val barChartData = repository.getBarChartData(7)
.stateIn(
scope = viewModelScope,
started = SharingStarted.WhileSubscribed(5000),
initialValue = emptyList()
)

// Estadísticas calculadas
private val _statistics = MutableStateFlow<SessionStatistics?>(null)
val statistics: StateFlow<SessionStatistics?> = _statistics.asStateFlow()

// Estado de carga
private val _isLoading = MutableStateFlow(false)
val isLoading: StateFlow<Boolean> = _isLoading.asStateFlow()

// Mensajes para el usuario (éxito, error)
private val _message = MutableStateFlow<String?>(null)
val message: StateFlow<String?> = _message.asStateFlow()

init {
// Calcular estadísticas al iniciar
calculateStatistics()
}

/**
    * Insertar una nueva sesión
    *
    * Ejemplo de uso desde la UI:
    * viewModel.insertSession(
    *     type = SessionType.MEDITATION,
    *     duration = 20,
    *     mood = 5,
    *     notes = "Excelente sesión matutina"
    * )
      */
      fun insertSession(
      type: SessionType,
      duration: Int,
      mood: Int,
      notes: String = ""
      ) {
      // Validaciones
      if (duration <= 0) {
      _message.value = "La duración debe ser mayor a 0"
      return
      }

      if (mood !in 1..5) {
      _message.value = "El estado de ánimo debe estar entre 1 y 5"
      return
      }

      // Operación asíncrona
      viewModelScope.launch {
      try {
      _isLoading.value = true

               val session = MeditationSession(
                   type = type,
                   durationMinutes = duration,
                   mood = mood,
                   notes = notes
               )
               
               val id = repository.insertSession(session)
               
               _message.value = "✓ Sesión guardada exitosamente"
               calculateStatistics() // Recalcular estadísticas
               
           } catch (e: Exception) {
               _message.value = "Error al guardar: ${e.message}"
           } finally {
               _isLoading.value = false
           }
      }
      }

/**
    * Eliminar una sesión
      */
      fun deleteSession(session: MeditationSession) {
      viewModelScope.launch {
      try {
      repository.deleteSession(session)
      _message.value = "Sesión eliminada"
      calculateStatistics()
      } catch (e: Exception) {
      _message.value = "Error al eliminar: ${e.message}"
      }
      }
      }

/**
    * Calcular estadísticas generales
    * Se ejecuta automáticamente cuando cambian las sesiones
      */
      private fun calculateStatistics() {
      viewModelScope.launch {
      weeklySessions.value.let { sessions ->
      if (sessions.isNotEmpty()) {
      _statistics.value = repository.getStatistics(sessions)
      }
      }
      }
      }

/**
    * Limpiar mensaje después de mostrarlo
      */
      fun clearMessage() {
      _message.value = null
      }

/**
    * Obtener sesiones filtradas por tipo
      */
      fun getSessionsByType(type: SessionType): Flow<List<MeditationSession>> {
      return repository.getSessionsByType(type)
      }
      }
````

Explicación de conceptos clave:

StateFlow vs Flow:

Flow: Flujo frío, solo emite cuando alguien escucha
StateFlow: Flujo caliente, siempre tiene un valor actual
Analogía: Flow es como un podcast (solo se reproduce si lo escuchas), StateFlow es como un reloj (siempre muestra la hora)


viewModelScope:

¿Qué es? Un scope que vive mientras vive el ViewModel
Ventaja: Cancela automáticamente operaciones cuando el ViewModel se destruye
Analogía: Como las luces de un teatro que se apagan al terminar la función


SharingStarted.WhileSubscribed(5000):

Mantiene el Flow activo mientras hay observadores
Espera 5 segundos antes de cancelar (por si el usuario regresa rápido)
Ahorra batería y recursos

## 🎨 Fase 5: Interfaz de Usuario con Jetpack Compose
### Paso 5.1: Tema y Colores de la Aplicación
Analogía pedagógica: El tema es como la identidad visual de una marca. Piensen en Starbucks (verde) o Coca-Cola (rojo). Nuestros colores deben transmitir calma y bienestar.
```kotlin
// ui/theme/Color.kt
package com.tuescuela.meditationtracker.ui.theme

import androidx.compose.ui.graphics.Color

/**
* Paleta de colores para la app de meditación
* Colores inspirados en la naturaleza y la tranquilidad
  */

// Colores primarios (tonos violeta/lavanda - asociados con espiritualidad)
val Purple80 = Color(0xFFD0BCFF)
val PurpleGrey80 = Color(0xFFCCC2DC)
val Pink80 = Color(0xFFEFB8C8)

val Purple40 = Color(0xFF6650a4)
val PurpleGrey40 = Color(0xFF625b71)
val Pink40 = Color(0xFF7D5260)

// Colores para tipos de sesiones (importante para gráficos)
val MeditationColor = Color(0xFF9C27B0) // Violeta profundo
val BreathingColor = Color(0xFF2196F3)  // Azul cielo
val YogaColor = Color(0xFF4CAF50)       // Verde naturaleza
val JournalingColor = Color(0xFFFF9800) // Naranja cálido
val GratitudeColor = Color(0xFFE91E63)  // Rosa suave

// Colores para estados de ánimo (usados en indicadores)
val MoodVeryBad = Color(0xFFD32F2F)   // Rojo
val MoodBad = Color(0xFFFF6F00)       // Naranja oscuro
val MoodNeutral = Color(0xFFFFC107)   // Amarillo
val MoodGood = Color(0xFF689F38)      // Verde claro
val MoodExcellent = Color(0xFF388E3C) // Verde brillante

// Función helper para obtener color por tipo de sesión
fun getColorForSessionType(type: com.tuescuela.meditationtracker.data.database.SessionType): Color {
return when(type) {
com.tuescuela.meditationtracker.data.database.SessionType.MEDITATION -> MeditationColor
com.tuescuela.meditationtracker.data.database.SessionType.BREATHING -> BreathingColor
com.tuescuela.meditationtracker.data.database.SessionType.YOGA -> YogaColor
com.tuescuela.meditationtracker.data.database.SessionType.JOURNALING -> JournalingColor
com.tuescuela.meditationtracker.data.database.SessionType.GRATITUDE -> GratitudeColor
}
}

// Función para obtener color por mood
fun getColorForMood(mood: Int): Color {
return when(mood) {
1 -> MoodVeryBad
2 -> MoodBad
3 -> MoodNeutral
4 -> MoodGood
5 -> MoodExcellent
else -> MoodNeutral
}
}
```

```kotlin
// ui/theme/Theme.kt
package com.tuescuela.meditationtracker.ui.theme

import android.app.Activity
import androidx.compose.foundation.isSystemInDarkTheme
import androidx.compose.material3.*
import androidx.compose.runtime.Composable
import androidx.compose.runtime.SideEffect
import androidx.compose.ui.graphics.toArgb
import androidx.compose.ui.platform.LocalView
import androidx.core.view.WindowCompat

/**
* Esquema de colores para modo oscuro
* El modo oscuro ahorra batería y reduce fatiga visual
  */
  private val DarkColorScheme = darkColorScheme(
  primary = Purple80,
  secondary = PurpleGrey80,
  tertiary = Pink80,
  background = Color(0xFF1C1B1F),
  surface = Color(0xFF1C1B1F),
  onPrimary = Color(0xFF381E72),
  onSecondary = Color(0xFF332D41),
  onTertiary = Color(0xFF492532)
  )

/**
* Esquema de colores para modo claro
  */
  private val LightColorScheme = lightColorScheme(
  primary = Purple40,
  secondary = PurpleGrey40,
  tertiary = Pink40,
  background = Color(0xFFFFFBFE),
  surface = Color(0xFFFFFBFE),
  onPrimary = Color.White,
  onSecondary = Color.White,
  onTertiary = Color.White
  )

/**
* Tema principal de la aplicación
*
* @param darkTheme: Si usa modo oscuro (se detecta automáticamente del sistema)
* @param content: El contenido de la app
  */
  @Composable
  fun MeditationTrackerTheme(
  darkTheme: Boolean = isSystemInDarkTheme(),
  content: @Composable () -> Unit
  ) {
  val colorScheme = if (darkTheme) DarkColorScheme else LightColorScheme

  // Configurar la barra de estado (la barra superior del teléfono)
  val view = LocalView.current
  if (!view.isInEditMode) {
  SideEffect {
  val window = (view.context as Activity).window
  window.statusBarColor = colorScheme.primary.toArgb()
  WindowCompat.getInsetsController(window, view).isAppearanceLightStatusBars = !darkTheme
  }
  }

  MaterialTheme(
  colorScheme = colorScheme,
  typography = Typography,
  content = content
  )
  }
  ```
  
  ```kotlin
  // ui/theme/Type.kt
  package com.tuescuela.meditationtracker.ui.theme

import androidx.compose.material3.Typography
import androidx.compose.ui.text.TextStyle
import androidx.compose.ui.text.font.FontFamily
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.sp

/**
* Tipografía de la aplicación
* Defines los estilos de texto que usarás en toda la app
*
* Material 3 usa un sistema de tipografía predefinido
  */
  val Typography = Typography(
  // Títulos grandes (pantalla principal)
  displayLarge = TextStyle(
  fontFamily = FontFamily.Default,
  fontWeight = FontWeight.Bold,
  fontSize = 57.sp,
  lineHeight = 64.sp,
  letterSpacing = (-0.25).sp
  ),
  // Títulos de secciones
  headlineMedium = TextStyle(
  fontFamily = FontFamily.Default,
  fontWeight = FontWeight.SemiBold,
  fontSize = 28.sp,
  lineHeight = 36.sp,
  letterSpacing = 0.sp
  ),
  // Títulos de cards
  titleLarge = TextStyle(
  fontFamily = FontFamily.Default,
  fontWeight = FontWeight.Medium,
  fontSize = 22.sp,
  lineHeight = 28.sp,
  letterSpacing = 0.sp
  ),
  // Texto normal
  bodyLarge = TextStyle(
  fontFamily = FontFamily.Default,
  fontWeight = FontWeight.Normal,
  fontSize = 16.sp,
  lineHeight = 24.sp,
  letterSpacing = 0.5.sp
  ),
  // Etiquetas y botones
  labelMedium = TextStyle(
  fontFamily = FontFamily.Default,
  fontWeight = FontWeight.Medium,
  fontSize = 12.sp,
  lineHeight = 16.sp,
  letterSpacing = 0.5.sp
  )
  )
```

### Paso 5.2: Componentes Reutilizables
Concepto pedagógico: Los componentes son como piezas de LEGO. Creas piezas pequeñas y las combinas para construir cosas grandes.
```kotlin
// ui/components/SessionCard.kt
package com.tuescuela.meditationtracker.ui.components

import androidx.compose.foundation.background
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.*
import androidx.compose.material3.*
import androidx.compose.runtime.Composable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.vector.ImageVector
import androidx.compose.ui.text.style.TextOverflow
import androidx.compose.ui.unit.dp
import com.tuescuela.meditationtracker.data.database.MeditationSession
import com.tuescuela.meditationtracker.data.database.SessionType
import com.tuescuela.meditationtracker.ui.theme.getColorForMood
import com.tuescuela.meditationtracker.ui.theme.getColorForSessionType
import java.text.SimpleDateFormat
import java.util.*

/**
* Card que muestra una sesión de meditación
* Componente reutilizable en diferentes pantallas
*
* @param session: Los datos de la sesión
* @param onDelete: Función que se ejecuta al eliminar (opcional)
*
* Ejemplo de uso:
* SessionCard(
*     session = mySession,
*     onDelete = { viewModel.deleteSession(it) }
* )
  */
  @OptIn(ExperimentalMaterial3Api::class)
  @Composable
  fun SessionCard(
  session: MeditationSession,
  onDelete: ((MeditationSession) -> Unit)? = null,
  modifier: Modifier = Modifier
  ) {
  /**
    * Card: Contenedor con elevación (sombra)
    * Es como una tarjeta física que se ve elevada sobre la mesa
      */
      Card(
      modifier = modifier
      .fillMaxWidth()
      .padding(horizontal = 16.dp, vertical = 8.dp),
      elevation = CardDefaults.cardElevation(defaultElevation = 4.dp),
      shape = RoundedCornerShape(16.dp)
      ) {
      /**
        * Row: Organiza elementos horizontalmente
        * Column: Organiza elementos verticalmente
        *
        * Analogía: Row es como una fila de estudiantes, Column es como una torre de bloques
          */
          Row(
          modifier = Modifier
          .fillMaxWidth()
          .padding(16.dp),
          verticalAlignment = Alignment.CenterVertically
          ) {
          // Icono del tipo de sesión
          Box(
          modifier = Modifier
          .size(48.dp)
          .background(
          color = getColorForSessionType(session.type).copy(alpha = 0.2f),
          shape = RoundedCornerShape(12.dp)
          ),
          contentAlignment = Alignment.Center
          ) {
          Icon(
          imageVector = getIconForSessionType(session.type),
          contentDescription = session.type.name,
          tint = getColorForSessionType(session.type),
          modifier = Modifier.size(28.dp)
          )
          }

          Spacer(modifier = Modifier.width(16.dp))

          // Información principal
          Column(
          modifier = Modifier.weight(1f)
          ) {
          // Tipo de sesión
          Text(
          text = getSessionTypeName(session.type),
          style = MaterialTheme.typography.titleMedium,
          color = MaterialTheme.colorScheme.onSurface
          )

               Spacer(modifier = Modifier.height(4.dp))
               
               // Duración y fecha
               Row(
                   verticalAlignment = Alignment.CenterVertically
               ) {
                   Icon(
                       imageVector = Icons.Default.Timer,
                       contentDescription = "Duración",
                       modifier = Modifier.size(16.dp),
                       tint = MaterialTheme.colorScheme.onSurfaceVariant
                   )
                   Spacer(modifier = Modifier.width(4.dp))
                   Text(
                       text = "${session.durationMinutes} min",
                       style = MaterialTheme.typography.bodyMedium,
                       color = MaterialTheme.colorScheme.onSurfaceVariant
                   )
                   
                   Spacer(modifier = Modifier.width(12.dp))
                   
                   Icon(
                       imageVector = Icons.Default.CalendarToday,
                       contentDescription = "Fecha",
                       modifier = Modifier.size(16.dp),
                       tint = MaterialTheme.colorScheme.onSurfaceVariant
                   )
                   Spacer(modifier = Modifier.width(4.dp))
                   Text(
                       text = formatDate(session.date),
                       style = MaterialTheme.typography.bodyMedium,
                       color = MaterialTheme.colorScheme.onSurfaceVariant
                   )
               }
               
               // Notas (si existen)
               if (session.notes.isNotBlank()) {
                   Spacer(modifier = Modifier.height(4.dp))
                   Text(
                       text = session.notes,
                       style = MaterialTheme.typography.bodySmall,
                       color = MaterialTheme.colorScheme.onSurfaceVariant,
                       maxLines = 2,
                       overflow = TextOverflow.Ellipsis
                   )
               }
          }

          // Indicador de estado de ánimo
          Column(
          horizontalAlignment = Alignment.CenterHorizontally
          ) {
          Box(
          modifier = Modifier
          .size(40.dp)
          .background(
          color = getColorForMood(session.mood),
          shape = RoundedCornerShape(20.dp)
          ),
          contentAlignment = Alignment.Center
          ) {
          Text(
          text = getMoodEmoji(session.mood),
          style = MaterialTheme.typography.titleMedium
          )
          }

               // Botón eliminar (si se proporciona la función)
               if (onDelete != null) {
                   IconButton(
                       onClick = { onDelete(session) },
                       modifier = Modifier.size(32.dp)
                   ) {
                       Icon(
                           imageVector = Icons.Default.Delete,
                           contentDescription = "Eliminar",
                           tint = MaterialTheme.colorScheme.error,
                           modifier = Modifier.size(20.dp)
                       )
                   }
               }
          }
          }
          }
          }

/**
* Funciones helper para convertir datos a texto legible
  */

private fun getSessionTypeName(type: SessionType): String {
return when(type) {
SessionType.MEDITATION -> "Meditación"
SessionType.BREATHING -> "Respiración"
SessionType.YOGA -> "Yoga"
SessionType.JOURNALING -> "Diario"
SessionType.GRATITUDE -> "Gratitud"
}
}

private fun getIconForSessionType(type: SessionType): ImageVector {
return when(type) {
SessionType.MEDITATION -> Icons.Default.SelfImprovement
SessionType.BREATHING -> Icons.Default.Air
SessionType.YOGA -> Icons.Default.FitnessCenter
SessionType.JOURNALING -> Icons.Default.MenuBook
SessionType.GRATITUDE -> Icons.Default.Favorite
}
}

private fun getMoodEmoji(mood: Int): String {
return when(mood) {
1 -> "😢"
2 -> "😕"
3 -> "😐"
4 -> "😊"
5 -> "😄"
else -> "😐"
}
}

private fun formatDate(timestamp: Long): String {
val sdf = SimpleDateFormat("dd/MMM", Locale.getDefault())
return sdf.format(Date(timestamp))
}
```

Explicación de conceptos de Compose:

@Composable:

Marca una función como componente de UI
Analogía: Como etiquetar cajas en una mudanza ("frágil", "cocina", etc.)


Modifier:

Modifica apariencia y comportamiento
Se aplica en cadena: .fillMaxWidth().padding(16.dp).background(Color.Red)
Analogía: Como filtros de Instagram, se aplican uno tras otro


remember y state:

remember: Guarda valor entre recomposiciones
mutableStateOf: Valor que al cambiar redibuja la UI
Analogía: Como un post-it que Compose revisa constantemente




### Paso 5.3: Estadísticas Card (Resumen Visual)

```kotlin
// ui/components/StatisticsCard.kt
package com.tuescuela.meditationtracker.ui.components

import androidx.compose.foundation.layout.*
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.*
import androidx.compose.runtime.Composable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import com.tuescuela.meditationtracker.data.repository.SessionStatistics

/**
* Card que muestra estadísticas generales
* Muestra métricas importantes de un vistazo
*
* Pedagogía: Este componente usa el principio de "información a primera vista"
* Como el tablero de un auto: velocidad, gasolina, temperatura - todo visible
  */
  @Composable
  fun StatisticsCard(
  statistics: SessionStatistics,
  modifier: Modifier = Modifier
  ) {
  Card(
  modifier = modifier
  .fillMaxWidth()
  .padding(16.dp),
  elevation = CardDefaults.cardElevation(defaultElevation = 4.dp),
  shape = RoundedCornerShape(16.dp),
  colors = CardDefaults.cardColors(
  containerColor = MaterialTheme.colorScheme.primaryContainer
  )
  ) {
  Column(
  modifier = Modifier
  .fillMaxWidth()
  .padding(20.dp)
  ) {
  Text(
  text = "📊 Esta Semana",
  style = MaterialTheme.typography.headlineSmall,
  fontWeight = FontWeight.Bold,
  color = MaterialTheme.colorScheme.onPrimaryContainer
  )

           Spacer(modifier = Modifier.height(16.dp))
           
           /**
            * Row con distribución uniforme
            * Cada estadística ocupa el mismo espacio
            */
           Row(
               modifier = Modifier.fillMaxWidth(),
               horizontalArrangement = Arrangement.SpaceEvenly
           ) {
               // Total de sesiones
               StatisticItem(
                   value = statistics.totalSessions.toString(),
                   label = "Sesiones",
                   modifier = Modifier.weight(1f)
               )
               
               Divider(
                   modifier = Modifier
                       .height(60.dp)
                       .width(1.dp),
                   color = MaterialTheme.colorScheme.onPrimaryContainer.copy(alpha = 0.3f)
               )
               
               // Total de minutos
               StatisticItem(
                   value = statistics.totalMinutes.toString(),
                   label = "Minutos",
                   modifier = Modifier.weight(1f)
               )
               
               Divider(
                   modifier = Modifier
                       .height(60.dp)
                       .width(1.dp),
                   color = MaterialTheme.colorScheme.onPrimaryContainer.copy(alpha = 0.3f)
               )
               
               // Promedio
               StatisticItem(
                   value = statistics.averageMinutes.toString(),
                   label = "Promedio",
                   modifier = Modifier.weight(1f)
               )
           }
           
           Spacer(modifier = Modifier.height(16.dp))
           
           // Estado de ánimo promedio
           Row(
               modifier = Modifier.fillMaxWidth(),
               horizontalArrangement = Arrangement.Center,
               verticalAlignment = Alignment.CenterVertically
           ) {
               Text(
                   text = "Estado de ánimo promedio: ",
                   style = MaterialTheme.typography.bodyLarge,
                   color = MaterialTheme.colorScheme.onPrimaryContainer
               )
               
               // Mostrar estrellas según el mood
               repeat(5) { index ->
                   Text(
                       text = if (index < statistics.averageMood.toInt()) "⭐" else "☆",
                       style = MaterialTheme.typography.titleMedium
                   )
               }
           }
       }
  }
  }

/**
* Componente individual de estadística
* Muestra un número grande con su etiqueta
  */
  @Composable
  private fun StatisticItem(
  value: String,
  label: String,
  modifier: Modifier = Modifier
  ) {
  Column(
  modifier = modifier,
  horizontalAlignment = Alignment.CenterHorizontally
  ) {
  Text(
  text = value,
  style = MaterialTheme.typography.displaySmall,
  fontWeight = FontWeight.Bold,
  color = MaterialTheme.colorScheme.primary
  )
  Text(
  text = label,
  style = MaterialTheme.typography.bodyMedium,
  color = MaterialTheme.colorScheme.onPrimaryContainer.copy(alpha = 0.7f)
  )
  }
  }
```

Paso 5.4: Gráfico de Pastel (Distribución por Tipo)
Concepto pedagógico: Los gráficos de pastel muestran proporciones. Como dividir una pizza: cada rebanada representa un porcentaje del total.
```kotlin// ui/components/PieChartComponent.kt
package com.tuescuela.meditationtracker.ui.components

import android.graphics.Paint
import androidx.compose.foundation.Canvas
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.*
import androidx.compose.runtime.Composable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.geometry.Offset
import androidx.compose.ui.geometry.Size
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.drawscope.Stroke
import androidx.compose.ui.graphics.nativeCanvas
import androidx.compose.ui.graphics.toArgb
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import com.tuescuela.meditationtracker.data.database.TypeDuration
import com.tuescuela.meditationtracker.ui.theme.getColorForSessionType
import kotlin.math.cos
import kotlin.math.sin

/**
* Gráfico de pastel personalizado
*
* ¿Por qué no usar una librería?
* - Control total sobre el diseño
* - Aprenden a dibujar en Canvas (muy útil)
* - Optimización para nuestras necesidades
*
* Matemáticas involucradas:
* - Círculo completo = 360° = 2π radianes
* - Cada segmento = (valor / total) * 360°
    */
    @Composable
    fun PieChartCard(
    data: List<TypeDuration>,
    modifier: Modifier = Modifier
    ) {
    if (data.isEmpty()) {
    // Mostrar mensaje cuando no hay datos
    EmptyChartMessage("No hay datos suficientes para mostrar el gráfico")
    return
    }

val total = data.sumOf { it.total }

if (total == 0) {
EmptyChartMessage("Aún no has registrado sesiones")
return
}

Card(
modifier = modifier
.fillMaxWidth()
.padding(16.dp),
elevation = CardDefaults.cardElevation(defaultElevation = 4.dp),
shape = RoundedCornerShape(16.dp)
) {
Column(
modifier = Modifier
.fillMaxWidth()
.padding(20.dp)
) {
Text(
text = "📈 Distribución de Actividades",
style = MaterialTheme.typography.headlineSmall,
fontWeight = FontWeight.Bold
)

         Text(
             text = "Últimos 30 días",
             style = MaterialTheme.typography.bodyMedium,
             color = MaterialTheme.colorScheme.onSurfaceVariant
         )
         
         Spacer(modifier = Modifier.height(24.dp))
         
         // El gráfico
         Box(
             modifier = Modifier
                 .fillMaxWidth()
                 .height(250.dp),
             contentAlignment = Alignment.Center
         ) {
             PieChart(
                 data = data,
                 total = total,
                 modifier = Modifier.size(220.dp)
             )
         }
         
         Spacer(modifier = Modifier.height(24.dp))
         
         // Leyenda
         Legend(data = data, total = total)
     }
}
}

/**
* El gráfico de pastel en sí
* Usa Canvas para dibujar
  */
  @Composable
  private fun PieChart(
  data: List<TypeDuration>,
  total: Int,
  modifier: Modifier = Modifier
  ) {
  Canvas(modifier = modifier) {
  val canvasSize = size.minDimension
  val radius = canvasSize / 2f
  val center = Offset(size.width / 2f, size.height / 2f)

       /**
        * startAngle: Ángulo donde empezamos a dibujar
        * Empezamos en -90° (arriba del círculo)
        * 
        * Analogía: Como el 12 en un reloj
        */
       var startAngle = -90f
       
       data.forEach { item ->
           // Calcular el ángulo de este segmento
           val sweepAngle = (item.total.toFloat() / total.toFloat()) * 360f
           val color = getColorForSessionType(item.type)
           
           /**
            * drawArc: Dibuja un arco (pedazo de círculo)
            * 
            * Parámetros:
            * - color: Color del segmento
            * - startAngle: Dónde empezar
            * - sweepAngle: Cuántos grados dibujar
            * - useCenter: true = pastel, false = dona
            */
           drawArc(
               color = color,
               startAngle = startAngle,
               sweepAngle = sweepAngle,
               useCenter = true,
               topLeft = Offset(center.x - radius, center.y - radius),
               size = Size(radius * 2, radius * 2)
           )
           
           // Borde blanco entre segmentos (mejor legibilidad)
           drawArc(
               color = Color.White,
               startAngle = startAngle,
               sweepAngle = sweepAngle,
               useCenter = true,
               topLeft = Offset(center.x - radius, center.y - radius),
               size = Size(radius * 2, radius * 2),
               style = Stroke(width = 2f)
           )
           
           /**
            * Dibujar el porcentaje en el centro del segmento
            * Matemáticas:
            * - Ángulo medio = startAngle + (sweepAngle / 2)
            * - Convertir a radianes: * (π / 180)
            * - X = cos(ángulo) * distancia
            * - Y = sin(ángulo) * distancia
            */
           if (sweepAngle > 20f) { // Solo si el segmento es visible
               val angle = Math.toRadians((startAngle + sweepAngle / 2).toDouble())
               val textRadius = radius * 0.7f // 70% del radio
               val textX = center.x + (textRadius * cos(angle)).toFloat()
               val textY = center.y + (textRadius * sin(angle)).toFloat()
               
               val percentage = ((item.total.toFloat() / total.toFloat()) * 100).toInt()
               
               drawContext.canvas.nativeCanvas.apply {
                   val paint = Paint().apply {
                       this.color = Color.White.toArgb()
                       textSize = 32f
                       textAlign = Paint.Align.CENTER
                       isFakeBoldText = true
                   }
                   
                   drawText(
                       "$percentage%",
                       textX,
                       textY + 12f, // Ajuste vertical
                       paint
                   )
               }
           }
           
           startAngle += sweepAngle
       }
  }
  }

/**
* Leyenda del gráfico
* Muestra qué color corresponde a qué actividad
  */
  @Composable
  private fun Legend(
  data: List<TypeDuration>,
  total: Int
  ) {
  Column(
  modifier = Modifier.fillMaxWidth()
  ) {
  data.forEach { item ->
  val percentage = ((item.total.toFloat() / total.toFloat()) * 100).toInt()

           Row(
               modifier = Modifier
                   .fillMaxWidth()
                   .padding(vertical = 4.dp),
               verticalAlignment = Alignment.CenterVertically
           ) {
               // Cuadro de color
               Box(
                   modifier = Modifier
                       .size(16.dp)
                       .padding(2.dp)
               ) {
                   Canvas(modifier = Modifier.fillMaxSize()) {
                       drawRect(color = getColorForSessionType(item.type))
                   }
               }
               
               Spacer(modifier = Modifier.width(12.dp))
               
               // Nombre de la actividad
               Text(
                   text = getSessionTypeName(item.type),
                   style = MaterialTheme.typography.bodyMedium,
                   modifier = Modifier.weight(1f)
               )
               
               // Minutos y porcentaje
               Text(
                   text = "${item.total} min ($percentage%)",
                   style = MaterialTheme.typography.bodyMedium,
                   fontWeight = FontWeight.Bold,
                   color = getColorForSessionType(item.type)
               )
           }
       }
  }
  }

@Composable
private fun EmptyChartMessage(message: String) {
Card(
modifier = Modifier
.fillMaxWidth()
.padding(16.dp),
elevation = CardDefaults.cardElevation(defaultElevation = 4.dp)
) {
Box(
modifier = Modifier
.fillMaxWidth()
.padding(40.dp),
contentAlignment = Alignment.Center
) {
Text(
text = message,
style = MaterialTheme.typography.bodyLarge,
color = MaterialTheme.colorScheme.onSurfaceVariant
)
}
}
}

private fun getSessionTypeName(type: com.tuescuela.meditationtracker.data.database.SessionType): String {
return when(type) {
com.tuescuela.meditationtracker.data.database.SessionType.MEDITATION -> "Meditación"
com.tuescuela.meditationtracker.data.database.SessionType.BREATHING -> "Respiración"
com.tuescuela.meditationtracker.data.database.SessionType.YOGA -> "Yoga"
com.tuescuela.meditationtracker.data.database.SessionType.JOURNALING -> "Diario"
com.tuescuela.meditationtracker.data.database.SessionType.GRATITUDE -> "Gratitud"
}
}
```
Paso 5.5: Gráfico de Barras (Progreso Diario)
Concepto pedagógico: Los gráficos de barras son perfectos para comparar valores a lo largo del tiempo. Como ver tu estatura cada año en marcas en la pared.

```kotlin
// ui/components/BarChartComponent.kt
package com.tuescuela.meditationtracker.ui.components

import androidx.compose.foundation.Canvas
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.*
import androidx.compose.runtime.Composable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.geometry.CornerRadius
import androidx.compose.ui.geometry.Offset
import androidx.compose.ui.geometry.Size
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.drawscope.DrawScope
import androidx.compose.ui.graphics.nativeCanvas
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import com.tuescuela.meditationtracker.data.database.DailyMinutes
import java.text.SimpleDateFormat
import java.util.*
import android.graphics.Paint

/**
* Gráfico de barras para mostrar progreso diario
*
* Pedagogía: Este gráfico responde la pregunta:
* "¿Cuánto he meditado cada día de la semana?"
*
* Conceptos matemáticos:
* - Escala: Convertir minutos a altura de barra
* - Proporción: La barra más alta = valor máximo
* - Espaciado: Distribuir barras uniformemente
    */
    @Composable
    fun BarChartCard(
    data: List<DailyMinutes>,
    modifier: Modifier = Modifier
    ) {
    if (data.isEmpty()) {
    EmptyChartMessage("No hay datos para mostrar en el gráfico de barras")
    return
    }

// Completar días faltantes con 0 minutos
val completeData = fillMissingDays(data, 7)

Card(
modifier = modifier
.fillMaxWidth()
.padding(16.dp),
elevation = CardDefaults.cardElevation(defaultElevation = 4.dp),
shape = RoundedCornerShape(16.dp)
) {
Column(
modifier = Modifier
.fillMaxWidth()
.padding(20.dp)
) {
Text(
text = "📊 Progreso Semanal",
style = MaterialTheme.typography.headlineSmall,
fontWeight = FontWeight.Bold
)

         Text(
             text = "Minutos diarios de práctica",
             style = MaterialTheme.typography.bodyMedium,
             color = MaterialTheme.colorScheme.onSurfaceVariant
         )
         
         Spacer(modifier = Modifier.height(24.dp))
         
         // El gráfico de barras
         BarChart(
             data = completeData,
             modifier = Modifier
                 .fillMaxWidth()
                 .height(300.dp)
         )
     }
}
}

/**
* Componente del gráfico de barras
* Dibuja las barras y etiquetas usando Canvas
  */
  @Composable
  private fun BarChart(
  data: List<DailyMinutes>,
  modifier: Modifier = Modifier
  ) {
  val primaryColor = MaterialTheme.colorScheme.primary
  val surfaceColor = MaterialTheme.colorScheme.surface

  Canvas(modifier = modifier.padding(16.dp)) {
  /**
  * Configuración del gráfico
  */
  val canvasWidth = size.width
  val canvasHeight = size.height

       // Espacio para etiquetas
       val labelSpace = 60f
       val chartHeight = canvasHeight - labelSpace
       
       // Encontrar el valor máximo para escalar
       val maxValue = data.maxOfOrNull { it.totalMinutes }?.toFloat() ?: 1f
       val safeMaxValue = if (maxValue > 0) maxValue else 1f
       
       // Calcular dimensiones de las barras
       val barCount = data.size
       val totalBarSpacing = canvasWidth * 0.2f // 20% del ancho para espacios
       val spaceBetweenBars = totalBarSpacing / (barCount + 1)
       val barWidth = (canvasWidth - totalBarSpacing) / barCount
       
       /**
        * Dibujar líneas de cuadrícula (guías horizontales)
        * Ayudan a leer valores aproximados
        */
       val gridLines = 5
       for (i in 0..gridLines) {
           val y = (chartHeight / gridLines) * i
           
           drawLine(
               color = Color.Gray.copy(alpha = 0.2f),
               start = Offset(0f, y),
               end = Offset(canvasWidth, y),
               strokeWidth = 1f
           )
           
           // Etiqueta de valor
           val value = (safeMaxValue * (gridLines - i) / gridLines).toInt()
           drawContext.canvas.nativeCanvas.apply {
               val paint = Paint().apply {
                   color = Color.Gray.toArgb()
                   textSize = 28f
                   textAlign = Paint.Align.LEFT
               }
               drawText(
                   "$value",
                   10f,
                   y + 10f,
                   paint
               )
           }
       }
       
       /**
        * Dibujar las barras
        */
       data.forEachIndexed { index, dailyMinutes ->
           val x = spaceBetweenBars + (index * (barWidth + spaceBetweenBars))
           
           // Calcular altura de la barra
           // Proporción: (valor / máximo) * altura disponible
           val barHeight = if (safeMaxValue > 0) {
               (dailyMinutes.totalMinutes.toFloat() / safeMaxValue) * chartHeight * 0.9f
           } else {
               0f
           }
           
           val barY = chartHeight - barHeight
           
           /**
            * Dibujar la barra con esquinas redondeadas
            * Color más intenso si hay actividad
            */
           val barColor = if (dailyMinutes.totalMinutes > 0) {
               primaryColor
           } else {
               Color.Gray.copy(alpha = 0.3f)
           }
           
           drawRoundRect(
               color = barColor,
               topLeft = Offset(x, barY),
               size = Size(barWidth, barHeight),
               cornerRadius = CornerRadius(8f, 8f)
           )
           
           /**
            * Dibujar el valor encima de la barra (si hay espacio)
            */
           if (dailyMinutes.totalMinutes > 0) {
               drawContext.canvas.nativeCanvas.apply {
                   val paint = Paint().apply {
                       color = primaryColor.toArgb()
                       textSize = 32f
                       textAlign = Paint.Align.CENTER
                       isFakeBoldText = true
                   }
                   
                   drawText(
                       "${dailyMinutes.totalMinutes}",
                       x + (barWidth / 2),
                       barY - 10f,
                       paint
                   )
               }
           }
           
           /**
            * Etiqueta del día (eje X)
            * Muestra día de la semana abreviado
            */
           val dayLabel = getDayLabel(dailyMinutes.date)
           drawContext.canvas.nativeCanvas.apply {
               val paint = Paint().apply {
                   color = Color.DarkGray.toArgb()
                   textSize = 32f
                   textAlign = Paint.Align.CENTER
               }
               
               drawText(
                   dayLabel,
                   x + (barWidth / 2),
                   canvasHeight - 10f,
                   paint
               )
           }
       }
  }
  }

/**
* Llenar días faltantes con 0 minutos
* Asegura que siempre mostremos 7 días completos
*
* Pedagogía: Como un calendario, queremos ver TODOS los días,
* incluso aquellos donde no hubo actividad
  */
  private fun fillMissingDays(data: List<DailyMinutes>, days: Int): List<DailyMinutes> {
  val calendar = Calendar.getInstance()
  val today = calendar.timeInMillis

  // Crear un mapa de los datos existentes
  val dataMap = data.associateBy {
  normalizeDate(it.date)
  }

  // Generar lista completa de días
  val result = mutableListOf<DailyMinutes>()

  for (i in (days - 1) downTo 0) {
  calendar.timeInMillis = today
  calendar.add(Calendar.DAY_OF_YEAR, -i)
  val normalizedDate = normalizeDate(calendar.timeInMillis)

       // Si existe dato para ese día, usarlo; si no, crear uno con 0
       result.add(
           dataMap[normalizedDate] ?: DailyMinutes(
               date = normalizedDate,
               totalMinutes = 0
           )
       )
  }

  return result
  }

/**
* Normalizar fecha al inicio del día (00:00:00)
* Necesario para comparar días sin importar la hora
  */
  private fun normalizeDate(timestamp: Long): Long {
  val calendar = Calendar.getInstance()
  calendar.timeInMillis = timestamp
  calendar.set(Calendar.HOUR_OF_DAY, 0)
  calendar.set(Calendar.MINUTE, 0)
  calendar.set(Calendar.SECOND, 0)
  calendar.set(Calendar.MILLISECOND, 0)
  return calendar.timeInMillis
  }

/**
* Obtener etiqueta del día (Lun, Mar, Mié, etc.)
  */
  private fun getDayLabel(timestamp: Long): String {
  val sdf = SimpleDateFormat("EEE", Locale.getDefault())
  return sdf.format(Date(timestamp)).take(3) // Primeras 3 letras
  }

@Composable
private fun EmptyChartMessage(message: String) {
Card(
modifier = Modifier
.fillMaxWidth()
.padding(16.dp),
elevation = CardDefaults.cardElevation(defaultElevation = 4.dp)
) {
Box(
modifier = Modifier
.fillMaxWidth()
.padding(40.dp),
contentAlignment = Alignment.Center
) {
Text(
text = message,
style = MaterialTheme.typography.bodyLarge,
color = MaterialTheme.colorScheme.onSurfaceVariant
)
}
}
}
```
Paso 5.6: Pantalla Principal (Dashboard)
Concepto pedagógico: La pantalla principal es como el panel de control de un avión: muestra toda la información importante en un solo lugar.
```kotlin
// ui/screens/HomeScreen.kt
package com.tuescuela.meditationtracker.ui.screens

import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.Add
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.tuescuela.meditationtracker.data.database.MeditationSession
import com.tuescuela.meditationtracker.ui.components.*
import com.tuescuela.meditationtracker.ui.viewmodel.MeditationViewModel

/**
* Pantalla principal de la aplicación
*
* Estructura:
* 1. Top Bar (barra superior)
* 2. Estadísticas generales
* 3. Gráficos (pastel y barras)
* 4. Lista de sesiones recientes
* 5. FAB (botón flotante) para agregar sesión
*
* Pedagogía: Arquitectura de información
* - Lo más importante arriba (estadísticas)
* - Visualizaciones en medio (gráficos)
* - Detalles abajo (lista de sesiones)
    */
    @OptIn(ExperimentalMaterial3Api::class)
    @Composable
    fun HomeScreen(
    viewModel: MeditationViewModel,
    onAddSessionClick: () -> Unit
    ) {
    /**
    * Observar estados del ViewModel
    * collectAsState() convierte Flow en State de Compose
    *
    * Analogía: Como suscribirte a un canal de YouTube
    * Te notifica automáticamente de nuevos videos
      */
      val sessions by viewModel.weeklySessions.collectAsState()
      val statistics by viewModel.statistics.collectAsState()
      val pieChartData by viewModel.pieChartData.collectAsState()
      val barChartData by viewModel.barChartData.collectAsState()
      val message by viewModel.message.collectAsState()

/**
    * Scaffold: Estructura básica de Material Design
    * Proporciona slots para: TopBar, FAB, BottomBar, etc.
    *
    * Analogía: Como el esqueleto de un edificio
      */
      Scaffold(
      topBar = {
      TopAppBar(
      title = {
      Column {
      Text(
      text = "🧘 Meditación",
      style = MaterialTheme.typography.headlineMedium
      )
      Text(
      text = "Tu viaje de autocuidado",
      style = MaterialTheme.typography.bodyMedium,
      color = MaterialTheme.colorScheme.onSurfaceVariant
      )
      }
      },
      colors = TopAppBarDefaults.topAppBarColors(
      containerColor = MaterialTheme.colorScheme.primaryContainer,
      titleContentColor = MaterialTheme.colorScheme.onPrimaryContainer
      )
      )
      },
      floatingActionButton = {
      /**
      * FAB: Floating Action Button
      * La acción principal de la pantalla
      *
      * Principio de diseño: "Una acción, un botón"
      */
      FloatingActionButton(
      onClick = onAddSessionClick,
      containerColor = MaterialTheme.colorScheme.primary
      ) {
      Icon(
      imageVector = Icons.Default.Add,
      contentDescription = "Agregar sesión"
      )
      }
      }
      ) { paddingValues ->
      /**
        * LazyColumn: Lista eficiente (como RecyclerView)
        * Solo renderiza elementos visibles
        *
        * Pedagogía: Optimización
        * Si tienes 1000 sesiones, no crea 1000 vistas
        * Solo crea las que ves en pantalla (~10)
          */
          LazyColumn(
          modifier = Modifier
          .fillMaxSize()
          .padding(paddingValues),
          contentPadding = PaddingValues(bottom = 80.dp) // Espacio para FAB
          ) {
          /**
            * Sección de estadísticas
              */
              item {
              statistics?.let { stats ->
              StatisticsCard(statistics = stats)
              } ?: run {
              // Placeholder mientras cargan las estadísticas
              Box(
              modifier = Modifier
              .fillMaxWidth()
              .height(150.dp),
              contentAlignment = Alignment.Center
              ) {
              CircularProgressIndicator()
              }
              }
              }

          /**
            * Gráfico de pastel
              */
              item {
              Spacer(modifier = Modifier.height(8.dp))
              PieChartCard(data = pieChartData)
              }

          /**
            * Gráfico de barras
              */
              item {
              Spacer(modifier = Modifier.height(8.dp))
              BarChartCard(data = barChartData)
              }

          /**
            * Encabezado de sesiones recientes
              */
              item {
              Spacer(modifier = Modifier.height(16.dp))
              Text(
              text = "📝 Sesiones Recientes",
              style = MaterialTheme.typography.headlineSmall,
              modifier = Modifier.padding(horizontal = 16.dp)
              )
              Spacer(modifier = Modifier.height(8.dp))
              }

          /**
            * Lista de sesiones
            * items() es una función especial de LazyColumn
            * Itera sobre una lista y crea items dinámicamente
              */
              if (sessions.isEmpty()) {
              item {
              EmptySessionsMessage()
              }
              } else {
              items(
              items = sessions,
              key = { it.id } // Importante para performance
              ) { session ->
              SessionCard(
              session = session,
              onDelete = { viewModel.deleteSession(it) }
              )
              }
              }
              }
              }

/**
    * Mostrar mensajes (Snackbar)
    * LaunchedEffect se ejecuta cuando 'message' cambia
    *
    * Pedagogía: Side effects
    * Acciones que ocurren FUERA de la composición
    * (mostrar diálogos, navegar, etc.)
      */
      message?.let { msg ->
      LaunchedEffect(msg) {
      // En una app real, mostrarías un Snackbar aquí
      viewModel.clearMessage()
      }
      }
      }

/**
* Mensaje cuando no hay sesiones
  */
  @Composable
  private fun EmptySessionsMessage() {
  Card(
  modifier = Modifier
  .fillMaxWidth()
  .padding(16.dp),
  colors = CardDefaults.cardColors(
  containerColor = MaterialTheme.colorScheme.surfaceVariant
  )
  ) {
  Column(
  modifier = Modifier
  .fillMaxWidth()
  .padding(40.dp),
  horizontalAlignment = Alignment.CenterHorizontally
  ) {
  Text(
  text = "🌱",
  style = MaterialTheme.typography.displayLarge
  )
  Spacer(modifier = Modifier.height(16.dp))
  Text(
  text = "Comienza tu viaje",
  style = MaterialTheme.typography.titleLarge
  )
  Spacer(modifier = Modifier.height(8.dp))
  Text(
  text = "Agrega tu primera sesión de meditación usando el botón +",
  style = MaterialTheme.typography.bodyMedium,
  color = MaterialTheme.colorScheme.onSurfaceVariant
  )
  }
  }
  }
```

Paso 5.7: Pantalla para Agregar Sesión
Concepto pedagógico: Los formularios deben ser intuitivos y con validación clara. Como llenar un formulario médico: cada campo tiene un propósito claro.
```kotlin
// ui/screens/AddSessionScreen.kt
package com.tuescuela.meditationtracker.ui.screens

import androidx.compose.foundation.layout.*
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.verticalScroll
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.ArrowBack
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import com.tuescuela.meditationtracker.data.database.SessionType
import com.tuescuela.meditationtracker.ui.theme.getColorForSessionType
import com.tuescuela.meditationtracker.ui.viewmodel.MeditationViewModel

/**
* Pantalla para agregar una nueva sesión
*
* Principios de UX aplicados:
* 1. Valores por defecto sensatos
* 2. Validación en tiempo real
* 3. Feedback visual claro
* 4. Confirmación de éxito
     */
     @OptIn(ExperimentalMaterial3Api::class)
     @Composable
     fun AddSessionScreen(
     viewModel: MeditationViewModel,
     onNavigateBack: () -> Unit
     ) {
     /**
    * Estados locales del formulario
    * remember: Mantiene el estado entre recomposiciones
    * mutableStateOf: Crea un estado observable
      */
      var selectedType by remember { mutableStateOf(SessionType.MEDITATION) }
      var duration by remember { mutableStateOf("10") }
      var selectedMood by remember { mutableStateOf(3) } // Neutral por defecto
      var notes by remember { mutableStateOf("") }
      var showError by remember { mutableStateOf(false) }
      var errorMessage by remember { mutableStateOf("") }

val isLoading by viewModel.isLoading.collectAsState()
val message by viewModel.message.collectAsState()

/**
    * Observar mensajes de éxito
    * Cuando se guarda exitosamente, regresar
      */
      LaunchedEffect(message) {
      if (message?.contains("exitosamente") == true) {
      onNavigateBack()
      }
      }

Scaffold(
topBar = {
TopAppBar(
title = { Text("Nueva Sesión") },
navigationIcon = {
IconButton(onClick = onNavigateBack) {
Icon(
imageVector = Icons.Default.ArrowBack,
contentDescription = "Volver"
)
}
},
colors = TopAppBarDefaults.topAppBarColors(
containerColor = MaterialTheme.colorScheme.primaryContainer
)
)
}
) { paddingValues ->
Column(
modifier = Modifier
.fillMaxSize()
.padding(paddingValues)
.verticalScroll(rememberScrollState())
.padding(16.dp)
) {
/**
* Sección 1: Tipo de sesión
* Chips horizontales para selección visual
*/
Text(
text = "Tipo de Práctica",
style = MaterialTheme.typography.titleLarge,
fontWeight = FontWeight.Bold
)

         Spacer(modifier = Modifier.height(12.dp))
         
         /**
          * FlowRow simula un wrap de elementos
          * (No está disponible nativamente, usaremos Column con Rows)
          */
         Column {
             Row(
                 modifier = Modifier.fillMaxWidth(),
                 horizontalArrangement = Arrangement.spacedBy(8.dp)
             ) {
                 SessionTypeChip(
                     type = SessionType.MEDITATION,
                     isSelected = selectedType == SessionType.MEDITATION,
                     onClick = { selectedType = SessionType.MEDITATION }
                 )
                 SessionTypeChip(
                     type = SessionType.BREATHING,
                     isSelected = selectedType == SessionType.BREATHING,
                     onClick = { selectedType = SessionType.BREATHING }
                 )
                 SessionTypeChip(
                     type = SessionType.YOGA,
                     isSelected = selectedType == SessionType.YOGA,
                     onClick = { selectedType = SessionType.YOGA }
                 )
             }
             Spacer(modifier = Modifier.height(8.dp))
             Row(
                 modifier = Modifier.fillMaxWidth(),
                 horizontalArrangement = Arrangement.spacedBy(8.dp)
             ) {
                 SessionTypeChip(
                     type = SessionType.JOURNALING,
                     isSelected = selectedType == SessionType.JOURNALING,
                     onClick = { selectedType = SessionType.JOURNALING }
                 )
                 SessionTypeChip(
                     type = SessionType.GRATITUDE,
                     isSelected = selectedType == SessionType.GRATITUDE,
                     onClick = { selectedType = SessionType.GRATITUDE }
                 )
             }
         }
         
         Spacer(modifier = Modifier.height(24.dp))
         
         /**
          * Sección 2: Duración
          * TextField con validación numérica
          */
         Text(
             text = "Duración (minutos)",
             style = MaterialTheme.typography.titleLarge,
             fontWeight = FontWeight.Bold
         )
         
         Spacer(modifier = Modifier.height(12.dp))
         
         OutlinedTextField(
             value = duration,
             onValueChange = { newValue ->
                 // Validar que solo sean números
                 if (newValue.isEmpty() || newValue.all { it.isDigit() }) {
                     duration = newValue
                     showError = false
                 }
             },
             label = { Text("Minutos") },
             placeholder = { Text("Ej: 15") },
             modifier = Modifier.fillMaxWidth(),
             singleLine = true,
             isError = showError,
             supportingText = if (showError) {
                 { Text(errorMessage) }
             } else null
         )
         
         /**
          * Botones rápidos de duración
          * UX: Reducir fricción con opciones comunes
          */
         Spacer(modifier = Modifier.height(8.dp))
         Row(
             modifier = Modifier.fillMaxWidth(),
             horizontalArrangement = Arrangement.spacedBy(8.dp)
         ) {
             QuickDurationButton(5) { duration = "5" }
             QuickDurationButton(10) { duration = "10" }
             QuickDurationButton(15) { duration = "15" }
             QuickDurationButton(20) { duration = "20" }
             QuickDurationButton(30) { duration = "30" }
         }
         
         Spacer(modifier = Modifier.height(24.dp))
         
         /**
          * Sección 3: Estado de ánimo
          * Selector visual con emojis
          */
         Text(
             text = "¿Cómo te sientes?",
             style = MaterialTheme.typography.titleLarge,
             fontWeight = FontWeight.Bold
         )
         
         Spacer(modifier = Modifier.height(12.dp))
         
         MoodSelector(
             selectedMood = selectedMood,
             onMoodSelected = { selectedMood = it }
         )
         
         Spacer(modifier = Modifier.height(24.dp))
         
         /**
          * Sección 4: Notas opcionales
          */
         Text(
             text = "Notas (opcional)",
             style = MaterialTheme.typography.titleLarge,
             fontWeight = FontWeight.Bold
         )
         
         Spacer(modifier = Modifier.height(12.dp))
         
         OutlinedTextField(
             value = notes,
             onValueChange = { notes = it },
             label = { Text("Reflexiones") },
             placeholder = { Text("¿Cómo fue tu práctica?") },
             modifier = Modifier
                 .fillMaxWidth()
                 .height(120.dp),
             maxLines = 4
         )
         
         Spacer(modifier = Modifier.height(32.dp))
         
         /**
          * Botón de guardar
          */
         Button(
             onClick = {
                 // Validar antes de guardar
                 val durationInt = duration.toIntOrNull()
                 
                 when {
                     duration.isEmpty() -> {
                         showError = true
                         errorMessage = "Ingresa la duración"
                     }
                     durationInt == null || durationInt <= 0 -> {
                         showError = true
                         errorMessage = "La duración debe ser mayor a 0"
                     }
                     durationInt > 180 -> {
                         showError = true
                         errorMessage = "La duración máxima es 180 minutos"
                     }
                     else -> {
                         viewModel.insertSession(
                             type = selectedType,
                             duration = durationInt,
                             mood = selectedMood,
                             notes = notes.trim()
                         )
                     }
                 }
             },
             modifier = Modifier
                 .fillMaxWidth()
                 .height(56.dp),
             enabled = !isLoading
         ) {
             if (isLoading) {
                 CircularProgressIndicator(
                     modifier = Modifier.size(24.dp),
                     color = MaterialTheme.colorScheme.onPrimary
                 )
             } else {
                 Text(
                     text = "Guardar Sesión",
                     style = MaterialTheme.typography.titleMedium
                 )
             }
         }
         
         Spacer(modifier = Modifier.height(16.dp))
     }
}
}

/**
* Chip para seleccionar tipo de sesión
  */
  @OptIn(ExperimentalMaterial3Api::class)
  @Composable
  private fun SessionTypeChip(
  type: SessionType,
  isSelected: Boolean,
  onClick: () -> Unit
  ) {
  FilterChip(
  selected = isSelected,
  onClick = onClick,
  label = {
  Text(
  text = when(type) {
  SessionType.MEDITATION -> "🧘 Meditación"
  SessionType.BREATHING -> "🌬️ Respiración"
  SessionType.YOGA -> "🤸 Yoga"
  SessionType.JOURNALING -> "📓 Diario"
  SessionType.GRATITUDE -> "💖 Gratitud"
  }
  )
  },
  colors = FilterChipDefaults.filterChipColors(
  selectedContainerColor = getColorForSessionType(type).copy(alpha = 0.3f),
  selectedLabelColor = getColorForSessionType(type)
  )
  )
  }

/**
* Botón rápido de duración
  */
  @Composable
  private fun RowScope.QuickDurationButton(
  minutes: Int,
  onClick: () -> Unit
  ) {
  OutlinedButton(
  onClick = onClick,
  modifier = Modifier.weight(1f)
  ) {
  Text("$minutes")
  }
  }


/**
* Selector de estado de ánimo
* Interfaz visual intuitiva con emojis
  */
  @Composable
  private fun MoodSelector(
  selectedMood: Int,
  onMoodSelected: (Int) -> Unit
  ) {
  /**
    * Datos de cada mood
    * Pedagogía: Estructura de datos clara
    * Cada mood tiene: valor, emoji, etiqueta y color
      */
      val moods = listOf(
      MoodData(1, "😢", "Muy mal", com.tuescuela.meditationtracker.ui.theme.MoodVeryBad),
      MoodData(2, "😕", "Mal", com.tuescuela.meditationtracker.ui.theme.MoodBad),
      MoodData(3, "😐", "Normal", com.tuescuela.meditationtracker.ui.theme.MoodNeutral),
      MoodData(4, "😊", "Bien", com.tuescuela.meditationtracker.ui.theme.MoodGood),
      MoodData(5, "😄", "Excelente", com.tuescuela.meditationtracker.ui.theme.MoodExcellent)
      )

  Row(
  modifier = Modifier.fillMaxWidth(),
  horizontalArrangement = Arrangement.SpaceEvenly
  ) {
  moods.forEach { mood ->
  MoodButton(
  moodData = mood,
  isSelected = selectedMood == mood.value,
  onClick = { onMoodSelected(mood.value) }
  )
  }
  }
  }

/**
* Data class para mood
  */
  private data class MoodData(
  val value: Int,
  val emoji: String,
  val label: String,
  val color: androidx.compose.ui.graphics.Color
  )

/**
* Botón individual de mood
* Se agranda cuando está seleccionado (feedback visual)
  */
  @Composable
  private fun MoodButton(
  moodData: MoodData,
  isSelected: Boolean,
  onClick: () -> Unit
  ) {
  Column(
  horizontalAlignment = Alignment.CenterHorizontally
  ) {
  /**
  * FilledTonalButton si está seleccionado, OutlinedButton si no
  * Principio de diseño: Estado visual claro
  */
  if (isSelected) {
  FilledTonalButton(
  onClick = onClick,
  modifier = Modifier.size(64.dp),
  colors = ButtonDefaults.filledTonalButtonColors(
  containerColor = moodData.color.copy(alpha = 0.3f)
  )
  ) {
  Text(
  text = moodData.emoji,
  style = MaterialTheme.typography.headlineMedium
  )
  }
  } else {
  OutlinedButton(
  onClick = onClick,
  modifier = Modifier.size(56.dp)
  ) {
  Text(
  text = moodData.emoji,
  style = MaterialTheme.typography.titleLarge
  )
  }
  }

       Spacer(modifier = Modifier.height(4.dp))
       
       Text(
           text = moodData.label,
           style = MaterialTheme.typography.bodySmall,
           color = if (isSelected) 
               moodData.color 
           else 
               MaterialTheme.colorScheme.onSurfaceVariant
       )
  }
  }
```
🚀 Fase 6: Navegación y MainActivity
Paso 6.1: Sistema de Navegación
Concepto pedagógico: La navegación es como el sistema de carreteras de una ciudad. Conecta diferentes lugares (pantallas) de forma lógica.
```kotlin
// navigation/Navigation.kt
package com.tuescuela.meditationtracker.navigation

import androidx.compose.runtime.Composable
import androidx.navigation.NavHostController
import androidx.navigation.compose.NavHost
import androidx.navigation.compose.composable
import androidx.navigation.compose.rememberNavController
import com.tuescuela.meditationtracker.ui.screens.AddSessionScreen
import com.tuescuela.meditationtracker.ui.screens.HomeScreen
import com.tuescuela.meditationtracker.ui.viewmodel.MeditationViewModel

/**
* Rutas de navegación
* Sealed class: Tipo seguro para rutas
*
* Pedagogía: Como direcciones postales
* Cada pantalla tiene una dirección única
  */
  sealed class Screen(val route: String) {
  object Home : Screen("home")
  object AddSession : Screen("add_session")

  // Para futuras pantallas:
  // object Statistics : Screen("statistics")
  // object Settings : Screen("settings")
  }

/**
* Configuración del grafo de navegación
*
* NavHost: Contenedor que muestra la pantalla actual
*
* Analogía: Como un marco de fotos que cambia la foto mostrada
  */
  @Composable
  fun NavigationGraph(
  navController: NavHostController = rememberNavController(),
  viewModel: MeditationViewModel
  ) {
  NavHost(
  navController = navController,
  startDestination = Screen.Home.route // Pantalla inicial
  ) {
  /**
  * Pantalla principal (Home)
  */
  composable(route = Screen.Home.route) {
  HomeScreen(
  viewModel = viewModel,
  onAddSessionClick = {
  // Navegar a pantalla de agregar sesión
  navController.navigate(Screen.AddSession.route)
  }
  )
  }

       /**
        * Pantalla de agregar sesión
        */
       composable(route = Screen.AddSession.route) {
           AddSessionScreen(
               viewModel = viewModel,
               onNavigateBack = {
                   // Regresar a pantalla anterior
                   navController.popBackStack()
               }
           )
       }
  }
  }
```
Paso 6.2: MainActivity (Punto de Entrada)
Concepto pedagógico: MainActivity es el punto de entrada de tu app. Como la puerta principal de una casa.
```kotlin
// MainActivity.kt
package com.tuescuela.meditationtracker

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Surface
import androidx.compose.ui.Modifier
import androidx.lifecycle.viewmodel.compose.viewModel
import com.tuescuela.meditationtracker.data.database.MeditationDatabase
import com.tuescuela.meditationtracker.data.repository.MeditationRepository
import com.tuescuela.meditationtracker.navigation.NavigationGraph
import com.tuescuela.meditationtracker.ui.theme.MeditationTrackerTheme
import com.tuescuela.meditationtracker.ui.viewmodel.MeditationViewModel
import com.tuescuela.meditationtracker.ui.viewmodel.MeditationViewModelFactory

/**
* MainActivity: El corazón de la aplicación Android
*
* Responsabilidades:
* 1. Inicializar la base de datos
* 2. Crear el repositorio
* 3. Configurar el ViewModel
* 4. Establecer el contenido de Compose
*
* Ciclo de vida:
* onCreate() -> onStart() -> onResume() -> [APP VISIBLE] ->
* onPause() -> onStop() -> onDestroy()
  */
  class MainActivity : ComponentActivity() {

  /**
    * onCreate: Se llama cuando se crea la Activity
    * Solo se ejecuta UNA vez (a menos que el sistema destruya la app)
      */
      override fun onCreate(savedInstanceState: Bundle?) {
      super.onCreate(savedInstanceState)

      /**
        * enableEdgeToEdge: Permite que el contenido use toda la pantalla
        * (incluye el área de la barra de estado)
        *
        * Pedagogía: Diseño inmersivo moderno
          */
          enableEdgeToEdge()

      /**
        * Inicializar la base de datos
        * Singleton pattern asegura una sola instancia
          */
          val database = MeditationDatabase.getDatabase(applicationContext)
          val repository = MeditationRepository(database.meditationDao())

      /**
        * setContent: Define la UI de Compose
        * Reemplaza el tradicional setContentView(R.layout.activity_main)
          */
          setContent {
          /**
            * Aplicar el tema
              */
              MeditationTrackerTheme {
              /**
                * Surface: Contenedor base con color de fondo
                * Como el lienzo de un pintor
                  */
                  Surface(
                  modifier = Modifier.fillMaxSize(),
                  color = MaterialTheme.colorScheme.background
                  ) {
                  /**
                    * Crear el ViewModel
                    * viewModel() es una función de Compose que:
                    * 1. Crea el ViewModel si no existe
                    * 2. Lo reutiliza si ya existe
                    * 3. Lo mantiene durante cambios de configuración
                    *
                    * factory: Necesario para pasar parámetros al ViewModel
                      */
                      val viewModel: MeditationViewModel = viewModel(
                      factory = MeditationViewModelFactory(repository)
                      )

                  /**
                    * Iniciar el sistema de navegación
                      */
                      NavigationGraph(viewModel = viewModel)
                      }
                      }
                      }
                      }
                      }
```
Paso 6.3: ViewModelFactory
Concepto pedagógico: El Factory es un patrón de diseño que crea objetos. Como una fábrica que produce productos personalizados.
```kotlin
// ui/viewmodel/MeditationViewModelFactory.kt
package com.tuescuela.meditationtracker.ui.viewmodel

import androidx.lifecycle.ViewModel
import androidx.lifecycle.ViewModelProvider
import com.tuescuela.meditationtracker.data.repository.MeditationRepository

/**
* Factory para crear ViewModels con parámetros
*
* ¿Por qué necesitamos esto?
* - ViewModel normalmente se crea sin parámetros
* - Nuestro ViewModel necesita el repositorio
* - Factory permite inyectar dependencias
*
* Analogía: Como pedir una hamburguesa personalizada
* Le dices al chef qué ingredientes quieres
  */
  class MeditationViewModelFactory(
  private val repository: MeditationRepository
  ) : ViewModelProvider.Factory {

  /**
    * create: Método que Android llama para crear el ViewModel
    *
    * @Suppress("UNCHECKED_CAST"): Le decimos al compilador
    * "confía en mí, sé lo que hago"
    *
    * Pedagogía: Type casting
    * Convertimos un tipo genérico a nuestro tipo específico
      */
      @Suppress("UNCHECKED_CAST")
      override fun <T : ViewModel> create(modelClass: Class<T>): T {
      if (modelClass.isAssignableFrom(MeditationViewModel::class.java)) {
      return MeditationViewModel(repository) as T
      }
      throw IllegalArgumentException("Unknown ViewModel class")
      }
      }
```
📱 Fase 7: Configuración del Manifest
Concepto pedagógico: El Manifest es como el acta de nacimiento de tu app. Le dice a Android qué es tu app y qué permisos necesita.
```xml
<!-- AndroidManifest.xml -->
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
xmlns:tools="http://schemas.android.com/tools">

    <!-- 
        Permisos de Internet (si en el futuro agregas sincronización en la nube)
        No es necesario para la versión actual, pero es buena práctica incluirlo
    -->
    <!-- <uses-permission android:name="android.permission.INTERNET" /> -->

    <application
        android:allowBackup="true"
        android:dataExtractionRules="@xml/data_extraction_rules"
        android:fullBackupContent="@xml/backup_rules"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/Theme.MeditationTracker"
        tools:targetApi="31">
        
        <!-- 
            MainActivity: Punto de entrada de la aplicación
            
            android:exported="true": Permite que el launcher abra la app
            
            intent-filter: Define qué acciones puede manejar esta Activity
            - MAIN: Es la Activity principal
            - LAUNCHER: Aparece en el app drawer (cajón de apps)
        -->
        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:theme="@style/Theme.MeditationTracker">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>

</manifest>
```
🎓 Fase 8: Pruebas y Mejores Prácticas
Paso 8.1: Datos de Prueba (Opcional pero Recomendado)
Concepto pedagógico: Es difícil probar una app vacía. Creemos datos de ejemplo para visualizar mejor.
```kotlin
// util/TestDataHelper.kt
package com.tuescuela.meditationtracker.util

import com.tuescuela.meditationtracker.data.database.MeditationSession
import com.tuescuela.meditationtracker.data.database.SessionType
import com.tuescuela.meditationtracker.data.repository.MeditationRepository
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch
import java.util.*

/**
* Helper para generar datos de prueba
* Útil durante el desarrollo
*
* IMPORTANTE: Eliminar o deshabilitar en producción
  */
  object TestDataHelper {

  /**
    * Insertar datos de ejemplo
    * Crea 14 días de sesiones con variedad
      */
      fun insertSampleData(repository: MeditationRepository) {
      CoroutineScope(Dispatchers.IO).launch {
      val calendar = Calendar.getInstance()

           // Generar sesiones para los últimos 14 días
           for (daysAgo in 0..13) {
               calendar.timeInMillis = System.currentTimeMillis()
               calendar.add(Calendar.DAY_OF_YEAR, -daysAgo)
               
               // Algunas días tienen múltiples sesiones
               val sessionsToday = when {
                   daysAgo % 3 == 0 -> 2 // Cada 3 días, 2 sesiones
                   daysAgo % 7 == 0 -> 0 // Cada semana, día de descanso
                   else -> 1
               }
               
               repeat(sessionsToday) { sessionIndex ->
                   // Variar la hora del día
                   calendar.set(Calendar.HOUR_OF_DAY, 8 + (sessionIndex * 8))
                   
                   val session = MeditationSession(
                       type = getRandomSessionType(),
                       durationMinutes = getRandomDuration(),
                       date = calendar.timeInMillis,
                       mood = (3..5).random(), // Moods positivos mayormente
                       notes = getSampleNote()
                   )
                   
                   repository.insertSession(session)
               }
           }
      }
      }

  private fun getRandomSessionType(): SessionType {
  return SessionType.values().random()
  }

  private fun getRandomDuration(): Int {
  val commonDurations = listOf(5, 10, 15, 20, 30)
  return commonDurations.random()
  }

  private fun getSampleNote(): String {
  val notes = listOf(
  "Sesión muy relajante",
  "Me sentí más centrado",
  "Difícil concentrarme hoy",
  "Excelente práctica matutina",
  "Necesitaba esto después del trabajo",
  ""
  )
  return notes.random()
  }
  }
  Para usar los datos de prueba (agregar en MainActivity, solo durante desarrollo):
  kotlin// En MainActivity.onCreate(), después de crear el repository:
  // SOLO PARA DESARROLLO - COMENTAR EN PRODUCCIÓN
  // TestDataHelper.insertSampleData(repository)
```

---

### Paso 8.2: Buenas Prácticas Implementadas

**Explicación pedagógica detallada de las mejores prácticas que hemos aplicado:**

#### 1. **Arquitectura MVVM (Model-View-ViewModel)**
```
┌─────────────────────────────────────────┐
│              UI (Compose)               │  ← Lo que ve el usuario
│  HomeScreen, AddSessionScreen, etc.    │
└──────────────────┬──────────────────────┘
│ Observa StateFlow
↓
┌──────────────────────────────────────────┐
│          ViewModel                       │  ← Lógica de presentación
│   MeditationViewModel                    │
└──────────────────┬───────────────────────┘
│ Usa
↓
┌──────────────────────────────────────────┐
│         Repository                       │  ← Abstracción de datos
│    MeditationRepository                  │
└──────────────────┬───────────────────────┘
│ Accede
↓
┌──────────────────────────────────────────┐
│       Data Source (Room)                 │  ← Persistencia
│  MeditationDatabase + DAO                │
└──────────────────────────────────────────┘
```
Ventajas:

Separación de responsabilidades: Cada capa tiene un trabajo específico
Testeable: Puedes probar cada capa independientemente
Mantenible: Cambios en una capa no afectan otras
Escalable: Fácil agregar funcionalidades

Analogía: Como un restaurante:

View: El comedor (donde come el cliente)
ViewModel: El mesero (toma pedidos, trae comida)
Repository: El gerente (coordina todo)
Data Source: La cocina (prepara la comida)


2. Reactive Programming con Flow
```kotlin
// En lugar de callbacks complicados:
   // ❌ MAL:
   fun getSessions(callback: (List<Session>) -> Unit) {
   // Código complejo con callbacks anidados
   }
// ✅ BIEN:
val sessions: Flow<List<Session>> = dao.getAllSessions()
```
Ventajas:

Automático: La UI se actualiza cuando cambian los datos
Sin memory leaks: Se cancela automáticamente
Código más limpio: No más callbacks anidados

Analogía: Como suscribirte a un canal de YouTube. Te llegan notificaciones automáticas de nuevos videos, sin tener que revisar manualmente.

3. Single Source of Truth (SSOT)
```   kotlin// El repositorio es la ÚNICA fuente de verdad
   class MeditationRepository(private val dao: MeditationDao) {
   val allSessions: Flow<List<MeditationSession>> = dao.getAllSessions()
   // Todos acceden a los datos desde aquí
   }
```

**Principio:** Los datos fluyen en una sola dirección.
```
Database → Repository → ViewModel → UI
←            ←           ←
(write)      (events)   (user actions)
```
Ventajas:

Consistencia: Todos ven los mismos datos
Sin conflictos: No hay versiones diferentes de la verdad
Debuggeable: Fácil rastrear de dónde vienen los datos


4. Inyección de Dependencias Manual
```kotlin
// ❌ MAL: ViewMOdel crea sus dependencias (acoplamiento fuerte)
   class MeditationViewModel {
   private val repository = MeditationRepository(/* ¿cómo obtengo el DAO? */)
   }

// ✅ BIEN: Dependencias inyectadas (acoplamiento débil)
class MeditationViewModel(
private val repository: MeditationRepository
) : ViewModel()
```
   Ventajas:

Testeable: Puedes inyectar mocks para testing
Flexible: Fácil cambiar implementaciones
Desacoplado: Clases no dependen de implementaciones concretas

Analogía: Como un teléfono con cargador intercambiable. No está soldado, puedes usar diferentes cargadores.

5. Composables Reutilizables
```kotlin
// Componentes pequeños y enfocados
   @Composable
   fun SessionCard(session: MeditationSession, onDelete: (() -> Unit)? = null)

@Composable
fun StatisticsCard(statistics: SessionStatistics)

@Composable
fun PieChartCard(data: List<TypeDuration>)
```
Principio SOLID: Single Responsibility Principle

Cada componente hace UNA cosa bien

Ventajas:

Reutilizable: Usa SessionCard en múltiples pantallas
Mantenible: Cambios en un lugar se reflejan en todos
Testeable: Probar componentes individuales


6. Manejo Correcto de Estados
```kotlin
// Estados bien definidos
   sealed class UiState {
   object Loading : UiState()
   data class Success(val data: List<Session>) : UiState()
   data class Error(val message: String) : UiState()
   }
 ```
   Evita estados imposibles:
   ```kotlin// ❌ MAL: Estados inconsistentes posibles
   var isLoading = true
   var data: List<Session>? = listOf(...) // ¿Loading pero con datos?
   var error: String? = "Error" // ¿Loading y error al mismo tiempo?

// ✅ BIEN: Solo un estado válido a la vez
sealed class State
```
7. Validación de Datos
```kotlin
fun insertSession(type: SessionType, duration: Int, mood: Int, notes: String) {
   // Validar ANTES de procesar
   if (duration <= 0) {
   _message.value = "La duración debe ser mayor a 0"
   return
   }

   if (mood !in 1..5) {
   _message.value = "El estado de ánimo debe estar entre 1 y 5"
   return
   }

   // Proceder solo si es válido
   viewModelScope.launch {
   repository.insertSession(...)
   }
   }
```
Principio: Fail fast (fallar rápido)

Validar lo antes posible
Feedback inmediato al usuario
Evitar datos corruptos en la BD


8. Strings Hardcodeados vs Resources
   Para producción profesional, deberías usar:
```xml
<!-- res/values/strings.xml -->
   <resources>
   <string name="app_name">Meditación Tracker</string>
   <string name="add_session">Agregar sesión</string>
   <string name="duration_label">Duración (minutos)</string>
    <!-- etc. -->
</resources>
```
```kotlin
// En Composables:
Text(text = stringResource(R.string.add_session))
```

Ventajas:

Localización: Fácil traducir a otros idiomas
Mantenimiento: Cambiar textos sin tocar código
Consistencia: Reutilizar textos idénticos


Paso 8.3: Optimizaciones de Performance
```kotlin
// 1. Keys en LazyColumn para performance
items(
items = sessions,
key = { it.id } // ← IMPORTANTE: Ayuda a Compose a reciclar views eficientemente
) { session ->
SessionCard(session)
}

// 2. remember para evitar recálculos
@Composable
fun ExpensiveComponent() {
val expensiveValue = remember {
// Esto solo se calcula UNA vez
calculateSomethingExpensive()
}
}

// 3. derivedStateOf para cálculos basados en estado
val filteredSessions by remember {
derivedStateOf {
sessions.value.filter { it.mood >= 4 }
}
}
```

---

## 📖 Fase 9: Cómo Ejecutar y Probar

### Paso 9.1: Ejecutar en Emulador

1. **Abrir AVD Manager** en Android Studio
2. **Crear un dispositivo virtual:**
   - Dispositivo recomendado: Pixel 5
   - Sistema: Android 13 (API 33) o superior
3. **Click en Run** ▶️ (triángulo verde)
4. **Esperar a que compile y se instale**

### Paso 9.2: Probar Funcionalidades

**Checklist de pruebas:**
```
□ La app inicia sin crashes
□ Puedo agregar una sesión de meditación
□ El gráfico de pastel muestra los datos
□ El gráfico de barras muestra datos diarios
□ Las estadísticas se calculan correctamente
□ Puedo eliminar una sesión
□ Los datos persisten al cerrar y reabrir la app
□ El tema oscuro funciona correctamente
□ La navegación funciona (back button)
□ Las validaciones funcionan (duración = 0 da error)
Paso 9.3: Debugging
Logs útiles:
kotlin// En ViewModel o Repository
Log.d("MeditationApp", "Insertando sesión: $session")
Log.d("MeditationApp", "Total de sesiones: ${sessions.size}")

// Ver logs en Logcat (Android Studio)
// Filtrar por tag: "MeditationApp"

🎯 Ejercicios para los Estudiantes
Ejercicio 1: Agregar Filtro por Tipo
Dificultad: ⭐⭐☆☆☆
Agrega un filtro en HomeScreen para ver solo sesiones de un tipo específico.
Pistas:

Agregar un Row con chips en HomeScreen
Modificar el StateFlow para filtrar sesiones
Usar getSessionsByType() del repositorio

Ejercicio 2: Pantalla de Estadísticas Detalladas
Dificultad: ⭐⭐⭐☆☆
Crea una pantalla nueva que muestre estadísticas avanzadas:

Racha actual (días consecutivos)
Mejor semana
Hora del día más productiva

Ejercicio 3: Modo Oscuro Manual
Dificultad: ⭐⭐☆☆☆
Agrega un switch para alternar modo oscuro manualmente (sin depender del sistema).
Pistas:

Crear un PreferencesDataStore
Agregar botón en TopBar
Pasar el valor a MeditationTrackerTheme

Ejercicio 4: Exportar Datos a CSV
Dificultad: ⭐⭐⭐⭐☆
Implementa funcionalidad para exportar todas las sesiones a un archivo CSV.
Pistas:

Usar java.io.FileWriter
Solicitar permiso de escritura
Compartir archivo usando Intent.ACTION_SEND


🎓 Conceptos Clave Aprendidos
Para los Estudiantes - Resumen Final
1. Arquitectura:

✅ MVVM para separar responsabilidades
✅ Repository pattern para abstracción de datos
✅ Single Source of Truth

2. Base de Datos:

✅ Room para persistencia local
✅ DAOs para acceso a datos
✅ TypeConverters para tipos personalizados

3. UI Moderna:

✅ Jetpack Compose (UI declarativa)
✅ Material Design 3
✅ Estados reactivos con Flow

4. Gráficos:

✅ Canvas API para dibujar gráficos personalizados
✅ Matemáticas aplicadas (ángulos, proporciones)
✅ Visualización de datos

5. Buenas Prácticas:

✅ Inyección de dependencias
✅ Validación de datos
✅ Manejo de estados
✅ Código limpio y documentado


🚀 Próximos Pasos (Mejoras Futuras)
Fase 1 (Básico) ✅
├── Base de datos local
├── CRUD de sesiones
├── Gráficos básicos
└── Navegación simple

Fase 2 (Intermedio) 📋
├── Notificaciones (recordatorios diarios)
├── Widget para la pantalla de inicio
├── Exportar/Importar datos
└── Temas personalizables

Fase 3 (Avanzado) 🎯
├── Backend con Firebase/Supabase
├── Sincronización entre dispositivos
├── Análisis con Machine Learning
├── Compartir en redes sociales
└── Reproductor de música/sonidos ambiente
```
