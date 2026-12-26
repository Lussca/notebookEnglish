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

A página foi feita para rodar como artefato no Claude, que fornece o banco de dados (`claude.use("db")`) e a voz (`claude.use("tts")`). Aberta fora do Claude, ela mostra as telas, mas não carrega nem salva dados. As aulas ficam no banco do artefato e não fazem parte deste repositório.
