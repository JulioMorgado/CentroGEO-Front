<script>
  import { onMount } from "svelte";

  let activities = [
    { id: 1, name: 'Actividad 1', description: 'Percepción remota-Proceso fotogramético con WebODM' },
    { id: 2, name: 'Actividad 2', description: 'Percepción remota-Deformación por sismo con imágenes Sentinel-1' },
    { id: 3, name: 'Actividad 3', description: 'Percepción remota-Mapeo de hundimientos del terreno con imágenes Sentinel-1' },
    { id: 4, name: 'Actividad 4', description: 'Análisis espacial-Camilo, R o Python' }, 
  ];

  let selectedActivity = null;
  let uploadMessage = null;
  let showModal = false; 

  async function startReconstruction() {
    const formData = new FormData();
    const images = document.getElementById('file-input').files;

    // Agregar cada imagen al formData sin especificar un nombre
    for (let i = 0; i < images.length; i++) {
        formData.append('image', images[i]);
    }

    try {
        const response = await fetch('http://localhost:3001/upload_images', {
            method: 'POST',
            body: formData
        });
        const data = await response.json();
        console.log(data); // Manejar la respuesta del servidor
        
        // Si la respuesta indica que la reconstrucción se inició correctamente, mostrar un mensaje al usuario
        if (response.ok) {
            uploadMessage = "Proceso de reconstrucción iniciado correctamente";
        } else {
            uploadMessage = "Error al iniciar el proceso de reconstrucción";
        }
    } catch (error) {
        console.error('Error:', error);
        uploadMessage = "Error al iniciar el proceso de reconstrucción";
    }
}

  function handleImagesUploaded(event) {
    uploadMessage = event.detail;
    if (uploadMessage === "Proceso de reconstrucción iniciado correctamente") {
      startReconstruction();
    }
}

  onMount(() => {
    setTimeout(() => {
      uploadMessage = null;
    }, 3000);
  });

  function selectActivity(activityId) {
    if (selectedActivity === activityId) {
      selectedActivity = null;
      showModal = false; // Oculta el modal si se selecciona la misma actividad
    } else if (activityId === 1) { // Solo si la actividad seleccionada es la primera
      selectedActivity = activityId;
      showModal = true; // Muestra el modal al seleccionar la primera actividad
    }
  }
</script>

<div>
  <h1>Actividades</h1>
  <ul>
    {#each activities as activity}
      <li>
        {activity.name}
        <button on:click={() => selectActivity(activity.id)}>
          {activity.description}
        </button><br><br>
      </li>
    {/each}
  </ul>

  {#if showModal}
    <div class="modal-overlay">
      <div class="modal">
        <button on:click={() => {showModal = false; selectedActivity = null;}}>
          Cerrar
        </button>
        <h2>Cargar imágenes para la actividad {selectedActivity}</h2>
        <input type="file" id="file-input" multiple accept="image/*">
        <button on:click={startReconstruction}>Cargar imágenes</button>
      </div>
    </div>
  {/if}

  {#if uploadMessage}
    <p>{uploadMessage}</p>
  {/if}
</div>

<style>
  .modal-overlay {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background-color: rgba(0, 0, 0, 0.5);
    display: flex;
    justify-content: center;
    align-items: center;
    z-index: 9999;
  }

  .modal {
    background-color: white;
    padding: 20px;
    border-radius: 8px;
    z-index: 10000;
  }
</style>
