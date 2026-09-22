# **Pruebas Realizadas**


## 📝 Caso de Prueba: Intento de inicio de sesión de usuario no registrado

**Módulo:** Ciudadano - Iniciar Sesión  
**Tipo de Prueba:** Prueba Negativa (Validación de Existencia)

### 📌 Descripción
Se probó la respuesta del sistema al ingresar credenciales pertenecientes a una cuenta que no se encuentra registrada en la base de datos.

### 👣 Pasos ejecutados
1. Ingresar a la interfaz de "Ciudadano - Iniciar Sesión".
2. Completar el campo *Correo Electrónico* con un correo no registrado: "pepitoperez@gmail.com".
3. Completar el campo *Contraseña* con un valor cualquiera.
4. Presionar el botón **"Iniciar Sesión"
### ✅ Resultado Esperado
El sistema debe denegar el acceso y notificar al usuario con un mensaje claro, evitando revelar información sensible de la base de datos pero indicando que la cuenta o credenciales no son válidas.

### 🎯 Resultado Obtenido
El sistema impidió el acceso correctamente y mostró la alerta en pantalla: *"Credenciales inválidas. Verifica tu correo y contraseña.

### 📸 Evidencia
![Evidencia de credenciales no registradas](
<img width="885" height="627" alt="image" src="https://github.com/user-attachments/assets/0f368354-bfef-4d64-9455-2ba8ceed48fd" />.png)