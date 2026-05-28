<script>
let inp=$state('');
let def=$state('');
function set(){
    def=inp;
}
</script>
<input type="text" bind:value={inp} style:background-color={inp==def? 'gray' : 'white'}><br>
<button onclick={set}>Update</button>
