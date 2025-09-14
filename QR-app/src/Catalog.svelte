<script>
    let catalogs = [
      { name: 'Catálogo 1', description: 'Descripción 1' },
      { name: 'Catálogo 2', description: 'Descripción 2' },
      // ... más catálogos
    ];
  </script>
  
  <div>
    <h1>Catálogo</h1>
    <ul>
      {#each catalogs as catalog}
        <li>
          {catalog.name}
          <a href={"/catalogs/" + catalog.id}>{catalog.description}</a><br><br>
        </li>
      {/each}
    </ul>
  </div>
  