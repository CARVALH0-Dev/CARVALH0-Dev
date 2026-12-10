# Olá, eu sou o Lucas Carvalho Cerqueira! 👋

### 💻 CARVALHO_DEV · Full stack em formação

Apaixonado por construir soluções e explorar ferramentas novas.  
Aqui é onde eu indexo meus projetos e mostro o que estou aprendendo.

---

## 🛠️ Tecnologias & Ferramentas

<p>
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=linux,java,nodejs,nextjs,react,postgresql,c,cpp,git,github&perline=5" alt="Tecnologias" />
  </a>
</p>

**Também no radar:** SQL Server

---

## ☀️ Vamos conversar!

Aberto a colaboração, ideias e trocas sobre código.

[![GitHub](https://img.shields.io/badge/GitHub-CARVALH0--Dev-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/CARVALH0-Dev)

---

## 🧬 Fun fact

O portfólio começou antes dos projetos — agora só falta encher essa página. 😄

---

```jsx
export default function CarvalhoDev() {
  const me = {
    name: "Lucas Carvalho Cerqueira",
    alias: "CARVALHO_DEV",
    role: "Full stack em formação",
    stack: [
      "Linux", "Java", "Node.js", "Next.js", "React",
      "PostgreSQL", "SQL Server", "C", "C++",
    ],
    learning: true,
  };

  return (
    <profile>
      <h1>{me.name}</h1>
      <p>{me.alias} · {me.role}</p>
      <ul>{me.stack.map((tech) => <li key={tech}>{tech}</li>)}</ul>
    </profile>
  );
}
```
