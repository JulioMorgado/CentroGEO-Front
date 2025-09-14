<!-- Button.svelte -->
<script>
    export let label;
    export let onClick;
  </script>
  
  <button class="button-horizontal" on:click={onClick}>{label}</button>
  
  <style>
    /* Estilos específicos del botón */
    .button-horizontal {
      color: white;
      background-color: black;
      border: none;
      width: 150px;  
      margin: 1px;
    }
  </style>
  