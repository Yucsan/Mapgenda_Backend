# 🛠️ Mapgenda Backend

[Versión en español](README.md)

REST API built in Java with Spring Boot as the backend of the **Mapgenda** mobile app ([Android client](https://github.com/Yucsan/Android_Mapgenda)). It handles user authentication, cloud storage, media management and data synchronisation between the mobile client and third-party services such as **Google Sign-In** and **Cloudinary**.

---

## 🌐 General architecture

<img src="assets/estructura.jpg" alt="General architecture" width="700"/>

---

## ✨ Main features

- Sign-up and authentication with **Google Sign-In**
- Session management with **JWT**
- Media storage and upload through **Cloudinary**
- Persistence with PostgreSQL + JPA
- RESTful API for synchronisation with the mobile app
- Security with **Spring Security**

---

## ⚙️ Tech stack

| Component           | Technology                      |
|---------------------|---------------------------------|
| **Framework**       | Spring Boot 3.4.4               |
| **Language**        | Java 21                         |
| **Build tool**      | Maven                           |
| **Database**        | PostgreSQL + Spring Data JPA    |
| **Security**        | Spring Security + JWT           |
| **Authentication**  | Google Sign-In API              |
| **DTO ↔ Entities**  | MapStruct                       |
| **Boilerplate**     | Lombok                          |
| **JSON mapper**     | Jackson                         |

---

## 🖼️ Visual tech stack

<img src="assets/tecno_back.jpg" alt="Visual tech stack" width="700"/>

---

## 🚀 Installation

### 🔧 Requirements

- JDK 21
- PostgreSQL running, with the `pgcrypto` and `uuid-ossp` extensions (the script creates them; it needs a user with permission to do so)
- Maven 3.8+

### 📥 1. Clone the repository

```bash
git clone https://github.com/Yucsan/Mapgenda_Backend.git
cd Mapgenda_Backend
```

### 🗄️ 2. Create the database

```bash
createdb mapgenda_db
psql -d mapgenda_db -f mapgenda_db/mapgenda_db.sql
```

### 🔑 3. Configure credentials

The `local` profile is used by default. Set these environment variables before starting:

| Variable | Use |
|---|---|
| `DB_PASSWORD` | PostgreSQL password (`local` profile, `postgres` user) |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary account name |
| `CLOUDINARY_API_KEY` | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret |

The Google client ID is set in `UsuarioController.java`. Do not commit real keys to the repository.

### ▶️ 4. Run

```bash
mvn spring-boot:run
```

---

## 🗄️ Database design

The schema is in the [`mapgenda_db`](mapgenda_db/mapgenda_db.sql) folder.

<img src="assets/db_structure.jpg" alt="Database structure" width="700"/>

When designing the schema, one of the key challenges was giving the application **geographic scalability**. At first it was meant to work in a single city, such as Seville, but I wanted it to operate **anywhere in the world**.

I realised that *places* alone were not enough to build efficient searches or organise global routes. I needed an **additional layer** to group those places and allow queries by area. That is how the **Ubicación** (location) entity came about.

A "location" may seem the same as a "place", but they are different concepts: an **Ubicación** groups **multiple places in the same geographic area** (currently a country or province). This allows **spatial filters**, offline caching of whole regions and scaling the app to other countries.

This separation also adds **flexibility**: places are kept as they arrive from Google Places, while locations define the scope of download, search and navigation, **without duplicating information or compromising the model**. The result is an architecture designed to **grow geographically without redoing the base design**.

---

## 👤 Administrator user

To access the interface, create your own administrator user. The password is stored as a BCrypt hash: first generate the hash of the password you choose (for example, with Spring Security's `BCryptPasswordEncoder` or a BCrypt tool) and replace it in the script:

```sql
-- Create a user with the ADMIN role
INSERT INTO public.usuario (
    id, nombre, apellido, email, contrasena, fecha_registro, rol, verificado
) VALUES (
    uuid_generate_v4(),
    'Admin',
    'Principal',
    'admin@example.com',
    '<BCRYPT_HASH_OF_YOUR_PASSWORD>',
    CURRENT_TIMESTAMP,
    'ADMIN',
    true
);
```
