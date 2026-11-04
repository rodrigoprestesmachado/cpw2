<!-- .slide:  data-background-opacity="0.3" data-background-image="imgs/title.jpg" data-transition="convex"  -->
# Componentes Vue
<!-- .element: style="margin-bottom:40px; font-size: 50px; color:white; font-family: Marker Felt;" -->

Peças, encomendas e telefonemas
<!-- .element: style="margin-bottom:40px; font-size: 28px; color:white; font-family: arial;" -->

Pressione 'F' para tela cheia
<!-- .element: style="font-size: small; color:white;" -->

[versão em pdf](?print-pdf)
<!-- .element: style="font-size: small;" -->


<!-- .slide: data-background="#4AA791" data-transition="convex"  -->
# Do CDN ao projeto
<!-- .element: style="margin-bottom:40px; font-size: 40px; font-family: Marker Felt; color:#2B2625" -->

* Na aula de Vue, uma página HTML com a CDN bastou para aprender as diretivas.
<!-- .element: style="margin-bottom:30px; font-size: 22px; font-family: arial; color:#F5F5F5" -->

* O arquivo `.vue` junta a tela, a lógica e o CSS. O Vite traduz esse arquivo para HTML, CSS e JavaScript, que o navegador sabe ler.
<!-- .element: style="margin-bottom:30px; font-size: 22px; font-family: arial; color:#F5F5F5" -->

* Ao salvar, a página aberta no navegador atualiza sozinha. É assim que um projeto Vue é construído.
<!-- .element: style="margin-bottom:30px; font-size: 22px; font-family: arial; color:#F5F5F5" -->


<!-- .slide: data-background="#4AA791" data-transition="convex"  -->
# O que instalar
<!-- .element: style="margin-bottom:40px; font-size: 40px; font-family: Marker Felt; color:#2B2625" -->

* O **VS Code**, editor da disciplina.
<!-- .element: style="margin-bottom:30px; font-size: 22px; font-family: arial; color:#F5F5F5" -->

* A extensão **Vue - Official**. Ela colore o `.vue` e completa o código. Textos antigos chamam essa extensão de Volar.
<!-- .element: style="margin-bottom:30px; font-size: 22px; font-family: arial; color:#F5F5F5" -->

* O **Node.js** na faixa pedida pela documentação do Vue: 22.18 ou superior, na linha 22, ou 24.12 ou superior. Confira com `node -v`.
<!-- .element: style="margin-bottom:30px; font-size: 22px; font-family: arial; color:#F5F5F5" -->


<!-- .slide: data-background="#4AA791" data-transition="convex"  -->
# Criar o projeto
<!-- .element: style="margin-bottom:30px; font-size: 40px; font-family: Marker Felt; color:#2B2625" -->

* Crie uma pasta para os projetos, abra o terminal do VS Code dentro dela e rode:
<!-- .element: style="margin-bottom:20px; font-size: 22px; font-family: arial; color:#F5F5F5" -->

```bash
npm create vue@latest
```
<!-- .element: style="margin-bottom:20px; font-size: 22px; font-family: Courier New; background-color: white" -->

* Quando pedir o nome, use `ola-vue`. Esse comando cria a pasta do projeto.
<!-- .element: style="margin-bottom:20px; font-size: 22px; font-family: arial; color:#F5F5F5" -->


<!-- .slide: data-background="#4AA791" data-transition="convex"  -->
# Responda Não
<!-- .element: style="margin-bottom:40px; font-size: 40px; font-family: Marker Felt; color:#2B2625" -->

* O terminal oferece extras: TypeScript, JSX, Vue Router, Pinia, testes, ESLint, Prettier e Vue DevTools.
<!-- .element: style="margin-bottom:30px; font-size: 22px; font-family: arial; color:#F5F5F5" -->

* Responda **Não** a cada pergunta. Enter confirma a opção marcada.
<!-- .element: style="margin-bottom:30px; font-size: 22px; font-family: arial; color:#F5F5F5" -->

* O projeto fica pequeno. Dá para ler o que foi gerado e começar a aula em seguida.
<!-- .element: style="margin-bottom:30px; font-size: 22px; font-family: arial; color:#F5F5F5" -->


<!-- .slide: data-background="#4AA791" data-transition="convex"  -->
# Subir o projeto
<!-- .element: style="margin-bottom:20px; font-size: 40px; font-family: Marker Felt; color:#2B2625" -->

```bash
cd ola-vue
npm install
npm run dev
```
<!-- .element: style="margin-bottom:20px; font-size: 22px; font-family: Courier New; background-color: white" -->

* `npm install` baixa o que o projeto precisa.
<!-- .element: style="margin-bottom:20px; font-size: 22px; font-family: arial; color:#F5F5F5" -->

* `npm run dev` liga o servidor local e deixa a página no ar enquanto o terminal estiver aberto.
<!-- .element: style="margin-bottom:20px; font-size: 22px; font-family: arial; color:#F5F5F5" -->


<!-- .slide: data-background="#4AA791" data-transition="convex"  -->
# A página no navegador
<!-- .element: style="margin-bottom:40px; font-size: 40px; font-family: Marker Felt; color:#2B2625" -->

* O terminal imprime um endereço local. Em geral é `http://localhost:5173`.
<!-- .element: style="margin-bottom:30px; font-size: 22px; font-family: arial; color:#F5F5F5" -->

* Se o navegador ficar parado, copie esse endereço e abra você mesmo.
<!-- .element: style="margin-bottom:30px; font-size: 22px; font-family: arial; color:#F5F5F5" -->

* Salvou o arquivo, a tela muda. Para encerrar o servidor, use Ctrl+C no terminal.
<!-- .element: style="margin-bottom:30px; font-size: 22px; font-family: arial; color:#F5F5F5" -->


<!-- .slide: data-background="#4AA791" data-transition="convex"  -->
# Uma peça de Lego
<!-- .element: style="margin-bottom:40px; font-size: 40px; font-family: Marker Felt; color:#2B2625" -->

* Um **componente** é uma peça da interface com uma função só: uma saudação, um cartão, um formulário.
<!-- .element: style="margin-bottom:30px; font-size: 22px; font-family: arial; color:#F5F5F5" -->

* A mesma peça encaixa várias vezes. Cada encaixe pode carregar dados diferentes.
<!-- .element: style="margin-bottom:30px; font-size: 22px; font-family: arial; color:#F5F5F5" -->

* A página é a montagem. O arquivo `.vue` é a peça guardada na caixa.
<!-- .element: style="margin-bottom:30px; font-size: 22px; font-family: arial; color:#F5F5F5" -->


<!-- .slide: data-background="#4AA791" data-transition="convex"  -->
# Três blocos, um arquivo
<!-- .element: style="margin-bottom:40px; font-size: 40px; font-family: Marker Felt; color:#2B2625" -->

* **template:** o que aparece na tela.
<!-- .element: style="margin-bottom:30px; font-size: 24px; font-family: arial; color:#F5F5F5" -->

* **script:** os dados e as funções.
<!-- .element: style="margin-bottom:30px; font-size: 24px; font-family: arial; color:#F5F5F5" -->

* **style:** a pintura dessa peça.
<!-- .element: style="margin-bottom:30px; font-size: 24px; font-family: arial; color:#F5F5F5" -->

* Os três moram juntos. A ordem é livre. Nesta aula o template vem primeiro.
<!-- .element: style="margin-bottom:30px; font-size: 24px; font-family: arial; color:#F5F5F5" -->


<!-- .slide: data-background="#4AA791" data-transition="convex"  -->
# O template
<!-- .element: style="margin-bottom:20px; font-size: 40px; font-family: Marker Felt; color:#2B2625" -->

```html
<template>
  <p>Olá, turma de CPW2!</p>
</template>
```
<!-- .element: style="margin-bottom:20px; font-size: 20px; font-family: Courier New; background-color: white" -->

* É o HTML que você já conhece, com `{{ }}`, `v-if`, `v-for` e `@click`.
<!-- .element: style="margin-bottom:20px; font-size: 22px; font-family: arial; color:#F5F5F5" -->

* A frase fica escrita aqui. O valor que muda vem do script, no próximo slide.
<!-- .element: style="margin-bottom:20px; font-size: 22px; font-family: arial; color:#F5F5F5" -->


<!-- .slide: data-background="#4AA791" data-transition="convex"  -->
# O script setup
<!-- .element: style="margin-bottom:16px; font-size: 40px; font-family: Marker Felt; color:#2B2625" -->

```html
<script setup>
const curso = 'CPW2'
</script>

<template>
  <p>Olá, {{ curso }}!</p>
</template>
```
<!-- .element: style="margin-bottom:16px; font-size: 18px; font-family: Courier New; background-color: white" -->

* O que você declara no script aparece no template.
<!-- .element: style="margin-bottom:12px; font-size: 20px; font-family: arial; color:#F5F5F5" -->

* Uma constante serve para texto fixo. Valor que muda pede `ref`, daqui a pouco.
<!-- .element: style="margin-bottom:12px; font-size: 20px; font-family: arial; color:#F5F5F5" -->


<!-- .slide: data-background="#4AA791" data-transition="convex"  -->
# A tinta fica na peça
<!-- .element: style="margin-bottom:16px; font-size: 40px; font-family: Marker Felt; color:#2B2625" -->

```html
<style scoped>
p {
  color: teal;
}
</style>
```
<!-- .element: style="margin-bottom:16px; font-size: 20px; font-family: Courier New; background-color: white" -->

* `scoped` limita o CSS a este componente.
<!-- .element: style="margin-bottom:16px; font-size: 22px; font-family: arial; color:#F5F5F5" -->

* Outra peça pode ter um `<p>` de outra cor. A tinta desta aqui fica nela.
<!-- .element: style="margin-bottom:16px; font-size: 22px; font-family: arial; color:#F5F5F5" -->


<!-- .slide: data-background="#4AA791" data-transition="convex"  -->
# Encaixar no App.vue
<!-- .element: style="margin-bottom:16px; font-size: 40px; font-family: Marker Felt; color:#2B2625" -->

```html
<template>
  <Saudacao />
</template>

<script setup>
import Saudacao from './components/Saudacao.vue'
</script>
```
<!-- .element: style="margin-bottom:16px; font-size: 18px; font-family: Courier New; background-color: white" -->

* O `import` já deixa a tag disponível. A inicial maiúscula marca que é componente, e HTML comum segue em minúsculas.
<!-- .element: style="margin-bottom:12px; font-size: 20px; font-family: arial; color:#F5F5F5" -->

* `App.vue` é a primeira peça que o projeto mostra. As outras encaixam nela.
<!-- .element: style="margin-bottom:12px; font-size: 20px; font-family: arial; color:#F5F5F5" -->


<!-- .slide: data-background="#4AA791" data-transition="convex"  -->
# Props: a encomenda
<!-- .element: style="margin-bottom:40px; font-size: 40px; font-family: Marker Felt; color:#2B2625" -->

* O pai entrega um dado. O filho recebe e mostra.
<!-- .element: style="margin-bottom:30px; font-size: 24px; font-family: arial; color:#F5F5F5" -->

* Analogia: a encomenda chega com um rótulo. O rótulo `nome` carrega o texto da saudação.
<!-- .element: style="margin-bottom:30px; font-size: 24px; font-family: arial; color:#F5F5F5" -->

* Cada uso da mesma peça pode receber uma encomenda diferente.
<!-- .element: style="margin-bottom:30px; font-size: 24px; font-family: arial; color:#F5F5F5" -->


<!-- .slide: data-background="#4AA791" data-transition="convex"  -->
# defineProps
<!-- .element: style="margin-bottom:12px; font-size: 40px; font-family: Marker Felt; color:#2B2625" -->

```html
<script setup>
defineProps({
  nome: {
    type: String,
    required: true
  }
})
</script>

<template>
  <p>Olá, {{ nome }}!</p>
</template>
```
<!-- .element: style="margin-bottom:12px; font-size: 16px; font-family: Courier New; background-color: white" -->

* `defineProps` lista o que a peça aceita. `required: true` pede que o pai envie `nome`.
<!-- .element: style="margin-bottom:12px; font-size: 20px; font-family: arial; color:#F5F5F5" -->


<!-- .slide: data-background="#4AA791" data-transition="convex"  -->
# Texto fixo ou variável
<!-- .element: style="margin-bottom:16px; font-size: 40px; font-family: Marker Felt; color:#2B2625" -->

```html
<Saudacao nome="Ana" />
<Saudacao :nome="aluno" />
```
<!-- .element: style="margin-bottom:16px; font-size: 22px; font-family: Courier New; background-color: white" -->

* `nome="Ana"` entrega o texto fixo Ana.
<!-- .element: style="margin-bottom:16px; font-size: 22px; font-family: arial; color:#F5F5F5" -->

* `:nome="aluno"` é o atalho de `v-bind`. Entrega o valor da variável `aluno`.
<!-- .element: style="margin-bottom:16px; font-size: 22px; font-family: arial; color:#F5F5F5" -->

* `nome="aluno"`, com aspas e sem os dois pontos, entrega a palavra aluno.
<!-- .element: style="margin-bottom:16px; font-size: 22px; font-family: arial; color:#F5F5F5" -->


<!-- .slide: data-background="#4AA791" data-transition="convex"  -->
# ref é a caixa
<!-- .element: style="margin-bottom:16px; font-size: 40px; font-family: Marker Felt; color:#2B2625" -->

```html
<script setup>
import { ref } from 'vue'

const aluno = ref('Ana')
</script>
```
<!-- .element: style="margin-bottom:16px; font-size: 18px; font-family: Courier New; background-color: white" -->

* `ref` guarda um dado reativo, o papel de `data()` na aula com CDN.
<!-- .element: style="margin-bottom:16px; font-size: 22px; font-family: arial; color:#F5F5F5" -->

* No script, leia `aluno.value`. No template, escreva `aluno`. O Vue abre a caixa.
<!-- .element: style="margin-bottom:16px; font-size: 22px; font-family: arial; color:#F5F5F5" -->


<!-- .slide: data-background="#4AA791" data-transition="convex"  -->
# A mesma peça, dois nomes
<!-- .element: style="margin-bottom:20px; font-size: 40px; font-family: Marker Felt; color:#2B2625" -->

```html
<Saudacao nome="Ana" />
<Saudacao nome="Bruno" />
```
<!-- .element: style="margin-bottom:20px; font-size: 22px; font-family: Courier New; background-color: white" -->

* Dois encaixes, duas encomendas, duas saudações na tela.
<!-- .element: style="margin-bottom:20px; font-size: 22px; font-family: arial; color:#F5F5F5" -->

* O arquivo `Saudacao.vue` continua um só.
<!-- .element: style="margin-bottom:20px; font-size: 22px; font-family: arial; color:#F5F5F5" -->


<!-- .slide: data-background="#4AA791" data-transition="convex"  -->
# O telefonema
<!-- .element: style="margin-bottom:40px; font-size: 40px; font-family: Marker Felt; color:#2B2625" -->

* A encomenda desce, do pai para o filho. O clique nasce dentro do filho.
<!-- .element: style="margin-bottom:30px; font-size: 22px; font-family: arial; color:#F5F5F5" -->

* O filho liga para o pai. O nome do evento é o assunto da ligação, por exemplo `cumprimentou`.
<!-- .element: style="margin-bottom:30px; font-size: 22px; font-family: arial; color:#F5F5F5" -->

* Quem muda o dado do pai é o pai, na função que atende a ligação.
<!-- .element: style="margin-bottom:30px; font-size: 22px; font-family: arial; color:#F5F5F5" -->


<!-- .slide: data-background="#4AA791" data-transition="convex"  -->
# emit
<!-- .element: style="margin-bottom:12px; font-size: 40px; font-family: Marker Felt; color:#2B2625" -->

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
<!-- .element: style="margin-bottom:12px; font-size: 16px; font-family: Courier New; background-color: white" -->

* `defineEmits` lista os eventos da peça. `emit('cumprimentou')` faz a ligação.
<!-- .element: style="margin-bottom:12px; font-size: 20px; font-family: arial; color:#F5F5F5" -->


<!-- .slide: data-background="#4AA791" data-transition="convex"  -->
# O pai atende
<!-- .element: style="margin-bottom:16px; font-size: 40px; font-family: Marker Felt; color:#2B2625" -->

```html
<Saudacao nome="Ana" @cumprimentou="registrar" />
<p>{{ recado }}</p>
```
<!-- .element: style="margin-bottom:16px; font-size: 20px; font-family: Courier New; background-color: white" -->

* `@cumprimentou` é o mesmo `@` da aula de Vue, agora num evento criado por você.
<!-- .element: style="margin-bottom:16px; font-size: 22px; font-family: arial; color:#F5F5F5" -->

* A função `registrar` mora no pai. É ela que muda `recado`.
<!-- .element: style="margin-bottom:16px; font-size: 22px; font-family: arial; color:#F5F5F5" -->


<!-- .slide: data-background="#4AA791" data-transition="convex"  -->
# O recado leva o nome
<!-- .element: style="margin-bottom:16px; font-size: 40px; font-family: Marker Felt; color:#2B2625" -->

```html
emit('cumprimentou', props.nome)
```
<!-- .element: style="margin-bottom:12px; font-size: 20px; font-family: Courier New; background-color: white" -->

```html
function registrar(nome) {
  recado.value = nome + ' cumprimentou.'
}
```
<!-- .element: style="margin-bottom:12px; font-size: 18px; font-family: Courier New; background-color: white" -->

* O segundo argumento viaja junto com o evento. O pai recebe esse valor no parâmetro.
<!-- .element: style="margin-bottom:12px; font-size: 20px; font-family: arial; color:#F5F5F5" -->

* No script, o nome da prop fica em `props.nome`. No template, escreva `nome`.
<!-- .element: style="margin-bottom:12px; font-size: 20px; font-family: arial; color:#F5F5F5" -->


<!-- .slide: data-background="#4AA791" data-transition="convex"  -->
# Desce e sobe
<!-- .element: style="margin-bottom:40px; font-size: 40px; font-family: Marker Felt; color:#2B2625" -->

* **Props:** a encomenda desce do pai para o filho.
<!-- .element: style="margin-bottom:30px; font-size: 24px; font-family: arial; color:#F5F5F5" -->

* **Eventos:** o telefonema sobe do filho para o pai.
<!-- .element: style="margin-bottom:30px; font-size: 24px; font-family: arial; color:#F5F5F5" -->

* Esse caminho de mão única deixa a tela previsível. Cada dado tem um dono.
<!-- .element: style="margin-bottom:30px; font-size: 24px; font-family: arial; color:#F5F5F5" -->


<!-- .slide: data-background="#4AA791" data-transition="convex"  -->
# Questões 📚
<!-- .element: style="margin-bottom:40px; font-size: 40px; font-family: Marker Felt; color:#2B2625" -->

<center>
<iframe src="https://cpw2.rpmhub.dev/vuejs/slides-componentes/questions.html" title="Componentes Vue" width="90%" height="500" style="border:none;"></iframe>
</center>


<!-- .slide:  data-background-opacity="0.1" data-background-image="https://miro.medium.com/max/1800/1*6ahbWjp_g9hqhaTDSJOL1Q.png" data-transition="convex"  -->
# Referências 📚
<!-- .element: style="margin-bottom:40px; font-size: 50px; color:2B2625; font-family: Marker Felt;" -->

* [Criar um projeto Vue](https://vuejs.org/guide/quick-start.html)
<!-- .element: style="margin-bottom:30px; font-size: 25px; color:white; font-family: arial;" -->

* [Componentes](https://vuejs.org/guide/essentials/component-basics.html)
<!-- .element: style="margin-bottom:30px; font-size: 25px; color:white; font-family: arial;" -->

* [Props](https://vuejs.org/guide/components/props.html) e [eventos](https://vuejs.org/guide/components/events.html)
<!-- .element: style="margin-bottom:30px; font-size: 25px; color:white; font-family: arial;" -->

<center>
<a href="https://rpmhub.dev" target="blanck"><img src="../../imgs/logo.png" alt="Rodrigo Prestes Machado" width="3%" height="3%" border=0 style="border:0; text-decoration:none; outline:none"></a><br/>
<a rel="license" href="http://creativecommons.org/licenses/by/4.0/">CC BY 4.0 DEED</a>
<!-- .element: style="margin-bottom:40px; font-size: 14px; color:white; font-family: arial;" -->
