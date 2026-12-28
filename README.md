# 🧪 QA API Testing Practice — REST API & Bug Reporting Portfolio

**Autora / Author:** Vera Kindelan Antonova — *Computer Science Engineer (CUJAE) | QA Engineer & IT Support*  
**Herramientas / Tools:** Visual Studio Code, Thunder Client, YouGile, Obsidian, GitHub  
**API bajo prueba / API Under Test:** `https://jsonplaceholder.typicode.com`

---

## 📋 Descripción del Proyecto / Project Overview

Este repositorio documenta pruebas funcionales, negativas y de validación ejecutadas sobre endpoints RESTful (`GET`, `POST`, `PUT`, `DELETE`). Incluye el diseño de casos de prueba estructurados (*Test Cases*) y el reporte profesional de defectos (*Bug Reports*) siguiendo estándares de Aseguramiento de Calidad (QA).

This repository documents functional, negative, and validation tests executed against RESTful endpoints (`GET`, `POST`, `PUT`, `DELETE`), including structured Test Cases and standardized Bug Reports.

---

## ✅ Matriz de Casos de Prueba Ejecutados / Test Cases Execution Matrix

| ID | Método / Method | Endpoint | Descripción / Description | Datos de Entrada / Payload | Resultado Esperado / Expected | Resultado Actual / Actual | Estado / Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-001** | `GET` | `/users/1` | Consultar un usuario existente por ID válido. | N/A | `200 OK` + JSON con datos del usuario `id: 1`. | `200 OK` + JSON (`Leanne Graham`). | **PASS** |
| **TC-002** | `GET` | `/users/9999` | Consultar un usuario inexistente (*Edge Case*). | N/A | `404 Not Found` + cuerpo vacío `{}`. | `404 Not Found` + `{}`. | **PASS** |
| **TC-003** | `POST` | `/users` | Crear usuario con formato de correo inválido (sin `@`). | `{"name": "Vera Kindelan", "email": "correo-sin-arroba"}` | `400 Bad Request` + mensaje de validación. | `201 Created` (acepta correo inválido). | **FAIL (BUG-001)** |
| **TC-004** | `PUT` | `/users/1` | Actualizar nombre y correo de un usuario existente. | `{"id": 1, "name": "Vera Kindelan (Actualizado)", "email": "vera.qa@ejemplo.com"}` | `200 OK` + JSON con campos actualizados. | `200 OK` + JSON actualizado. | **PASS** |
| **TC-005** | `DELETE` | `/users/1` | Eliminar un registro de usuario existente. | N/A | `200 OK` o `204 No Content`. | `200 OK` + `{}`. | **PASS** |

---

## 🐞 Reporte de Defecto Detectado / Bug Report

### **[BUG-001] [API - POST /users] El sistema permite crear un usuario con formato de correo electrónico inválido**

* **Entorno / Environment:** API Pública JSONPlaceholder / Visual Studio Code + Thunder Client  
* **Severidad / Severity:** Mayor (*Major*)  
* **Prioridad / Priority:** Alta (*High*)  
* **Precondiciones / Preconditions:** Endpoint `POST /users` disponible y operativo.  

#### Pasos para reproducir / Steps to Reproduce:
1. Abrir **Thunder Client** en Visual Studio Code y seleccionar el método HTTP `POST`.
2. Ingresar la URL `https://jsonplaceholder.typicode.com/users`.
3. En la pestaña **Body** (formato `JSON`), enviar el siguiente objeto:
   ```json
   {
     "name": "Vera Kindelan",
     "email": "correo-sin-arroba"
   }
   ```
4. Hacer clic en el botón **Send**.

#### Resultado Actual / Actual Result:
El servidor responde con código **`201 Created`** y crea el registro almacenando un correo electrónico mal formado sin símbolo `@` ni dominio válido.

#### Resultado Esperado / Expected Result:
El servidor debe validar el formato del campo `email` y rechazar la petición devolviendo código **`400 Bad Request`** junto con un mensaje de error claro.

---

## 🛠️ Stack Técnico Aplicado / Tech Stack
* **API Testing:** Thunder Client (VS Code)
* **Bug Tracking:** YouGile (Tablero Kanban QA)
* **Documentación / Knowledge Base:** Obsidian (Markdown)
* **Control de Versiones / Version Control:** Git & GitHub
