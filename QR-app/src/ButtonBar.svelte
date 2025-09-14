<!-- ButtonBar.svelte -->
<script>
    import Button from './Button.svelte';
    export let buttons;
  </script>
  
  <div class="button-bar">
    {#each buttons as button}
      <Button label={button.label} onClick={() => button.onClick(button.id)} />
    {/each}
  </div>
  
  <style>
    /* Estilos específicos de la barra de botones */
    .button-bar {
      display: flex;
      background-color: black;
      border: none;
    }
  </style>
  