backend:
  name: github
  repo: SEUUSUARIO/SEUREPO
  branch: main

media_folder: "assets/uploads"
public_folder: "/assets/uploads"

site_url: https://SEUUSUARIO.github.io/SEUREPO

collections:
  - name: "articles"
    label: "Matérias"
    folder: "content/articles"
    create: true
    slug: "{{slug}}"
    fields:
      - {label: "Título", name: "title", widget: "string"}
      - {label: "Subtítulo", name: "subtitle", widget: "string"}
      - {label: "Autor", name: "author", widget: "string"}
      - {label: "Categoria", name: "category", widget: "select", options: ["Basquete","Notícias","Opinião","Vídeos","Entrevistas"]}
      - {label: "Imagem", name: "image", widget: "image"}
      - {label: "Conteúdo", name: "body", widget: "markdown"}

  - name: "authors"
    label: "Jornalistas"
    folder: "content/authors"
    create: true
    slug: "{{slug}}"
    fields:
      - {label: "Nome", name: "name", widget: "string"}
      - {label: "Cargo", name: "role", widget: "string"}
      - {label: "Idade", name: "age", widget: "number"}
      - {label: "Foto", name: "photo", widget: "image"}
      - {label: "Bio", name: "bio", widget: "markdown"}
