<!-- Header.svelte -->
<script>
    export let title;
    export let subtitle;
  </script>
  
  <div id="title-container">
    <h1>{title}</h1>
    <h2>{subtitle}</h2>
  </div>
  
  <style>
    /* Estilos específicos del encabezado */
    #title-container {
      display: static;
      flex-direction: column;
      align-items: flex-end;
    }
    h1, h2 {
      color: black;
      text-align: center;
    }
  </style>
  