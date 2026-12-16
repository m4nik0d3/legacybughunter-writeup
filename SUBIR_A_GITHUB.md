# Cómo subir este writeup a GitHub

## Opción A — Desde la web (sin comandos)

1. Crea un repo nuevo en https://github.com/new (ej. nombre `legacybughunter-writeup`).
2. En el repo, pulsa **Add file → Upload files**.
3. Arrastra el `README.md` y **la carpeta `images/` entera**.
4. **Commit changes**. Listo: el README se ve en la portada con las imágenes.

## Opción B — Desde la terminal

```bash
cd legacybughunter-writeup

git init
git add .
git commit -m "Writeup Legacy Bughunter (DockerLabs)"
git branch -M main

# Cambia TU-USUARIO por tu usuario de GitHub
git remote add origin https://github.com/TU-USUARIO/legacybughunter-writeup.git
git push -u origin main
```

## Sugerencias para el repo

- **Descripción (About):** `Writeup de la máquina Legacy Bughunter de DockerLabs — reconocimiento, fuzzing, fuerza bruta SSH y escalada por sudo.`
- **Topics:** `dockerlabs`, `writeup`, `ctf`, `pentesting`, `hacking-etico`, `linux`, `privilege-escalation`

## Antes de subir

- Añade (opcional) las capturas que faltan: `15-ssh-hydra.png` y `16-privesc-root.png` (ver `images/_COLOCAR_CAPTURAS_AQUI.txt`).
- Puedes borrar `images/_COLOCAR_CAPTURAS_AQUI.txt`, `images/.gitkeep` y este archivo antes del commit si no los quieres en el repo.
