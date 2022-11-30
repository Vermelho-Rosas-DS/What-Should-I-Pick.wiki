## Sumário

 - [Política de contribuição](#politica-de-contribuicao)

### Política de contribuição

Supondo que você tenha sido atribuído a uma issue A, para resolvê-la, você deverá seguir os seguintes passos:

#### Criar nova _branch_ para a issue

Cada _issue_ deverá ser resolvida em uma _branch_ própria que sai da versão mais recente da _develop_  (_branch_ principal do projeto). Primeiro, você deverá mudar para a _branch_ _develop_ e garantir que está na última versão:

##### Mudar para a _branch_ _develop_
```bash
git checkout develop
```

##### Buscar por atualizações vindas do _GitHub_
```bash
git fetch
```

##### Forçar a branch _develop_ local a ficar igual à versão do GitHub
```bash
git reset --hard origin/develop
```
> Obs.: Qualquer modificação que você tenha no repositório local (isto é, não enviada pro GitHub), vai ser perdida.

##### Criar a nova _branch_

As _branches_ deverão seguir uma nomenclatura ditada pela regra:
`<tipo-da-issue>/<atividade-da-branch>` mas escrito em inglês.

O `<tipo-da-issue>` poderá ter três valores possíveis:
1. `feat` para _issues_ de criação de novas funcionalidades (a issue tem a label _enhancement_)
2. `fix` para _issues_ de correção de bug (a issue tem a label _bug_)
3. `docs` para _issues_ de documentação (a issue tem a label _documentation_)

A `<atividade-da-branch>` basicamente é a descrição da atividade feita na _issue_ escrito em inglês e separando as palavras com hífen (-). Por exemplo, para a issue: _Criar model Spell_, um exemplo válido seria `create-model-spell`.

Ou seja, deverá ser criada a _branch_ com o comando
```bash
git checkout -b <tipo-da-issue>/<atividade-da-branch>
```

> Exemplo: Para a issue, Criar rotina de atualização de estatísticas de campeões, teriamos a branch `feat/create-champion-statistics-updating-rotine`

#### _Commitar_ alterações

As alterações feitas no código, deverão ser commitadas. Para verificar qual o estado do repositório local, use o comando

```bash
git status
```

Supondo que se alterou os arquivos `app/models/champion.rb` e `app/controllers/champions_controller.rb`. Para commitar esses dois arquivos, você deverá adicionar essas alterações no git:

##### Adicionar alterações

```bash
git add file1 file2 file3 ... fileN
```
> Exemplo: `git add app/models/champion.rb app/controllers/champions_controller.rb`

Após adicionar as alterações, você deverá criar o _commit_ (novo _checkpoint_ no histórico do repositório).

As mensagens de commit deverão ser um texto que descreve assertivamente o que aquelas mudanças representam. Por exemplo, se fosse feita uma alteração na model _champion_ que adiciona uma restrição de que não se pode criar um _champion_ com nome vazio, a mensagem de commit seria: `add champion name presence validation`.

##### Criar _commit_

Para criar o commit, use o comando:
```git
git commit -m "<mensagem-do-commit>"
```
Todas as alterações que foram adicionadas serão commitadas.
> Exemplo de commit: `git commit -m "add champion name presence validation"`

#### Subir _commits_ para o _GitHub_

Para subir os commits que você fez no Github, use o comando:
```git
git push origin <nome-da-branch-da-issue>
```
> Substitua `<nome-da-branch-da-issue>` pelo nome da _branch_  que você criou para estar resolvendo a _issue_.

#### Criar Pull Request
Ao subir alterações para a _branch_ de resolução da _issue_ você deverá criar um _pull request_ para seu código ser avaliado e posteriormente adicionando na _branch_ principal, que é a _develop_.

Caso você tenha feito um _push_ recentemente na _branch_ da issue, ao acessar a página principal do repositório, aparecerá uma mensagem em amarelo para você estar criando o _pull request_ para a _branch_ develop.