## Usage

After installing the package via npm `npm i lgs-vue`, import whichever component/s you intend to use inside of your vue component, as well as the library stylesheet.

Then, include the component in your template as you would with any child component.

Example:
```
<template>
  <div class="my-component">
    <lgs-spinner :active="isLoading" :strokeColor="'#333333'"></lgs-spinner>
    <div class="some-data" v-if="!isLoading">
      {{ myData }}
    </div>
  </div>
</template>

<script>
  import { LgsSpinner } from 'lgs-vue'
  import 'lgs-vue/index.css'

  export default {
    name: 'MyComponent',
    components: {
      'lgs-spinner': LgsSpinner
    },
    computed: {
      isLoading: () => {
...
```

## Components
- [LgsSpinner](//github.com/littlegreensoftware/lgs-vue/wiki/LgsSpinner)

