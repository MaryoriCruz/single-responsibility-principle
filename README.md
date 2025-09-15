# ⭐ Single Responsibility Principle (SRP)

El **Principio de Responsabilidad Única** establece que **cada clase o función debe tener una sola responsabilidad** y, por lo tanto, **una única razón para cambiar**.  
Aplicar este principio ayuda a mantener el código **limpio, fácil de entender, probar y escalar**.

---

## 📖 Presentación

He preparado una presentación completa donde explico este principio con ejemplos de la vida real, casos de código incorrecto y correcto, así como sus beneficios.

👉 [Ver la presentación en PDF](./SRP-SingleResponsability.pdf)

---

## 💻 Ejemplo en código

### ❌ Ejemplo incorrecto
Una clase que hace demasiadas cosas a la vez:
```js
class User {
  saveUserToDB(user) {
    // guardar en la base de datos
  }

  sendWelcomeEmail(user) {
    // enviar correo de bienvenida
  }
}
### ✅ Ejemplo correcto

Separando responsabilidades en clases diferentes:

class UserRepository {
  saveUserToDB(user) {
    // guardar en la base de datos
  }
}

class EmailService {
  sendWelcomeEmail(user) {
    // enviar correo de bienvenida
  }
}

class UserService {
  constructor(repo, email) {
    this.repo = repo;
    this.email = email;
  }

  createUser(user) {
    this.repo.saveUserToDB(user);
    this.email.sendWelcomeEmail(user);
  }
}

✅ Beneficios del SRP

✔ Código más fácil de mantener

✔ Menos errores al hacer cambios

✔ Reutilización de componentes

✔ Claridad en las responsabilidades

🎯 Conclusión

El Single Responsibility Principle (SRP) nos enseña que cada clase o función debe enfocarse en una sola tarea, evitando mezclar responsabilidades que complican el mantenimiento y generan errores.
