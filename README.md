# GameVault

GameVault es una aplicación Flutter creada para la gestión y visualización de videojuegos. Permite organizar títulos, ver detalles, añadir nuevos juegos y explorar una interfaz moderna y sencilla.

## 🚀 Características principales

* Lista de videojuegos con portada, nombre y detalles.
* Vista detallada de cada juego.
* Navegación sencilla mediante pantallas y widgets propios de Flutter.
* Proyecto estructurado siguiendo buenas prácticas.

## 📁 Estructura del proyecto

```
lib/
 ├── main.dart
 ├── models/
 ├── screens/
 ├── widgets/
 └── utils/
```

## 🛠️ Tecnologías usadas

* **Flutter** (Dart)
* **Material Design**

## ▶️ Cómo ejecutar el proyecto

1. Instala Flutter en tu sistema.
2. Clona el repositorio:

   ```bash
   git clone https://github.com/LambdaShuttle21/gamevault2.git
   ```
3. Entra al directorio del proyecto:

   ```bash
   cd gamevault2/game_vault
   ```
4. Ejecuta:

   ```bash
   flutter pub get
   flutter run
   ```

## 📤 Entrega

Este repositorio contiene todo el código fuente solicitado para la práctica. Incluye:

* Proyecto Flutter completo.
* Archivo README.md con la documentación mínima.

## 👤 Autor

**Pedro Cazot (LambdaShuttle21)**

---

Si necesitas añadir capturas, instrucciones más técnicas o una descripción más formal según lo que pida tu profe, dímelo y lo ajustamos. 🚀

## Ejecución
1. Instalar dependencias: `flutter pub get`
2. Ejecutar: `flutter run`

## Ajustes guardados
- Tema oscuro/claro (persistente con SharedPreferences)
- Plataforma por defecto al añadir juego

## Diseño de SettingsService
El `SettingsService` centraliza la gestión de preferencias con `SharedPreferences`.  
Se implementa como singleton y expone un `ValueNotifier` para cambios en tiempo real, como el modo oscuro.  
Esto desacopla la lógica de persistencia de la UI y asegura que los ajustes se mantengan entre sesiones.
