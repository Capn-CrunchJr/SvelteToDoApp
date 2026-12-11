<script>
    let toDoItem = $state('');
    let toDoList = $state([]);
    

    
    function addItem(event) {
        //prevent form submission from destroying the page
        event.preventDefault();

        //adding todoitem to todolist
        toDoList=[...toDoList, {
            text: toDoItem,
            done: false

        }];

        // todoitem value clear
        toDoItem = '';
    }
    //$inspect(toDoList);

    function removeItem(index) {
        // remove
        toDoList.splice(index,1);
    }


</script>



<form onsubmit={addItem}>
    <input type="text" name="todo-item" id="todo-item" bind:value={toDoItem}>
    <button type="submit" class="addButton">Add Item</button>
</form>

<div class="todo-List">
    <ul>
        {#each toDoList as item, index}
        <li>
            <input type="checkbox" bind:checked={item.done}>
            <span class:done={item.done}>{item.text}</span>
            <button type="button" class="removeButton" onclick={() => removeItem(index)}>X</button>
        </li>
        {/each}
    </ul>
</div>

