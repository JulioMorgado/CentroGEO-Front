<script>
    // Función para iniciar el proceso de reconstrucción 3D
    async function startReconstruction() {
        try {
            // Realiza una solicitud POST al endpoint del servidor
            const response = await fetch('http://localhost:3001/start_reconstruction', {
                method: "POST",
            });
  
            // Verifica si la solicitud fue exitosa
            if (response.ok) {
                const result = await response.text(); // O .json(), si esperas un JSON
                console.log("Reconstrucción iniciada con éxito:", result);
                alert("Reconstrucción iniciada con éxito");
            } else {
                throw new Error("Error al iniciar la reconstrucción: " + response.statusText);
            }
        } catch (error) {
            console.error("Error al iniciar la reconstrucción:", error);
            alert("Error al iniciar la reconstrucción: " + error.message);
        }
    }
</script>

<!-- Botón para iniciar la reconstrucción -->
<button on:click={startReconstruction}>Iniciar Reconstrucción</button>
