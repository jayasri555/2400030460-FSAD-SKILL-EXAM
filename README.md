# FSAD Hibernate Maven Project

This project demonstrates basic Hibernate operations (insert and delete) on a `Department` entity using a Maven project structure.

## Setup Instructions

1. **Database**
   - Create a MySQL database named `fsadexam`.
   - Example SQL:
     ```sql
     CREATE DATABASE fsadexam;
     ```
   - Make sure the MySQL server is running and update the credentials in `hibernate.cfg.xml`.

2. **Build**
   - Navigate to the project root directory and run:
     ```bash
     mvn clean compile
     ```

3. **Run**
   - Execute the client class:
     ```bash
     mvn exec:java -Dexec.mainClass="com.klef.fsad.exam.ClientDemo"
     ```
   - You can then choose to insert a department or delete one by ID.

## Project Structure

- `src/main/java/com/klef/fsad/exam/Department.java` - the entity class
- `src/main/java/com/klef/fsad/exam/ClientDemo.java` - CLI client to perform operations
- `src/main/resources/hibernate.cfg.xml` - Hibernate configuration
- `pom.xml` - Maven project definition

## Entity Details

The `Department` class includes:

- `id` (auto-generated)
- `name`
- `description`
- `date` (java.util.Date)
- `status`
- `location` (additional attribute)

## Notes

- Ensure you have a compatible MySQL driver and Hibernate versions configured in `pom.xml`.
- hbm2ddl.auto is set to `update` for development convenience.

---

_By creating this project, the requirements (a) project, (b) packages/files/database are satisfied. Don't forget to sign the attendance sheet if needed._