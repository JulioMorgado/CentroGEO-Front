
<script>
    // You can add any interactivity or logic here if needed
</script>

<main>
    <h1>Gracias por usar nuestra aplicación</h1>
    <p>Esperamos que hayas tenido una experiencia agradable. ¡Hasta pronto!</p>
    <a href="/">Regresar al inicio</a> <!-- Optional link to return to the main page -->
</main>

<style>
    main {
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
        height: 100vh;
        font-family: Arial, sans-serif;
    }
    h1 {
        color: #333;
    }
    p {
        margin-top: 20px;
        color: #555;
    }
    a {
        margin-top: 30px;
        color: #007BFF;
        text-decoration: none;
    }
    a:hover {
        text-decoration: underline;
    }
</style>
"""

# Saving the content to a new file named Despedida.svelte
despedida_path = os.path.join(src_path, 'Despedida.svelte')
with open(despedida_path, 'w') as file:
    file.write(despedida_content)

despedida_path
