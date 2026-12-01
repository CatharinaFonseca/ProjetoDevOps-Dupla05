# Projeto DevOps: Dupla05

Site: https://catharinafonseca.github.io/ProjetoDevOps-Dupla05/ (status em /status.html)
Imagem: ghcr.io/catharinafonseca/projetodevops-dupla05

## O fluxo completo
Quando um commit ou tag é enviado via `git push` para o repositório no GitHub, o workflow do GitHub Actions é acionado automaticamente. A pipeline instala as dependências, executa os testes automatizados da aplicação e, se tudo passar, constrói a imagem Docker. Em seguida, o Actions faz login no GitHub Container Registry (GHCR) e publica a imagem versionada com a respectiva tag (`v1`, `v2`, `v3`). Por fim, executamos `docker pull` e `docker run` no ambiente local ou Codespace, mapeando a porta para subir o contêiner em execução.

## Linha do tempo
- **v1:** Publicação inicial da API funcional com a rota `/saude`, página de status e pipeline de CI/CD gerando e publicando a imagem versionada no GHCR.
- **v2:** Refatoração da porta da aplicação no código sem atualizar o mapeamento/exposição esperado no contêiner, o que fez o teste de conexão (`curl`) falhar ao tentar acessar a porta antiga.
- **v3:** Rollback da mudança por meio de `git revert` no commit da refatoração, gerando um novo commit seguro, publicando a tag `v3` e restaurando o funcionamento na porta original.

## O que os testes não pegaram
Os testes automatizados validaram a lógica interna das rotas da aplicação em memória/ambiente de teste, mas não testaram o contêiner Docker rodando de ponta a ponta com o mapeamento real de portas (`-p`) e uma requisição HTTP externa real contra a porta esperada. Para pegar esse problema antes da publicação, incluiríamos no workflow do GitHub Actions uma etapa que sobe o contêiner recém-construído e executa um *smoke test* com `curl` na porta e rota `/saude` antes de fazer o `push` da imagem para o GHCR.

## Quem fez o quê
**Aluno A (Catharina Fonseca):** Configurei o repositório e a visibilidade do pacote no GHCR, validei a execução das versões `v1`, `v2` e `v3` via Docker, identifiquei a quebra após a refatoração da porta e executei o rollback com `git revert` gerando a tag `v3`, além de estruturar o `README.md` final.

**Aluno B (Joyce Boaventura):** Configurei a publicação de imagens versionadas, alterando o Dockerfile e criando o workflow publicar-imagem.yml. Publiquei as versões v1 e v2, simulei uma falha alterando a porta da API de 5005 para 5006, identifiquei o problema pelos logs e realizei o rollback operacional para a v1.