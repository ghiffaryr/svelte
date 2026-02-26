<script>
    export let myName, myAge;
</script>

<div>
    <p>Welcome to the Home Page</p>
    <p>My name is {myName}</p>
    <p>My age is {myAge}</p>

    {#if myAge <= 17}
        <p>You are a minor</p>
    {:else if myAge >= 18 && myAge <= 60}
        <p>You are an adult</p>
    {:else}
        <p>You are a senior citizen</p>
    {/if}
</div>
<style>
    p{
        color:blue;
    }
</style>