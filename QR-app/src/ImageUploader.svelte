<!--<script>
    import { createEventDispatcher } from "svelte";
  
    const dispatch = createEventDispatcher();
    let uploadComplete = false;
    let folderName = ""; // Declaramos folderName fuera del bloque condicional
  
    async function handleFileUpload(event) {
      const files = event.target.files;
      folderName = Date.now().toString(); // Asignamos un valor a folderName en la función handleFileUpload
  
      try {
        // Crear una nueva carpeta en el directorio de descargas
        await fetch("http://localhost:3001/create_folder", {
          method: "POST",
          headers: {
            "Content-Type": "application/json"
          },
          body: JSON.stringify({ folderName: folderName })
        });
  
        // Iterar sobre cada archivo y guardarlos en la carpeta nueva
        for (let i = 0; i < files.length; i++) {
          const file = files[i];
          const formData = new FormData();
          formData.append("image", file);
  
          await fetch("http://localhost:3001/upload_image", {
            method: "POST",
            body: formData
          });
        }
  
        // Indicar que la carga está completa
        uploadComplete = true;
      } catch (error) {
        console.error('Error al guardar las imágenes:', error);
      }
    }
  </script>
  
  {#if !uploadComplete}
    <div>
      <h3>Subir imágenes</h3>
      <input type="file" multiple onchange={handleFileUpload} accept="image/*">
    </div>
  {:else}
    <div>
      <h3>Imágenes cargadas correctamente en la carpeta: {folderName}</h3>
    </div>
  {/if}
  -->