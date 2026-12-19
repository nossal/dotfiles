# Agents

## bash, environment

Do not overwrite existing files with `>` and `>>`, use `>!` and `>>!` to bypass.

## Language
Use Pt-BR on these cases:
- Commit messages
- Comments and doc strings in source code
- README and documentation files.

Prefer English in:
- Files, classes, modules, packages, variables, functions, and methods names

## Git & commits
- Ask before any commit, showing the commit message
- Don't bother to push

## Tools
- Use `fd` instead of `find` and `ls -R`
- Use `rg` (ripgrep) instead of `grep`
- Use `sg` (ast-grep), for structural/syntax-aware code search, instead of regex hacks
- Use `scc` for source code statistics

## Formatting and Style
- Avoid chained ternary operators
- No one-line `if` statements. They can be braceless like this:
  ```java
  if (something == true)
    return OK
  ```

- Use one empty line to visually separate logic blocks

  **Wrong:**
  ```typescript
  const type = document.createElement("select");
  type.value = TYPES.includes(String(data.type)) ? String(data.type) : "IMG";
  field("Tipo", type);
  const input = (label: string, value: unknown, placeholder = "") => {
    const el = document.createElement("input");
    el.value = value == null || value === "null" ? "" : String(value);
    el.addEventListener("keydown", (e) => {
      if (e.key === "Enter") {
        e.preventDefault();
        submit();
      }
    });
    return field(label, el) as HTMLInputElement;
  };
  const title = input("Título", data.title);
  const link = input("Link", data.link, "https://…");
  container.appendChild(form);
  ```

  **Right:**
  ```typescript
  const type = document.createElement("select");
  type.value = TYPES.includes(String(data.type)) ? String(data.type) : "IMG";

  field("Tipo", type);

  const input = (label: string, value: unknown, placeholder = "") => {
    const el = document.createElement("input");
    el.value = value == null || value === "null" ? "" : String(value);

    el.addEventListener("keydown", (e) => {
      if (e.key === "Enter") {
        e.preventDefault();
        submit();
      }
    });

    return field(label, el) as HTMLInputElement;
  };

  const title = input("Título", data.title);
  const link = input("Link", data.link, "https://…");
  container.appendChild(form);
  ```
