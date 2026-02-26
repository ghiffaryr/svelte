<script>
    import MyRow from "./MyRow.svelte";
    export let animalList, addAnimal;
</script>

<button on:click|once={() => {
    animalList = [...animalList, {name: "Sheep", sound: "Baa"}];
}}>Add Animal</button>
<br>

<table>
  <thead>
    <tr>
      <th>Animal Name</th>
      <th>Animal Sound</th>
    </tr>
  </thead>

  <tbody>
    {#each animalList as animal}
        <MyRow on:deleteAnimal {animal}/>
    {/each}
  </tbody>
</table>

<style>
    h2{
        color:red;
    }
    table, th{
        border: 1px solid black;
    }
</style>