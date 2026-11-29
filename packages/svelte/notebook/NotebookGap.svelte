<script>
    import { getContext, onMount } from "svelte";

    /**
     * @import { Snippet } from 'svelte'
     * 
     * @typedef Props
     * @property {any} width Width of this gap
     * @property {boolean} stretch Allow this gap to stretch within its layout
     * @property {object<any>} props Other props are passed through to the underlying <div>
     */

    /** @type {Props} */
    let {
        width="auto",
        stretch=false,
        ...props
    } = $props()
    // resolve ID
    let _id = $props.id()
    let id = $derived(props.id || _id)
    // get context from notebook
    let context = getContext("einkui-notebook")
    // store tab and page in context
    onMount(() => {
        context.tabs[id] = tab

        return () => delete context.tabs[id]
    })
</script>
{#snippet tab(parentProps)}
    <div 
        class=notebook-gap
        style:min-width={width}
        style:flex-grow={stretch ? 1 : 0}
        {...props}
    ></div>
{/snippet}

<style>
    .notebook-gap {
        display: flex;
    }
</style>
