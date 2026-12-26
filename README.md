# Caderno de inglês

Página de estudo de inglês com foco em fala e pronúncia, usada junto com a Teacher Helena, uma skill do Claude.

## O que tem

- **Início:** próxima aula, semana, dias seguidos, tarefas e cronômetro de 1h30.
- **Caderno:** aulas, frases e correções registradas pela Helena, com busca e notas próprias.
- **Praticar:** revisão espaçada, com áudio, reconhecimento de fala e gravação.
- **Sons:** dez pontos de pronúncia para brasileiros e teste de ouvido.
- **Trilha:** temas do A1 ao C1.

## Arquivos

- `index.html`: a página inteira (HTML, CSS e JavaScript, sem etapa de build).
- `skill/english-teacher/SKILL.md`: as instruções da Helena.

## Como roda

O mesmo `index.html` funciona de dois jeitos:

- **No Claude**, como artefato: o Claude fornece o banco de dados (`claude.use("db")`) e a voz (`claude.use("tts")`). É onde a Helena registra as aulas. Elas ficam no banco do artefato e não fazem parte deste repositório.
- **Na web**, fora do Claude: a página usa a voz do navegador e salva o progresso só nele. Cada pessoa tem o seu, e limpar os dados do navegador apaga tudo. O Caderno não aparece, porque depende das aulas da Helena.

## Publicar no GitHub Pages (grátis)

No repositório: **Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save**. O site fica em `https://lussca.github.io/notebookEnglish/`.
