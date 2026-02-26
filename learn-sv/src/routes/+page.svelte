<script>
    import Home from "./Home.svelte";
    import MyTable from "./MyTable.svelte";
    let myName = "Ghiffary";
    let myHTML = "<p>Paragraph element example</p>";
    
    let width = 1;
    let height = 1;
    $: area = width * height;

    let isWidthOdd = false;

    $: if (width%2 == 1){
        isWidthOdd = true;
    } else {
        isWidthOdd = false;
    }
    
    function addWidth(){
        width += 1;
    }
    function addHeight(){
        height += 1;
    }
    
    let animalList = [
        {name: "Dog", sound: "Woof"},
        {name: "Cat", sound: "Meow"},
        {name: "Cow", sound: "Moo"},
    ];
    function addAnimal(){
        animalList = [...animalList, {name: "Sheep", sound: "Baa"}];
    }

    function handleDeleteAnimal(event){
        // alert(event.detail.name)
        animalList = animalList.filter(x => x.name !== event.detail.name)
    }
</script>

<h1>Welcome to Learning Svelte</h1>
<h2>My name is {myName}</h2>
<p>Width = {width} <button on:click={addWidth}>Add Width</button></p>
<p>Height = {height} <button on:click={addHeight}>Add Height</button></p>
<p>Area = {area}</p>
<p>Is Width Odd? {isWidthOdd}</p>

{@html myHTML}
<hr>
<Home myName="Robert" myAge=29/>
<hr>

<MyTable on:deleteAnimal={handleDeleteAnimal} {animalList} {addAnimal}/>

<input type='text' bind:value={myName}/>
<p>My name is {myName}</p>
