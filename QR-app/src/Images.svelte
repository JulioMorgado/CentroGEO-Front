<script>
  import { onMount } from 'svelte';

  let selectedFiles = [];
  let selectedFileNames = [];

  // Función para manejar el cambio en el campo de entrada de archivos
  function filesSelected(event) {
    selectedFiles = Array.from(event.target.files);
    selectedFileNames = selectedFiles.map(file => file.name);
  }

  async function submitForm() {
    if (selectedFiles.length === 0) {
      alert("Por favor selecciona al menos una foto para enviar.");
      return;
    }

    const formData = new FormData();
    let totalSize = 0; // Variable para calcular el tamaño total de las imágenes

    selectedFiles.forEach(file => {
      formData.append("images", file);
      totalSize += file.size; // Sumar el tamaño de cada archivo
    });

    // Agregar el encabezado Content-Length al FormData (no necesario con fetch)
    // formData.append("Content-Length", totalSize);

    try {
      const response = await fetch('http://localhost:3001/start_reconstruction', {
        method: 'POST',
        body: formData,
      });

      if (response.ok) {
        alert("Las fotos se han enviado correctamente para la reconstrucción.");
      } else {
        const errorMessage = await response.text();
        alert(`Ha ocurrido un error al enviar las fotos para la reconstrucción: ${errorMessage}`);
      }
    } catch (error) {
      console.error("Error:", error);
      alert("Ha ocurrido un error al enviar las fotos para la reconstrucción.");
    }
  }
</script>

<style>
  /* Estilos opcionales */
  .container {
    margin: 20px;
  }

  .button {
    margin-top: 10px;
  }

  .file-list {
    margin-top: 10px;
  }
</style>

<div class="container">
  <h2>Enviar fotos para reconstrucción</h2>
  <input type="file" accept="image/jpeg" multiple on:change={filesSelected} />
  <button class="button" on:click={submitForm}>Enviar</button>

  {#if selectedFileNames.length > 0}
    <div class="file-list">
      <h3>Archivos seleccionados:</h3>
      <ul>
        {#each selectedFileNames as fileName}
          <li>{fileName}</li>
        {/each}
      </ul>
    </div>
  {/if}
</div>
