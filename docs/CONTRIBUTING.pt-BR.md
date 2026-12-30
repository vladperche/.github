# Guia de Contribuição

Obrigado por dedicar seu tempo para contribuir! Toda ajuda é muito bem-vinda, seja corrigindo bugs, sugerindo novas funcionalidades ou melhorando a documentação.

## Código de Conduta

Ao participar deste projeto, espera-se que você mantenha um ambiente respeitoso, colaborativo e acolhedor para todos. Caso exista um arquivo `CODE_OF_CONDUCT.md` no repositório, por favor leia-o antes de interagir.

## Como você pode contribuir?

### 1. Reportando Bugs
Antes de abrir uma *Issue* sobre um bug, verifique se ele já não foi reportado por outra pessoa. Se for um problema novo, abra uma *Issue* incluindo:
* Um título claro e descritivo.
* Passos exatos para reproduzir o erro.
* O comportamento esperado versus o comportamento atual.
* Capturas de tela, logs ou versão do ambiente/navegador (se aplicável).

### 2. Sugerindo Melhorias
Ideias para novos recursos são ótimas! Abra uma *Issue* descrevendo:
* O problema ou necessidade que a funcionalidade resolve.
* Como você imagina que ela deveria funcionar.
* Possíveis alternativas que você já considerou.

### 3. Enviando Alterações de Código (Pull Requests)

Siga o fluxo abaixo para enviar suas contribuições:

1. **Faça um Fork** do repositório para a sua conta.
2. **Clone** o seu fork localmente:
   ```bash
   git clone [https://github.com/SEU_USUARIO/NOME_DO_REPOSITORIO.git](https://github.com/SEU_USUARIO/NOME_DO_REPOSITORIO.git)
    ```
3. **Crie uma nova branch** a partir da branch principal (`main`):
    ```bash
    git checkout -b type/short-description
    ```
    Examplos:
    - `feat/new-filter`
    - `fix/calculation-bug`
    - `doc/update-readme`
4. **Faça suas alterações**, mantendo um código limpo, e seguindo os padrões do projeto atual.
5. **Teste suas alterações** localmente (se o repositório possuir testes automatizados, tenha certeza que todos passaram).
6. **Commit suas alterações** com uma mensagem clara e objetiva:
    ```bash
    git commit -m "feat: add new feature"
    ```
7. **Envie** sua branch para o seu fork (use o mesmo nome de branch do passo anterior):
    ```bash
    git push origin type/short-description
    ```
8. **Abra uma Pull Request (PR)** explicando claramente o que foi modificado, e se possível, referenciando a _Issue_ (ex. `Closes #12`)

## Convenções de Commits
Para manter o histórico organizado, é recomendável que siga a seguinte padronização de Commits:
- `feat: New feature`
- `fix: Bug fix`
- `docs: Documentation changes only`
- `style: Formatting, semicolons, whitespace (no logic changes)`
- `refactor: Code refactoring that neither fixes a bug nor adds a feature`
- `test: Adding or updating tests`
- `chore: Maintenance tasks, dependency updates, or build changes`

## Dúvidas?
Se você ainda tem alguma dúvida sobre como configurar seu ambiente para algum projeto específico, leia o arquivo `README.md` no repositório do projeto, ou abra um incidente com seus questionamentos.
