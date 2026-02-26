<script>
    import {createEventDispatcher} from "svelte";

    const dispatch = createEventDispatcher();

    export let animal;

    function deleteAnimal(){
        dispatch("deleteAnimal", {name: animal.name})
    }
</script>
<tr>
    <td>{animal.name}</td>
    <td>{animal.sound}</td>
    <td><button on:click={deleteAnimal}>Delete</button></td>
</tr>

<style>
    tr, td {
        border: 1px solid black;
    }
</style>
