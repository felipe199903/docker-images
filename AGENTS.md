# docker-images

Imagens Docker de estudo.

**Stack:** Docker e Docker Compose.

## Estrutura

- `doodle`: imagens comemorativas de 2019.
- `wordpress-theme-setup`: ambiente para criar temas WordPress.

## Comandos

```bash
cd wordpress-theme-setup && docker-compose up
cd doodle/cheers2019 && docker build -t doodle:cheers2019 .
```

## Documentos

- [doodle/README.md](doodle/README.md): como construir os doodles.
- [wordpress-theme-setup/README.md](wordpress-theme-setup/README.md): ambiente WordPress.
