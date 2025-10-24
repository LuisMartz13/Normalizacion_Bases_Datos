# 🧮 Normalización de la Base de Datos 
# Estudiante
### Luis Alberto Martínez Ortigoza  2890-23-24854

## 🎯 **Objetivo**
Aplicar los principios de normalización hasta la **Tercera Forma Normal (3NF)** para eliminar redundancias, asegurar la consistencia de los datos y facilitar su mantenimiento.

---

## 🧩 **Análisis inicial (0NF)**

### Tabla original: `Registro_Cursos`

| ID_Registro | Curso | Profesor | Email_Profesor | Estudiantes | Emails_Estudiantes | Créditos | Facultad |
|--------------|--------|-----------|----------------|--------------|--------------------|-----------|-----------|
| 1 | Bases de Datos | Ana Torres | ana@uni.edu | Luis, María, Jorge | luis@uni.edu, maria@uni.edu, jorge@uni.edu | 4 | Ingeniería |
| 2 | Programación Web | Carlos López | carlos@uni.edu | Pedro, Ana, Lucía | pedro@uni.edu, ana@uni.edu, lucia@uni.edu | 5 | Ingeniería |

### ❌ Problemas detectados
- Contiene **valores multivaluados** (listas de estudiantes y correos).  
- **Redundancia** de datos: el nombre y correo del profesor se repiten si enseña varios cursos.  
- **Dificultad para actualizar** o eliminar datos sin inconsistencias.  
- No hay **claves claras** que identifiquen de forma única cada entidad (curso, estudiante, profesor).

---

## 🧱 **Primera Forma Normal (1NF)**

### 📘 Regla
Cada campo debe contener **un solo valor atómico**, y cada registro debe ser único.

### 🔧 Cambios realizados
- Separar los nombres y correos de estudiantes en filas individuales.  
- Mantener un registro único por combinación de curso y estudiante.

### 🧮 Nueva estructura (1NF)

| ID_Registro | Curso | Profesor | Email_Profesor | Estudiante | Email_Estudiante | Créditos | Facultad |
|--------------|--------|-----------|----------------|-------------|------------------|-----------|-----------|
| 1 | Bases de Datos | Ana Torres | ana@uni.edu | Luis | luis@uni.edu | 4 | Ingeniería |
| 2 | Bases de Datos | Ana Torres | ana@uni.edu | María | maria@uni.edu | 4 | Ingeniería |
| 3 | Bases de Datos | Ana Torres | ana@uni.edu | Jorge | jorge@uni.edu | 4 | Ingeniería |
| 4 | Programación Web | Carlos López | carlos@uni.edu | Pedro | pedro@uni.edu | 5 | Ingeniería |
| 5 | Programación Web | Carlos López | carlos@uni.edu | Ana | ana@uni.edu | 5 | Ingeniería |
| 6 | Programación Web | Carlos López | carlos@uni.edu | Lucía | lucia@uni.edu | 5 | Ingeniería |

---

## 🧩 **Segunda Forma Normal (2NF)**

### 📘 Regla
- Debe estar en **1NF**.  
- Todos los **atributos no clave** deben depender completamente de la **clave primaria completa**, no solo de una parte.

### 🔧 Cambios realizados
- Separar la información en **tres tablas**:
  - **Cursos**
  - **Profesores**
  - **Estudiantes**
- Crear una tabla intermedia **Inscripciones** para relacionar cursos y estudiantes.

### 🧮 Estructura resultante (2NF)

**Tabla: Profesores**
| ID_Profesor | Nombre_Profesor | Email_Profesor |
|--------------|----------------|----------------|
| 1 | Ana Torres | ana@uni.edu |
| 2 | Carlos López | carlos@uni.edu |

**Tabla: Cursos**
| ID_Curso | Nombre_Curso | Créditos | Facultad | ID_Profesor |
|-----------|---------------|-----------|-----------|-------------|
| 1 | Bases de Datos | 4 | Ingeniería | 1 |
| 2 | Programación Web | 5 | Ingeniería | 2 |

**Tabla: Estudiantes**
| ID_Estudiante | Nombre_Estudiante | Email_Estudiante |
|----------------|-------------------|------------------|
| 1 | Luis | luis@uni.edu |
| 2 | María | maria@uni.edu |
| 3 | Jorge | jorge@uni.edu |
| 4 | Pedro | pedro@uni.edu |
| 5 | Ana | ana@uni.edu |
| 6 | Lucía | lucia@uni.edu |

**Tabla: Inscripciones**
| ID_Curso | ID_Estudiante |
|-----------|----------------|
| 1 | 1 |
| 1 | 2 |
| 1 | 3 |
| 2 | 4 |
| 2 | 5 |
| 2 | 6 |

---

## 🧠 **Tercera Forma Normal (3NF)**

### 📘 Regla
- Debe estar en **2NF**.  
- No debe haber **dependencias transitivas** (atributos que dependan de otro atributo no clave).

### 🔧 Cambios realizados
- La tabla `Cursos` tiene “Facultad”, que no depende directamente del curso sino del profesor (si todos los cursos del profesor pertenecen a la misma facultad).  
- Crear una nueva tabla `Facultades` para evitar dependencia transitiva.

### 🧮 Diseño final (3NF)

**Tabla: Facultades**
| ID_Facultad | Nombre_Facultad |
|--------------|----------------|
| 1 | Ingeniería |

**Tabla: Profesores**
| ID_Profesor | Nombre_Profesor | Email_Profesor | ID_Facultad |
|--------------|----------------|----------------|--------------|
| 1 | Ana Torres | ana@uni.edu | 1 |
| 2 | Carlos López | carlos@uni.edu | 1 |

**Tabla: Cursos**
| ID_Curso | Nombre_Curso | Créditos | ID_Profesor |
|-----------|---------------|-----------|--------------|
| 1 | Bases de Datos | 4 | 1 |
| 2 | Programación Web | 5 | 2 |

**Tabla: Estudiantes**
| ID_Estudiante | Nombre_Estudiante | Email_Estudiante |
|----------------|-------------------|------------------|
| 1 | Luis | luis@uni.edu |
| 2 | María | maria@uni.edu |
| 3 | Jorge | jorge@uni.edu |
| 4 | Pedro | pedro@uni.edu |
| 5 | Ana | ana@uni.edu |
| 6 | Lucía | lucia@uni.edu |

**Tabla: Inscripciones**
| ID_Curso | ID_Estudiante |
|-----------|----------------|
| 1 | 1 |
| 1 | 2 |
| 1 | 3 |
| 2 | 4 |
| 2 | 5 |
| 2 | 6 |

---

## 🏁 **Conclusión**

La tabla original contenía redundancias, datos agrupados y dependencias incorrectas.  
Tras aplicar las tres formas normales:

- Se separaron los datos en **entidades independientes**.  
- Se eliminaron **valores repetidos y multivaluados**.  
- Se mejoró la **integridad referencial** y el **mantenimiento** del sistema.  

La base de datos ahora es más eficiente, escalable y coherente con los principios del diseño relacional.
