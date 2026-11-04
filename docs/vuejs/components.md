---
layout: default
title: Componentes
parent: Frameworks
nav_order: 22
---

{% raw %}

# Componentes 🧩

<center>
    <iframe src="https://cpw2.rpmhub.dev/vuejs/slides-componentes/index.html#/"
        title="Componentes Vue" width="90%" height="500" style="border:none;">
    </iframe>
</center>

Esta página acompanha os slides, na mesma ordem. São quatro partes: criar um
projeto, entender o arquivo `.vue`, enviar dados ao filho e receber avisos do
filho. A matéria vem primeiro 📖. Os exercícios práticos 🛠️ ficam juntos no
final, e o gabarito ✅ vem logo depois. Tente antes de descer até ele.
{: .fs-3 }

A aula de [Vue.js](https://cpw2.rpmhub.dev/vuejs/vuejs.html) usou uma página
HTML e a CDN. Aqui o mesmo Vue passa a viver em arquivos `.vue`, do jeito que
um projeto real é escrito.
{: .fs-3 }

## Parte 1: Criando um projeto Vue 🚀

### Por que sair da página solta 📄

Um arquivo `.vue` reúne, num lugar só, a tela, a lógica e o CSS de um
componente. O navegador lê HTML, CSS e JavaScript. Quem faz a tradução é o
**Vite** ⚡, a ferramenta de construção que o Vue usa por padrão. Com ela,
salvar o arquivo atualiza a página aberta, e o endereço da aplicação usa
`http`, como o de um site de verdade.
{: .fs-3 }

### O que o computador precisa 🧰

Três ferramentas, e a aula pode começar 🎉.
{: .fs-3 }

1. 💻 **VS Code**, o editor da disciplina.
2. 🎨 A extensão **Vue - Official**. No VS Code, abra o painel de extensões,
   procure esse nome e instale a que tem mais downloads. Ela colore o arquivo
   `.vue` e completa o código enquanto você digita. Materiais mais antigos
   chamam essa extensão de Volar. É a mesma família.
3. 🟢 **Node.js**, o mesmo runtime da aula de Node. A documentação atual do Vue
   aceita a linha 22 a partir da versão 22.18, e também a versão 24.12 ou
   posterior. As versões da linha 23, e as da linha 24 anteriores a 24.12,
   ficam de fora dessa faixa.
{: .fs-3 }

No terminal:
{: .fs-3 }

```bash
node -v
```
{: .fs-3 }

O número que aparecer é a versão instalada. Se o comando não for encontrado,
ou se a versão estiver fora da faixa, instale uma versão atual em
[nodejs.org](https://nodejs.org) e abra um terminal novo.
{: .fs-3 }

### Criar o projeto ✨

O comando oficial pergunta o nome do projeto e monta a pasta. Na primeira vez
ele baixa a ferramenta, então o computador precisa de internet.
{: .fs-3 }

1. Crie uma pasta para reunir os projetos da disciplina, por exemplo
   `projetos`, e abra essa pasta no VS Code.
2. Abra o terminal pelo menu Terminal, Novo Terminal.
3. Confira se o terminal está na pasta certa. No macOS e no Linux, `ls`. No
   Windows, `dir`.
4. Rode `npm create vue@latest`.
5. Quando pedir o nome, escreva `ola-vue`.
6. O assistente oferece ferramentas extras: TypeScript, JSX, Vue Router,
   Pinia, testes, ESLint, Prettier e Vue DevTools. Escolha **Não** em todas.
   Enter confirma a opção marcada. O projeto fica pequeno e fácil de ler.
7. No fim, o terminal sugere os próximos comandos. Rode, nesta ordem:
{: .fs-3 }

```bash
cd ola-vue
npm install
npm run dev
```
{: .fs-3 }

`npm install` baixa as bibliotecas do projeto. `npm run dev` liga o servidor
de desenvolvimento. O terminal imprime um endereço local, em geral
`http://localhost:5173`. Se o navegador não abrir sozinho, copie esse
endereço. A página que aparece é o exemplo que o próprio Vue gerou 🎉.
{: .fs-3 }

Deixe esse terminal aberto enquanto trabalha. Cada salvamento no editor
atualiza a tela. Para encerrar o servidor, use Ctrl+C nesse terminal.
{: .fs-3 }

## Parte 2: Arquivos Vue e componentes 🗂️

### O componente 🧩 {#componentes}

Um **componente** é um trecho da interface com uma função clara. Pode ser uma
saudação, um cartão de livro ou um formulário. Sozinho, ele é pequeno. Junto
com outros, forma a página.
{: .fs-3 }

O mesmo componente pode aparecer várias vezes, e cada uso pode receber dados
diferentes. No Vue, ele fica gravado num arquivo `.vue`.
{: .fs-3 }

O projeto que você acabou de criar já mostra um componente na tela: o arquivo
`src/App.vue`. Os componentes novos entram nele. Os outros arquivos gerados
podem permanecer na pasta. A tela mostra só o que `App.vue` usa.
{: .fs-3 }

### O arquivo .vue 📁 {#arquivos-vue}

Esse arquivo também é chamado de SFC, sigla em inglês para componente de
arquivo único. Três blocos ficam juntos:
{: .fs-3 }

* **`<template>`** descreve o HTML do componente. Vale o que você já usou na aula
  de Vue: `{{ }}`, `v-if`, `v-for`, `v-model` e `@click`.
* **`<script setup>`** guarda os dados e as funções. O que for declarado ali
  fica disponível no template. Essa escrita é a forma atual do Vue 3, a
  Composition API. As variáveis e as funções ficam declaradas direto nesse
  script, no lugar de `data()` e `methods` da aula com CDN.
* **`<style scoped>`** guarda o CSS do componente. Com `scoped`, a regra vale
  para o HTML deste arquivo. Outro componente pode ter um `<p>` de outra cor.
{: .fs-3 }

A ordem dos blocos é livre. Nos exemplos desta aula o template vem primeiro,
para a tela aparecer antes da lógica. O projeto gerado às vezes traz o script
no topo. Os dois jeitos funcionam.
{: .fs-3 }

Um primeiro componente, `src/components/Saudacao.vue`:
{: .fs-3 }

```html
<template>
  <p>Olá, {{ curso }}!</p>
</template>

<script setup>
const curso = 'CPW2'
</script>

<style scoped>
p {
  color: teal;
}
</style>
```
{: .fs-3 }

Leia de cima para baixo. O template escreve um parágrafo e pede o valor de
`curso`. O script declara essa constante. O style pinta o parágrafo de verde
azulado, e só o deste componente.
{: .fs-3 }

`curso` é texto fixo. Uma constante dá conta disso. Quando o valor muda e a
tela precisa acompanhar, entra o `ref`, na parte 3.
{: .fs-3 }

### Usar o componente 🔗

`App.vue` importa o arquivo e usa o nome dele como tag. O import já registra
o componente. A inicial maiúscula ajuda o olho: `<Saudacao />` é um componente
nosso, `<p>` é HTML.
{: .fs-3 }

Substitua o conteúdo de `src/App.vue` por:
{: .fs-3 }

```html
<template>
  <Saudacao />
</template>

<script setup>
import Saudacao from './components/Saudacao.vue'
</script>
```
{: .fs-3 }

O nome da tag, o nome do import e o nome do arquivo se encontram:
`Saudacao`, sem acento, em `Saudacao.vue`. Salve os dois arquivos. A página
que já está aberta passa a mostrar "Olá, CPW2!" 👋.
{: .fs-3 }

## Parte 3: Propriedades 🏷️ {#propriedades}

### Props ⬇️

Até aqui a saudação traz o curso escrito dentro do próprio componente. O mais
útil é o componente receber o dado de quem o usa. Esse dado se chama **prop**,
de *property*, propriedade.
{: .fs-3 }

A prop vai do componente pai para o componente filho. O pai escolhe o valor.
O filho declara o nome da prop e mostra esse valor na tela.
{: .fs-3 }

`defineProps` declara a prop que o componente aceita:
{: .fs-3 }

```html
<template>
  <p>Olá, {{ nome }}!</p>
</template>

<script setup>
defineProps({
  nome: {
    type: String,
    required: true
  }
})
</script>
```
{: .fs-3 }

`type: String` diz que `nome` é texto. `required: true` pede que o pai envie
esse texto sempre. No template, `nome` aparece solto, como a constante
`curso` aparecia antes.
{: .fs-3 }

No pai, o texto fixo vai entre aspas, sem dois pontos:
{: .fs-3 }

```html
<template>
  <Saudacao nome="Ana" />
</template>

<script setup>
import Saudacao from './components/Saudacao.vue'
</script>
```
{: .fs-3 }

A tela mostra "Olá, Ana!".
{: .fs-3 }

### Texto fixo e v-bind 🔗

Quando o nome mora numa variável, a tag usa `v-bind`. O atalho é os dois
pontos, o mesmo `:` da aula de Vue:
{: .fs-3 }

```html
<Saudacao :nome="aluno" />
```
{: .fs-3 }

`nome="Ana"` entrega o texto Ana. `:nome="aluno"` entrega o valor da variável
`aluno`. `nome="aluno"`, com aspas e sem os dois pontos, entrega a palavra
aluno, letra por letra.
{: .fs-3 }

### ref 🔄

No projeto, o dado que muda fica numa `ref`. Ela faz o papel de `data()` da
aula com CDN: o Vue observa o valor e atualiza a tela quando ele troca.
{: .fs-3 }

```html
<template>
  <Saudacao :nome="aluno" />
</template>

<script setup>
import { ref } from 'vue'
import Saudacao from './components/Saudacao.vue'

const aluno = ref('Ana')
</script>
```
{: .fs-3 }

`ref` vem do pacote `vue`. No script, o texto está em `aluno.value`. No
template, escreva `aluno`. O Vue lê o valor por você. Troque `'Ana'` por
outro nome, salve, e a saudação acompanha.
{: .fs-3 }

### O mesmo componente, dois usos 👥

Duas tags, dois valores, um arquivo só:
{: .fs-3 }

```html
<template>
  <Saudacao nome="Ana" />
  <Saudacao nome="Bruno" />
</template>
```
{: .fs-3 }

A tela mostra "Olá, Ana!" e "Olá, Bruno!", as duas a partir do mesmo arquivo.
{: .fs-3 }

## Parte 4: Emissão de eventos 📤 {#emissão-de-eventos}

### O evento ⬆️

A prop desce: o pai envia o valor, o filho mostra. O clique, porém, acontece
dentro do filho. Quem atualiza um dado do pai é o próprio pai. O filho avisa
que algo ocorreu, e o pai decide o que fazer com o aviso.
{: .fs-3 }

O aviso é um evento. Nesta aula o evento se chama `cumprimentou`.
{: .fs-3 }

### Disparar com emit 📤

`defineEmits` lista os eventos que o componente pode disparar. A função
`emit` dispara o evento:
{: .fs-3 }

```html
<script setup>
const emit = defineEmits(['cumprimentou'])

function avisar() {
  emit('cumprimentou')
}
</script>

<template>
  <button @click="avisar">Dizer olá</button>
</template>
```
{: .fs-3 }

`@click` continua sendo o clique do mouse, como na aula de Vue. `emit` é o
passo seguinte: contar ao pai que esse clique importa.
{: .fs-3 }

### O pai escuta o evento 👂

Na tag, `@cumprimentou` escuta o evento. É o mesmo atalho de `v-on` que você
já usa em `@click`, agora com um nome criado por você.
{: .fs-3 }

```html
<template>
  <Saudacao nome="Ana" @cumprimentou="registrar" />
  <p>{{ recado }}</p>
</template>

<script setup>
import { ref } from 'vue'
import Saudacao from './components/Saudacao.vue'

const recado = ref('Ninguém cumprimentou ainda.')

function registrar() {
  recado.value = 'A mensagem chegou.'
}
</script>
```
{: .fs-3 }

O parágrafo do recado mora no pai. A função `registrar` também. O botão mora
no filho. O clique percorre esse caminho: botão, `avisar`, `emit`,
`@cumprimentou`, `registrar`, `recado`.
{: .fs-3 }

### O evento leva o nome 💬

O `emit` aceita um segundo argumento, o conteúdo do recado. Para ler a prop
dentro do script, guarde o retorno de `defineProps`:
{: .fs-3 }

```html
<script setup>
const props = defineProps({
  nome: {
    type: String,
    required: true
  }
})

const emit = defineEmits(['cumprimentou'])

function avisar() {
  emit('cumprimentou', props.nome)
}
</script>
```
{: .fs-3 }

No template, o nome segue solto: `{{ nome }}`. No script, ele fica em
`props.nome`.
{: .fs-3 }

O pai recebe esse texto no parâmetro da função:
{: .fs-3 }

```html
function registrar(nome) {
  recado.value = nome + ' cumprimentou.'
}
```
{: .fs-3 }

Com `<Saudacao nome="Ana" @cumprimentou="registrar" />`, o clique troca o
parágrafo para "Ana cumprimentou.".
{: .fs-3 }

Nomes de uma palavra bastam por enquanto. Se um evento precisar de duas, a
tag e o `emit` usam **kebab-case**, com o mesmo texto nos dois lados:
`emit('livro-salvo')` e `@livro-salvo`.
{: .fs-3 }

Em exemplos antigos da disciplina, escritos com Options API (`export default`,
`data()`, `methods`), esse evento aparece como `this.$emit`. Nos arquivos
desta aula a função é `emit`, criada por `defineEmits`.
{: .fs-3 }

### Os dois arquivos juntos 🤝

`src/components/Saudacao.vue`:
{: .fs-3 }

```html
<template>
  <div>
    <p>Olá, {{ nome }}!</p>
    <button @click="avisar">Dizer olá</button>
  </div>
</template>

<script setup>
const props = defineProps({
  nome: {
    type: String,
    required: true
  }
})

const emit = defineEmits(['cumprimentou'])

function avisar() {
  emit('cumprimentou', props.nome)
}
</script>

<style scoped>
p {
  color: teal;
}
</style>
```
{: .fs-3 }

`src/App.vue`:
{: .fs-3 }

```html
<template>
  <Saudacao nome="Ana" @cumprimentou="registrar" />
  <Saudacao nome="Bruno" @cumprimentou="registrar" />
  <p>{{ recado }}</p>
</template>

<script setup>
import { ref } from 'vue'
import Saudacao from './components/Saudacao.vue'

const recado = ref('Ninguém cumprimentou ainda.')

function registrar(nome) {
  recado.value = nome + ' cumprimentou.'
}
</script>
```
{: .fs-3 }

Ana e Bruno são o mesmo componente, com props diferentes. O clique de cada
botão chama a mesma função do pai e envia o próprio nome.
{: .fs-3 }

O caminho dos dados 🗺️:
{: .fs-3 }

```mermaid
flowchart TD
    pai[Pai] -->|props| filho[Filho]
    filho -->|evento| pai
```
{: .fs-3 }

Props descem ⬇️. Eventos sobem ⬆️. Cada dado tem um dono, e a tela fica previsível 🎯.
{: .fs-3 }

## Exercícios de fixação práticos 🛠️

A matéria fica acima. Os doze exercícios seguem a ordem das quatro partes 💪.
Salve cada mudança e olhe o navegador. O gabarito vem na seção seguinte.
{: .fs-3 }

### Parte 1: criar o projeto 🚀

**Exercício 1. O Node responde** 🟢
{: .fs-3 }

No terminal, rode `node -v`.
{: .fs-3 }

**👀 Resultado esperado:** uma linha com a versão, dentro da faixa 22.18 ou
posterior na linha 22, ou 24.12 ou posterior.
{: .fs-3 }

**💡 Dica:** se a mensagem disser que o comando não existe, instale o Node.js e
abra outro terminal. Um terminal antigo continua sem enxergar o programa novo.
{: .fs-3 }

**Exercício 2. A pasta do projeto** 📁
{: .fs-3 }

Crie o projeto `ola-vue` com `npm create vue@latest`, respondendo Não às
perguntas extras. Se você já criou essa pasta ao ler a parte 1, use a mesma.
{: .fs-3 }

**👀 Resultado esperado:** existe a pasta `ola-vue` e, dentro dela, o arquivo
`package.json`.
{: .fs-3 }

**💡 Dica:** rode o comando na pasta que guarda vários projetos. Ele mesmo cria
`ola-vue`. Rodar de novo dentro de `ola-vue` criaria um projeto dentro do
outro.
{: .fs-3 }

**Exercício 3. A página no navegador** 🌐
{: .fs-3 }

Dentro de `ola-vue`, rode `npm install` e depois `npm run dev`.
{: .fs-3 }

**👀 Resultado esperado:** o terminal mostra um endereço local e o navegador
exibe a página inicial do Vue.
{: .fs-3 }

**💡 Dica:** use o endereço impresso no terminal, mesmo que a porta não seja
5173. Mantenha esse terminal aberto para os exercícios seguintes.
{: .fs-3 }

### Parte 2: o componente 🧩

O servidor da parte 1 continua ligado. Cada exercício é uma mudança pequena.
Salve e olhe o navegador.
{: .fs-3 }

**Exercício 4. Um título só** 📰
{: .fs-3 }

Substitua todo o conteúdo de `src/App.vue` por um template com
`<h1>Meu primeiro componente</h1>` e um `<script setup>` vazio.
{: .fs-3 }

**👀 Resultado esperado:** a página inicial do Vue some e fica só esse título.
{: .fs-3 }

**💡 Dica:** apague o conteúdo anterior do arquivo. Um trecho antigo de import
impede a página de abrir.
{: .fs-3 }

**Exercício 5. O título vira componente** 🧩
{: .fs-3 }

Crie `src/components/Saudacao.vue` com o mesmo `<h1>` no template. Em
`App.vue`, importe `Saudacao` e troque o `<h1>` pela tag `<Saudacao />`.
{: .fs-3 }

**👀 Resultado esperado:** o título continua na tela, agora vindo do arquivo novo.
{: .fs-3 }

**💡 Dica:** o caminho do import, a partir de `src/App.vue`, é
`./components/Saudacao.vue`. O nome do arquivo vai sem acento.
{: .fs-3 }

**Exercício 6. O CSS do componente** 🎨
{: .fs-3 }

No `Saudacao.vue`, acrescente um bloco `<style scoped>` que pinte o `h1` de
`teal`.
{: .fs-3 }

**👀 Resultado esperado:** o título fica verde azulado.
{: .fs-3 }

**💡 Dica:** a regra CSS fica no arquivo do componente, junto do template dele.
{: .fs-3 }

### Parte 3: props 🏷️

**Exercício 7. A prop nome** 🏷️
{: .fs-3 }

Em `Saudacao.vue`, troque o título fixo por `Olá, {{ nome }}!`. Declare a prop
`nome` como `String` obrigatória. Em `App.vue`, use `<Saudacao nome="Ana" />`.
{: .fs-3 }

**👀 Resultado esperado:** a tela mostra "Olá, Ana!" em verde azulado.
{: .fs-3 }

**💡 Dica:** `nome` no template é a prop. As aspas em `nome="Ana"` mandam o texto
fixo.
{: .fs-3 }

**Exercício 8. O nome sai de uma ref** 🔄
{: .fs-3 }

Crie `const aluno = ref('Ana')` no script de `App.vue` e passe
`:nome="aluno"`. Importe `ref` de `vue`.
{: .fs-3 }

**👀 Resultado esperado:** a saudação continua "Olá, Ana!". Mude o texto dentro
do `ref`, salve, e o título muda junto.
{: .fs-3 }

**💡 Dica:** os dois pontos ligam a prop à variável. No script, o valor fica em
`aluno.value`. Na tag, use `aluno`.
{: .fs-3 }

**Exercício 9. Duas pessoas** 👥
{: .fs-3 }

Mostre duas tags `Saudacao`, uma com `nome="Ana"` e outra com `nome="Bruno"`.
{: .fs-3 }

**👀 Resultado esperado:** dois títulos, "Olá, Ana!" e "Olá, Bruno!".
{: .fs-3 }

**💡 Dica:** as duas tags usam o mesmo arquivo. Cada uma recebe o próprio
nome.
{: .fs-3 }

### Parte 4: eventos 📤

**Exercício 10. O filho só avisa** 📣
{: .fs-3 }

Volte a uma única `Saudacao`, com `nome="Ana"`. No filho, coloque um botão
"Dizer olá" que emite `cumprimentou`, ainda sem enviar o nome. No pai, um
parágrafo começa com "Esperando um clique." e a função do evento troca esse
texto para "A mensagem chegou.".
{: .fs-3 }

**👀 Resultado esperado:** o clique muda o parágrafo que está em `App.vue`.
{: .fs-3 }

**💡 Dica:** a função que escreve em `recado.value` fica no pai. O filho só chama
`emit`.
{: .fs-3 }

**Exercício 11. O nome no evento** 💬
{: .fs-3 }

Passe `props.nome` como segundo argumento de `emit`. No pai, o parâmetro da
função monta a frase com esse nome.
{: .fs-3 }

**👀 Resultado esperado:** o clique mostra "Ana cumprimentou.".
{: .fs-3 }

**💡 Dica:** guarde `defineProps` em `const props` para usar `props.nome` no
script. No template, `nome` continua solto.
{: .fs-3 }

**Exercício 12. Duas saudações, um pai** 👥
{: .fs-3 }

Inclua de novo a segunda saudação, com `nome="Bruno"`, ouvindo o mesmo
`registrar`.
{: .fs-3 }

**👀 Resultado esperado:** o botão da Ana mostra "Ana cumprimentou." e o botão
do Bruno mostra "Bruno cumprimentou.".
{: .fs-3 }

**💡 Dica:** as duas tags apontam para a mesma função. O nome que chega é o do
componente que disparou o evento.
{: .fs-3 }

## Gabarito ✅

Uma solução possível para cada exercício ✨. A sua pode ter nomes de função
diferentes, desde que a tela faça o mesmo.
{: .fs-3 }

### Parte 1 🚀

**Exercício 1.** `node -v` imprime a versão instalada, por exemplo
`v22.18.0` ou `v24.12.0`.
{: .fs-3 }

**Exercício 2.** A pasta `ola-vue` contém `package.json`.
{: .fs-3 }

**Exercício 3.** Com o servidor no ar, o navegador abre o endereço local e
mostra a página inicial gerada pelo Vue.
{: .fs-3 }

### Parte 2 🧩

**Exercício 4.** `src/App.vue`:
{: .fs-3 }

```html
<template>
  <h1>Meu primeiro componente</h1>
</template>

<script setup>
</script>
```
{: .fs-3 }

**Exercício 5.** `src/components/Saudacao.vue`:
{: .fs-3 }

```html
<template>
  <h1>Meu primeiro componente</h1>
</template>

<script setup>
</script>
```
{: .fs-3 }

`src/App.vue`:
{: .fs-3 }

```html
<template>
  <Saudacao />
</template>

<script setup>
import Saudacao from './components/Saudacao.vue'
</script>
```
{: .fs-3 }

**Exercício 6.** Acrescente isto ao `Saudacao.vue`. O `App.vue` segue igual
ao do exercício 5.
{: .fs-3 }

```html
<style scoped>
h1 {
  color: teal;
}
</style>
```
{: .fs-3 }

### Parte 3 🏷️

**Exercício 7.** `Saudacao.vue`, já com a cor do exercício 6:
{: .fs-3 }

```html
<template>
  <h1>Olá, {{ nome }}!</h1>
</template>

<script setup>
defineProps({
  nome: {
    type: String,
    required: true
  }
})
</script>

<style scoped>
h1 {
  color: teal;
}
</style>
```
{: .fs-3 }

`App.vue`:
{: .fs-3 }

```html
<template>
  <Saudacao nome="Ana" />
</template>

<script setup>
import Saudacao from './components/Saudacao.vue'
</script>
```
{: .fs-3 }

**Exercício 8.** O `Saudacao.vue` segue igual. `App.vue`:
{: .fs-3 }

```html
<template>
  <Saudacao :nome="aluno" />
</template>

<script setup>
import { ref } from 'vue'
import Saudacao from './components/Saudacao.vue'

const aluno = ref('Ana')
</script>
```
{: .fs-3 }

**Exercício 9.** Troque o template do `App.vue` por:
{: .fs-3 }

```html
<template>
  <Saudacao nome="Ana" />
  <Saudacao nome="Bruno" />
</template>
```
{: .fs-3 }

O `import` do exercício 5 permanece no script. A `ref` do exercício 8 pode
sair, porque estes dois nomes são texto fixo.
{: .fs-3 }

### Parte 4 📤

**Exercício 10.** `Saudacao.vue`:
{: .fs-3 }

```html
<template>
  <div>
    <h1>Olá, {{ nome }}!</h1>
    <button @click="avisar">Dizer olá</button>
  </div>
</template>

<script setup>
defineProps({
  nome: {
    type: String,
    required: true
  }
})

const emit = defineEmits(['cumprimentou'])

function avisar() {
  emit('cumprimentou')
}
</script>

<style scoped>
h1 {
  color: teal;
}
</style>
```
{: .fs-3 }

`App.vue`:
{: .fs-3 }

```html
<template>
  <Saudacao nome="Ana" @cumprimentou="registrar" />
  <p>{{ recado }}</p>
</template>

<script setup>
import { ref } from 'vue'
import Saudacao from './components/Saudacao.vue'

const recado = ref('Esperando um clique.')

function registrar() {
  recado.value = 'A mensagem chegou.'
}
</script>
```
{: .fs-3 }

**Exercício 11.** No filho, guarde as props e envie o nome:
{: .fs-3 }

```html
const props = defineProps({
  nome: {
    type: String,
    required: true
  }
})

const emit = defineEmits(['cumprimentou'])

function avisar() {
  emit('cumprimentou', props.nome)
}
```
{: .fs-3 }

No pai, troque a função:
{: .fs-3 }

```html
function registrar(nome) {
  recado.value = nome + ' cumprimentou.'
}
```
{: .fs-3 }

**Exercício 12.** O `Saudacao.vue` segue o do exercício 11. O template do
`App.vue` fica assim:
{: .fs-3 }

```html
<template>
  <Saudacao nome="Ana" @cumprimentou="registrar" />
  <Saudacao nome="Bruno" @cumprimentou="registrar" />
  <p>{{ recado }}</p>
</template>
```
{: .fs-3 }

## Para continuar 🧭

A página de [Slots](https://cpw2.rpmhub.dev/vuejs/slots.html) mostra como
colocar um pedaço de HTML dentro de outro componente. A aula de
[Nuxt](https://cpw2.rpmhub.dev/vuejs/nuxt.html) usa estes mesmos arquivos
`.vue` num projeto com várias páginas. Os
[exercícios de projeto](https://cpw2.rpmhub.dev/exercicios/vue.html) montam
um CRUD em cima de props e eventos.
{: .fs-3 }

## Exercício de fixação teórico 🧠

<center>
    <iframe src="https://cpw2.rpmhub.dev/vuejs/slides-componentes/questions.html"
        title="Exercício de fixação teórico sobre componentes Vue"
        width="90%" height="500" style="border:none;">
    </iframe>
</center>

## Referências 📚

* [Criar um projeto Vue](https://vuejs.org/guide/quick-start.html),
  documentação oficial

* [Componentes](https://vuejs.org/guide/essentials/component-basics.html),
  documentação oficial

* [Props](https://vuejs.org/guide/components/props.html) e
  [eventos de componente](https://vuejs.org/guide/components/events.html),
  documentação oficial

* [Scaling up Vue](https://www.w3schools.com/vue/vue_scale-up.php), roteiro de
  instalação usado como ponto de partida da parte 1

{% endraw %}

<center>
<a href="https://rpmhub.dev" target="blanck"><img src="../imgs/logo.png" alt="Rodrigo Prestes Machado" width="3%" height="3%" border=0 style="border:0; text-decoration:none; outline:none"></a><br/>
<a rel="license" href="http://creativecommons.org/licenses/by/4.0/">CC BY 4.0 DEED</a>
</center>
