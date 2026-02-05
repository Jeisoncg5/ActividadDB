# Actividad: Normalización (1FN, 2FN y 3FN) — Entrega

---

## 1) Primera Forma Normal (1FN)

### Regla aplicada
- Todos los atributos deben ser **atómicos** (un solo valor por celda).
- No deben existir **columnas repetidas** ni listas dentro de una celda.
- Se define una **clave primaria**.

### Tabla en 1FN

#### Ciudadano_1FN

| id_ciudadano (PK) | genero | edad | periodo | discapacidad (Si/No) | tipo_discapacidad | cabeza_familia (Si/No) | experiencia_migratoria (Si/No) | categoria | tipo_identificacion | orientacion_sexual | grupo_etnico | educacion | ocupacion | zona_residencia | barrio | comuna |
|---|---|---:|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |

---

## 2) Segunda Forma Normal (2FN)

### Regla aplicada
- Estar en 1FN.
- Eliminar **dependencias parciales**.

---

### Diseño 2FN 

#### Ciudadano_2FN

| id_ciudadano (PK) | genero | edad | periodo | id_categoria (FK) | id_tipo_identificacion (FK) | id_discapacidad (FK) | tipo_discapacidad | cabeza_familia (Si/No) | experiencia_migratoria (Si/No) | id_orientacion_sexual (FK) | id_etnia (FK) | id_educacion (FK) | id_ocupacion (FK) | id_zona_residencia (FK) | barrio | comuna |
|---|---|---:|---|---:|---:|---:|---|---|---|---:|---:|---:|---:|---:|---|---|
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |

---

### Catálogos 2FN

#### Categoria
| id_categoria (PK) | categoria |
|---:|---|
| 1 | Adulto mayor |
| 2 | Juventud |

#### Tipo_Identificacion
| id_tipo_identificacion (PK) | identificacion |
|---:|---|
| 1 | Cédula de ciudadanía |
| 2 | Tarjeta de identidad |

#### Discapacidad
| id_discapacidad (PK) | discapacidad |
|---:|---|
| 1 | Sí |
| 2 | No |

#### Orientacion_Sexual
| id_orientacion_sexual (PK) | orientacion |
|---:|---|
| 1 | Heterosexual |
| 2 | Homosexual |
| 3 | Bisexual |

#### Grupo_Etnico
| id_etnia (PK) | etnia |
|---:|---|
| 1 | (por definir) |
| 2 | (por definir) |

#### Educacion
| id_educacion (PK) | educacion |
|---:|---|
| 1 | Primaria |
| 2 | Secundaria |
| 3 | Ninguno |

#### Ocupacion
| id_ocupacion (PK) | ocupacion |
|---:|---|
| 1 | (por definir) |
| 2 | (por definir) |

#### Zona_Residencia
| id_zona_residencia (PK) | zona |
|---:|---|
| 1 | Rural |
| 2 | Urbano |

---

## 3) Tercera Forma Normal (3FN)

---

### Diseño 3FN

#### Ciudadano_3FN

| id_ciudadano (PK) | genero | edad | periodo | id_categoria (FK) | id_tipo_identificacion (FK) | id_discapacidad (FK) | tipo_discapacidad | cabeza_familia (Si/No) | experiencia_migratoria (Si/No) | id_orientacion_sexual (FK) | id_etnia (FK) | id_educacion (FK) | id_ocupacion (FK) | id_zona_residencia (FK) | id_barrio (FK) |
|---|---|---:|---|---:|---:|---:|---|---|---|---:|---:|---:|---:|---:|---:|
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |

---

### Tablas de ubicación (3FN)

#### Comuna
| id_comuna (PK) | nombre_comuna |
|---:|---|
| 1 | (por definir) |

#### Barrio
| id_barrio (PK) | nombre_barrio | id_comuna (FK) |
|---:|---|---:|
| 1 | (por definir) | 1 |

---



---
