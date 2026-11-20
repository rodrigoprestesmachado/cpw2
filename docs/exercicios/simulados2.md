---
layout: default
title: Simulado 2ª Parte
parent: Simulados
nav_order: 42
has_toc: false
has_children: true
---

## Questões práticas

### Promise

1. Crie uma função chamada `simularRequisicao(valor)` que retorne uma *Promise*.
Ela deve ser resolvida se o valor for `true` e rejeitada se for `false`.
Trate os dois resultados em uma chamada com `.then()` e `.catch()`.

Nota: [https://www.w3schools.com/js/js_promise.asp](https://www.w3schools.com/js/js_promise.asp)
{: .fs-3 }

2. Implemente uma função chamada `buscarUsuarios()` que utilize `fetch()` para
acessar a URL `https://test.com/users`. Faça o tratamento da *Promise*:
converta a resposta para JSON, verifique respostas HTTP inválidas e trate
erros com `.catch()` (ou `try`/`catch`, se preferir `async`/`await`). Em caso
de sucesso, a função deve devolver os dados. Em caso de falha, deve devolver
um erro tratado ou uma mensagem descritiva.
{: .fs-3 }

### Vue.js

3. Crie uma página HTML com o Vue carregado por CDN e uma aplicação montada
em `<div id="app">`. Declare `tarefas` como um array vazio e `novaTarefa`
como uma string vazia. Mostre um `<input>` ligado a `novaTarefa` com
`v-model` e um botão "Adicionar" que chama um método `adicionar`. O método
deve inserir o texto no array com `push` e limpar o campo. Liste as tarefas
com `v-for`. Quando o array estiver vazio, mostre com `v-if` a mensagem
"Nenhuma tarefa cadastrada".
{: .fs-3 }

### Componentes

4. Crie um componente Vue chamado `ControleDeCliques` com uma prop
`valorInicial` (número). O total de cliques começa nesse valor e aparece no
template. Um botão soma 1 ao total. A cada clique, o componente emite o
evento `alterou` com o novo total. No componente pai, use o filho com
`valorInicial` igual a `0` e mostre em um parágrafo o último valor recebido
no evento.
{: .fs-3 }

### HTTP

5. Leia a requisição abaixo e responda, em poucas linhas: (a) o método;
(b) o caminho do recurso; (c) o valor do cabeçalho `Content-Type`; (d) se a
mensagem tem corpo e qual é esse corpo.

```
POST /api/livros HTTP/1.1
Host: api.exemplo.com
Content-Type: application/json

{"titulo": "Dom Casmurro"}
```
{: .fs-3 }

## Questões teóricas

### Promise

1. O que é uma *Promise* em JavaScript?
* A) Um tipo de loop para executar código repetidamente.
* B) Um objeto que representa o resultado de uma operação assíncrona.
* C) Uma estrutura para declarar variáveis constantes.
* D) Um método para manipular o DOM.
{: .fs-3 }

2. Quais são os três estados de uma *Promise*?
* A) `"running"`, `"stopped"` e `"paused"`
* B) `"open"`, `"closed"` e `"pending"`
* C) `"pending"`, `"fulfilled"` e `"rejected"`
* D) `"started"`, `"inProgress"` e `"done"`
{: .fs-3 }

3. Como você pode obter o resultado de uma *Promise* bem-sucedida?
* A) Usando `then(...)`
* B) Usando `for`
* C) Usando `while`
* D) Usando `switch`
{: .fs-3 }

4. Como você pode tratar um erro (rejeição) de uma *Promise*?
* A) Com `then(...)`
* B) Com `catch(...)`
* C) Com `if`
* D) Com `map(...)`
{: .fs-3 }

5. Qual é a utilidade das palavras-chave `async` e `await` no contexto de *Promises*?
* A) Acelerar as *Promises* para que sejam síncronas.
* B) Simplificar o uso das *Promises*, permitindo aguardar a resolução de uma *Promise* dentro de uma função assíncrona.
* C) Criar *Promises* mais seguras.
* D) Cancelar *Promises* automaticamente.
{: .fs-3 }

6. O que é encadeamento de *Promises* (*promise chaining*)?
* A) Usar várias *Promises* em paralelo, sem depender umas das outras.
* B) Retornar outra *Promise* dentro de `then(...)`, para executar operações assíncronas em sequência.
* C) Encerrar uma *Promise* com `finally` imediatamente.
* D) Usar `Promise.resolve()` várias vezes para conectar *Promises*.
{: .fs-3 }

### Vue.js

7. O que é o Vue.js?
* A) Uma linguagem de programação que substitui o JavaScript.
* B) Um framework JavaScript para construir interfaces de usuário.
* C) Um banco de dados para aplicações web.
* D) Um servidor HTTP.
{: .fs-3 }

8. O que é a reatividade no Vue?
* A) A capacidade de o Vue responder mais rápido que o servidor.
* B) Quando um dado muda, a tela que depende dele é atualizada automaticamente.
* C) A necessidade de chamar `document.getElementById` a cada mudança.
* D) O recarregamento da página inteira a cada clique.
{: .fs-3 }

9. Qual diretiva cria uma ligação de mão dupla entre um campo de formulário e um dado?
* A) `v-bind`
* B) `v-for`
* C) `v-model`
* D) `v-on`
{: .fs-3 }

10. Qual é a diferença entre `v-if` e `v-show`?
* A) Não há diferença: são apenas nomes diferentes.
* B) `v-if` remove o elemento do DOM, enquanto `v-show` apenas o esconde com CSS.
* C) `v-show` remove o elemento do DOM, enquanto `v-if` apenas o esconde com CSS.
* D) `v-if` só funciona dentro de um componente `.vue`.
{: .fs-3 }

11. Qual é a principal função da diretiva `v-bind` em Vue?
* A) Executar métodos imediatamente quando a aplicação é criada.
* B) Declarar propriedades que um componente espera receber.
* C) Gerar eventos de clique automaticamente.
* D) Vincular dinamicamente um atributo HTML a uma expressão reativa.
{: .fs-3 }

12. Qual gancho do ciclo de vida é chamado quando a aplicação já está visível no DOM?
* A) `beforeCreate`
* B) `created`
* C) `mounted`
* D) `unmounted`
{: .fs-3 }

### Componentes

13. O que é um componente no Vue?
* A) O comando que cria a pasta do projeto.
* B) Um trecho reutilizável da interface, em geral gravado em um arquivo `.vue`.
* C) Um evento que o filho envia ao pai.
* D) A versão do Node.js exigida pelo Vue.
{: .fs-3 }

14. Quais são os três blocos de um arquivo `.vue`?
* A) `header`, `main` e `footer`
* B) `data`, `methods` e `mounted`
* C) `template`, `script` e `style`
* D) `props`, `emit` e `ref`
{: .fs-3 }

15. Qual é o papel de uma prop?
* A) Avisar o pai de que um botão foi clicado.
* B) Guardar o CSS do componente.
* C) Levar um dado do componente pai para o componente filho.
* D) Ligar o servidor de desenvolvimento.
{: .fs-3 }

16. Como o pai escuta um evento `alterou` emitido pelo filho?
* A) Com `defineProps({ alterou: true })` no filho.
* B) Com `v-model="alterou"` dentro do botão do filho.
* C) Com `@alterou` na tag do filho, no template do pai.
* D) Com `npm run dev` no terminal.
{: .fs-3 }

17. Qual frase descreve o caminho dos dados entre pai e filho?
* A) O filho escreve direto nas variáveis do pai.
* B) Eventos descem e props sobem.
* C) Props descem, do pai para o filho, e eventos sobem, do filho para o pai.
* D) Props e eventos só funcionam dentro do mesmo arquivo.
{: .fs-3 }

### HTTP

18. Qual é o principal propósito do protocolo HTTP (*Hypertext Transfer Protocol*) na Web?
* A) Definir a formatação e o layout visual das páginas web no navegador (CSS).
* B) Gerenciar o endereçamento e o roteamento de pacotes de dados pela internet (TCP/IP).
* C) Transferir documentos e outros dados de recursos entre um servidor e um cliente.
* D) Proteger a comunicação entre servidores web e navegadores por meio de criptografia (HTTPS).
{: .fs-3 }

19. Qual é a principal função do método HTTP GET?
* A) Testar se um servidor está online, sem solicitar nenhum dado.
* B) Solicitar e recuperar dados de um recurso específico do servidor.
* C) Enviar dados e criar novos recursos no servidor.
* D) Excluir um recurso específico no servidor.
{: .fs-3 }

20. Qual é a principal função do método HTTP POST?
* A) Buscar um recurso sem alterar o estado do servidor.
* B) Enviar dados para criar um novo recurso.
* C) Obter apenas os cabeçalhos, sem o corpo da resposta.
* D) Perguntar ao servidor quais métodos ele aceita.
{: .fs-3 }

21. O que indicam, de forma geral, os códigos de status 2xx, 4xx e 5xx?
* A) 2xx sucesso, 4xx erro do cliente, 5xx erro do servidor.
* B) 2xx redirecionamento, 4xx sucesso, 5xx erro do cliente.
* C) 2xx erro do servidor, 4xx sucesso, 5xx redirecionamento.
* D) 2xx erro do cliente, 4xx erro do servidor, 5xx sucesso.
{: .fs-3 }

22. Qual código de status significa que o recurso solicitado não foi encontrado?
* A) `200`
* B) `201`
* C) `404`
* D) `500`
{: .fs-3 }

23. Para que serve o cabeçalho `Content-Type`?
* A) Informar o tamanho em bytes do corpo da mensagem.
* B) Informar como o corpo da mensagem deve ser interpretado, por exemplo `application/json`.
* C) Identificar qual servidor virtual está sendo acessado.
* D) Guardar o identificador de sessão do navegador.
{: .fs-3 }

24. O que compõe a primeira linha de uma requisição HTTP/1.1?
* A) Código de status, mensagem textual e versão do protocolo.
* B) Método, caminho do recurso e versão do protocolo.
* C) Cabeçalho `Host`, cabeçalho `Accept` e corpo.
* D) Apenas a URL completa, incluindo o domínio.
{: .fs-3 }
