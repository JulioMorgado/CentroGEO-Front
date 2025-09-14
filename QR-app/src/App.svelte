<script>
    import Header from './Header.svelte';
    import ButtonBar from './ButtonBar.svelte';
    import Activities from './Activities.svelte';
    import Catalog from './Catalog.svelte';
    import Inicializar from './Inicializar.svelte';
    import Despedida from './Despedida.svelte';
    import Images from './Images.svelte';
    
    
    import { onMount } from 'svelte';

    let currentPage = 'home';

    let buttons = [
        { id: 1, label: 'Actividades', onClick: toggleActivitiesPage },
        { id: 2, label: 'Catálogos', onClick: toggleCatalogPage },
        { id: 3, label: 'Reconstrucción-3D', onClick: toggleInicializarPage },
        { id: 4, label: 'Reportes', onClick: handleClick },
        { id: 5, label: 'Salir', onClick: handleClick }
    ];

    function toggleActivitiesPage() {
        currentPage = (currentPage === 'home') ? 'activities' : 'home';
    }

    function toggleCatalogPage() {
        currentPage = (currentPage === 'home') ? 'catalog' : 'home';
    }

    async function toggleInicializarPage() {
        currentPage = (currentPage === 'home') ? 'inicializar' : 'home';
    
        if (currentPage === 'inicializar') {
            try {
                const response = await fetch("http://localhost:3000/start_task", {
                    method: "POST",
                });

                if (!response.ok) {
                    throw new Error("Error al iniciar la tarea");
                }

                // Se ha eliminado el código que mostraba el alert
                const message = await response.text();
            
            } catch (error) {
                console.error("Error al iniciar la tarea:", error);
                // También eliminamos este alert
            }
        }
    }

    function handleClick(buttonId) {
        if (buttonId === 5) {
            if (window.confirm("En verdad quiere salir del aplicativo")) {
                currentPage = 'despedida';
            }
        } else {
            console.log(`Has hecho clic en el botón ${buttonId}`);
        }
    }
</script>

<Header title="SAECIG" subtitle="Sistema de Apoyo a la Enseñanza de las Ciencias de Información Geoespacial" />

<div>
    <img src="/centrogeo.jpeg">
</div>

<ButtonBar {buttons} />

{#if currentPage === 'home'}
  <!-- Contenido de la página de inicio -->
{:else if currentPage === 'activities'}
  <Activities />
{:else if currentPage === 'catalog'}
  <Images />
{:else if currentPage === 'inicializar'}
  <Inicializar /> <!-- Aquí integras el componente de carga de imágenes -->
{:else if currentPage === 'despedida'}
  <Despedida />
{/if}

<style>
    main {
        padding: 1em;
        max-width: 100%;
        overflow-x: auto;
    }
</style>
